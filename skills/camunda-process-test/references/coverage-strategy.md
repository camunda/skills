# Coverage strategy — set-cover against the plan

A test segment is a slice of process execution between two points. The goal: pick the smallest set that meets the coverage goal and preserves evidence for every specified guarantee. Plan first, author second. The CPT coverage report at `target/coverage-report/report.json` is the evidence source when coverage is part of the plan.

Two ideas drive the strategy:

1. **Predict each candidate's coverage statically** by walking the BPMN forward from the segment's root through its targeted branch to its rejoin or end event. Set membership is known before any test runs.
2. **Greedy set-cover** picks a compact subset, then retains any scenario that proves a distinct specified guarantee even if it adds no new IDs.

## Step 1 — parse the BPMN

Extract:

- `processId` from `<bpmn:process id="…">`.
- All element IDs and types.
- Every gateway's outgoing flows with their `conditionExpression`, plus the `default` flow.
- Every `<bpmn:boundaryEvent>` (error, timer, escalation, message), the element it attaches to, and the error code / timer / message it catches.
- Every `<zeebe:calledDecision decisionId="…">` and the rules inside the DMN file.
- All end events — distinct ends produce distinct outcomes.

## Step 2 — enumerate candidate segments

Build a candidate list. Walk the model:

| Candidate type | Root | End | Notes |
|----------------|------|-----|-------|
| Each gateway branch (incl. `default`) | The gateway | First rejoin or end event | One candidate per outgoing flow |
| Each DMN rule (incl. `default`) | The business-rule task **or** a standalone `EVALUATE_DECISION` | First rejoin or end event (process-driven) / decision response (standalone) | Process-driven for rules whose inputs map 1:1 to a BPMN gateway; standalone (`EVALUATE_DECISION` + `ASSERT_DECISION`) when the input partition doesn't — isolates the failure cause. See **camunda-dmn** § testing-decisions. |
| Each error boundary event | The activity it attaches to (use `THROW_BPMN_ERROR_FROM_JOB` with matching `errorCode`) | The boundary's outgoing path end event | |
| Each timer / escalation / message boundary | The activity it attaches to | The boundary's outgoing path end event | Timer uses `INCREASE_TIME` past the cycle |
| Each alternate end event | A gateway / branch combination that reaches it | The end event | |
| Multi-instance loop | `CREATE_PROCESS_INSTANCE` with a collection input | First post-loop join | |
| Each inner activity of an `<bpmn:adHocSubProcess>` | The AHSP itself | The activity completing | Inner activities have no inbound sequence flow — they look like dead code to a naive walker but are reachable via dynamic activation. See § Ad-hoc subprocess and tool activation below. |
| Happy path (baseline) | Start event | Most common end event | Choose the most common branch at every gateway and DMN |

For each candidate, **statically predict the visited set**: walk the BPMN forward from root through the chosen branch to the end condition, collecting every element id and sequence flow id along the way. Store as `(name, root, predicted_ids)`.

## Step 3 — greedy set-cover

```text
goal       = coverage criteria/IDs recorded in the test specification
chosen     = []
covered    = ∅

while not goal_met(covered, goal):
    pick candidate c that maximizes |predicted_ids(c) − covered|
    tie-break: shortest path (fewest predicted ids — cheapest to author)
    chosen.append(c)
    covered |= predicted_ids(c)
```

For a 100% goal, `goal_met` means every reachable BPMN element and sequence
flow is covered. For a narrower goal, it means the branches, elements, or
percentage explicitly recorded in the plan have been reached.

The happy-path candidate usually wins round 1 because it covers the spine. Subsequent rounds pick segments that uniquely add boundary events, alternate branches, or alternate rules.

Run leave-one-out analysis independently within each selected layer. Remove a
candidate only if the remaining scenarios still meet the selected coverage
goal and prove every guarantee in the plan. A candidate that adds no new IDs
may still earn its place by proving a distinct guarantee; two candidates that
add neither coverage nor a distinct guarantee should not both remain. When
different failure modes need separate diagnosis, record that as a guarantee or
explain the diagnostic value.

## Step 4 — print the plan

```text
Segment plan — expense-approval

  Selected by greedy set-cover (predicted 100% coverage):

  1. MANAGER path — manager approves
     root: Gateway_ApprovalLevel (MANAGER branch via amount=750)
     covers (13): Start, Task_DetermineApproval, Gateway_ApprovalLevel,
                  Flow_Manager, Task_ManagerReview, Gateway_ManagerDecision,
                  Flow_ManagerApproved, Gateway_MergeBeforeNotify, Flow_ToNotify,
                  Task_SendNotification, Flow_ToEnd, EndEvent_1, …
  2. MANAGER path — manager rejects
     root: Gateway_ManagerDecision (reject)
     covers (+1): Flow_ManagerRejected
  3. FINANCE path — manager and finance approve
     root: Gateway_ApprovalLevel (FINANCE branch via amount=1500)
     covers (+3): Task_ManagerReview_Finance, Flow_FinanceManagerApproved,
                  Task_FinanceReview, Flow_FinanceReviewDone, …
  4. FINANCE path — manager rejects
     root: Gateway_FinanceManagerDecision (reject)
     covers (+1): Flow_FinanceManagerRejected
  5. AUTO path — notification fails, error boundary fires
     root: Task_SendNotification (throw NOTIFICATION_FAILED), routes via amount=200
     covers (+4): Flow_Auto, BoundaryEvent_NotifyError, Flow_ErrorEnd, EndEvent_Error
  6. MANAGER path — reminder fires after 24h
     root: Task_ManagerReview + INCREASE_TIME PT25H
     covers (+5): BoundaryEvent_Reminder, Flow_Reminder, Task_SendReminder,
                  Flow_ReminderEnd, EndEvent_Reminder
  7. FINANCE path — reminder2 fires after 24h
     root: Task_ManagerReview_Finance + INCREASE_TIME PT25H
     covers (+5): BoundaryEvent_Reminder2, Flow_Reminder2, Task_SendReminder2,
                  Flow_ReminderEnd2, EndEvent_Reminder2

  Total: 7 segments. Predicted coverage: 38/38 = 100% (the selected goal).
```

Author the resulting list, including any scenario retained for a distinct
guarantee even if its path duplicates another scenario.

## Step 5 — verify against the CPT report

Run `mvn test`. For a Node.js layout, run it from `test/` with `NODE_RESOURCE_DIR` set as described in [setup.md](setup.md). Read `target/coverage-report/report.json` with the script in SKILL.md step 7, which lists the uncovered ids per process; pass a layer's test classes to check that layer.

Classify coverage runs by process and layer before evaluating gates. Compare
each layer's runtime coverage only with its own prediction and the coverage
goal in the plan; integration runs must not fill deterministic process gaps.
A combined union across selected layers is presentation-only. Retain per-layer
results in the machine-readable report. Apply a 100% deterministic gate only
when that is the goal recorded for the new suite; this report is not migration
parity evidence.

If a layer's runtime coverage misses its selected goal, treat the gap as a **prediction miss** — the static walk for one of the chosen candidates did not match the engine's actual path. Common causes: gateway condition the parser couldn't evaluate, FEEL expression depending on a variable the planner did not set, non-interrupting boundary that creates a parallel branch the walker missed.

Treat misses as planner bugs, not just gaps to patch. Add the missing candidates to chosen, but also fix the prediction rule so the next BPMN does not hit the same miss.

## Segments that start mid-process

`startBeforeElement("<elementId>")` (Java, 8.8+) or `startInstructions` ([JSON](authoring.md#create_process_instance), 8.9+) starts an instance at a chosen element. Upstream elements never run, so the test must supply their variables. That creates two blind spots:

- **Invented data hides format bugs.** A clean, hand-written agent report passes where the real one, with prose around its JSON, breaks parsing.
- **Injected data hides a missing producer.** The segment passes even if no upstream element ever sets the variable. In the full process it is `null`.

For each such segment:

1. **Snapshot, don't invent.** Capture the variables from a full run while the start element is active, and commit them as a fixture. In a CPT test, capture before the test ends, because CPT deletes the data afterwards. Use full values, because variable searches truncate long ones by default, and read every page, because one search returns at most 100 variables by default:

   ```java
   List<Variable> variables = new ArrayList<>(); // getName(), getValue() (JSON), getScopeKey()
   List<Variable> page;
   do {
     int offset = variables.size();
     page = client.newVariableSearchRequest()
         .filter(f -> f.processInstanceKey(instance.getProcessInstanceKey()))
         .page(p -> p.from(offset))
         .withFullValues()
         .send().join().items();
     variables.addAll(page);
   } while (!page.isEmpty());
   ```

   Inject only variables visible at the start element, not another element's local ones. Remove secrets and personal data, but keep the shape: surrounding prose, fences, nulls, and types. The run that produces the snapshot may be an opt-in live run; the segment test that replays it stays offline.
2. **Name the producer.** For each injected variable, find the start variable, output mapping, or job result that sets it on every path to the start element. If there is none, fix the process, not the test.
3. **Prove the wiring once.** Keep one full-path test with mocked workers that crosses the producer and the consumer, or assert the producer's output mapping directly. Mock the raw worker result (`agent`), not the mapped variable.

If no real run is available yet, mark the fixture as assumed under "Open decisions" in the test plan.

Checklist per injected variable: **taken from a real run? produced upstream in the full path?**

## Ad-hoc subprocess and tool activation

Inner activities of an `<bpmn:adHocSubProcess>` have **no inbound sequence flow** — they are activated dynamically, either declaratively (internal mode, via `activeElementsCollection`) or programmatically (job-worker mode, via the worker's `activateElements` result). A static walker treats them as dead code and drops them from coverage. They are not dead code: the AHSP itself is the entry point, and each inner activity must show up in the segment plan.

**Planner rule.** For every inner activity of an AHSP, add one candidate segment rooted at the AHSP and ending when that inner activity completes. The candidate's predicted set includes the inner activity, its outgoing internal flow (if any), and the AHSP itself.

**Authoring** depends on the AHSP mode (the internal-mode vs. job-worker-mode distinction is covered in **camunda-bpmn**):

- **Internal mode** (no `<zeebe:taskDefinition>` on the AHSP): pass `activeElementsCollection` and any tool inputs as variables on `CREATE_PROCESS_INSTANCE`; each inner activity then becomes a normal job — `COMPLETE_JOB` against `jobSelector.elementId` for each. No outer AHSP job exists.
- **Job-worker mode** (has `<zeebe:taskDefinition>`, e.g. the AI Agent Sub-process connector): the AHSP is itself a job. When the tool sequence is fixed, use the JSON rounds below. When the next step depends on per-iteration state, stub the agent loop with a Java orchestrator — `context.mockJobWorker(ahsType).withHandler(handler)` returns activation results, and `context.when(condition).then(action)` *(8.9+)* completes each activated tool once it becomes active.

### Two-round JSON pattern

Activating tools and finishing the AHSP are separate job completions; Zeebe rejects one that does both. Finish every activated tool before the final round, because each tool completion replaces the AHSP job with a new one:

```json
[
  {
    "type": "COMPLETE_JOB_AD_HOC_SUB_PROCESS",
    "jobSelector": { "elementId": "AhsAgent" },
    "activateElements": [
      { "elementId": "Tool_FetchOrder", "variables": { "orderId": "ORD-1" } }
    ]
  },
  {
    "type": "COMPLETE_JOB",
    "jobSelector": { "elementId": "Tool_FetchOrder" },
    "variables": { "toolCallResult": { "status": "ok" } }
  },
  {
    "type": "COMPLETE_JOB_AD_HOC_SUB_PROCESS",
    "jobSelector": { "elementId": "AhsAgent" },
    "completionConditionFulfilled": true
  }
]
```

Repeat the first two instructions for further tool rounds. Add `variables` to the final round when a downstream gateway reads the agent's response.

### Java orchestrator pattern

Worked stub-orchestrator pattern (Java, AI-agent-style AHSP):

```java
context.mockJobWorker("io.camunda.agenticai:aiagent-job-worker:1").withHandler((client, job) -> {
    // 1. Inspect job variables to decide which tools to activate next.
    // 2. Tools needed: build an ad-hoc result with .activateElement("Tool_X").variables(...).
    // 3. Agent done: build one with .completionConditionFulfilled(true) and no activated elements.
});

context
    .when(() -> CamundaAssert.assertThat(processInstance).hasActiveElements("Tool_FetchOrder"))
    .then(() -> context.completeJob(JobSelectors.byElementId("Tool_FetchOrder"),
                                    Map.of("toolCallResult", Map.of("status", "ok"))));
```

Cross-links: **camunda-ai-agents** for the BPMN shape and tool-modelling rules; [authoring.md § COMPLETE_JOB_AD_HOC_SUB_PROCESS](authoring.md#complete_job_ad_hoc_sub_process) for the JSON instruction; [test-context.md § Conditional behavior](test-context.md#conditional-behavior-89) for `when().then()` semantics.

## Hard-to-reach shapes

- **Message start event**: `CREATE_PROCESS_INSTANCE` fails with `409 INVALID_STATE` when the process has no none start event. Start it with `PUBLISH_MESSAGE` or `CORRELATE_MESSAGE`.
- **Error thrown inside an interrupting event subprocess**: the host scope is already interrupted, so it does not reach an error boundary on the host; with no other eligible handler it raises an `UNHANDLED_ERROR_EVENT` incident. If that boundary has no other source, its path is a BPMN defect, not a test gap. A non-interrupting event subprocess leaves the host active, so the host's boundary can catch it.
- **Compensation**: reachable. The compensation throw event activates the handler, which then needs its own `COMPLETE_JOB`.
- **Terminated elements *(8.10+)***: the report counts only elements that completed; 8.8/8.9 count every element entered. An error or escalation throw (end or intermediate event) caught by an interrupting boundary or event subprocess never completes, so on 8.10+ its id stays uncovered. The same applies to an enclosing subprocess, or a call activity, when every path through it ends in such a throw; a subprocess with any normal completion path must still complete in a scenario. Accept these gaps only when a scenario asserts each element `IS_TERMINATED` (caught) or `IS_ACTIVE` (uncaught), and list them in the final reply.

## Anti-patterns

- **Author-then-dedupe.** Authoring one segment per uncovered element and pruning after the loop wastes Maven cycles and adds reviewer noise. Plan against the selected coverage goal and guarantees; remove scenarios that add neither coverage nor distinct evidence.
- **Happy-path tail in every segment.** A secondary segment that runs through the entire happy path after rejoining doubles up coverage. End the segment at the first rejoin.
- **Variable-value assertions instead of routing assertions.** A segment that asserts `amount == 750` after the gateway tests Jackson, not the gateway. Assert the element the gateway routed to.
- **One scenario per DMN rule when the rule is on the chosen happy path.** Set-cover already credits the chosen rule. Add scenarios only for other rules.

## Patch loop

Use this when full coverage is a plan requirement and the report still lists uncovered ids. For each required but uncovered id:

1. Classify the miss: element (visit it directly), or sequence flow (its source must be hit *and* the condition routing through it must be satisfied — usually a gateway branch the planner failed to attribute).
2. Re-run greedy set-cover restricted to the remaining uncovered ids. Add the chosen candidates (often one) to the scenario file.
3. For timer boundary events: use `INCREASE_TIME` with an ISO 8601 `duration` greater than the timer cycle (e.g. `"PT25H"` for `R/PT24H`). The boundary fires; the outgoing path's job is created; complete it with `COMPLETE_JOB`.
4. For message boundary events: `PUBLISH_MESSAGE` instruction with matching name + correlationKey.
5. Re-run `mvn test` and the coverage check. If the uncovered set does not strictly shrink, the path prediction is wrong: fix the prediction, do not add more scenarios.

The hard blockers that end the loop are in SKILL.md step 7.

## Layer-isolation regression check

When full deterministic coverage is a selected goal, include a regression check where deterministic runs cover 3/5 IDs and integration runs cover the other 2/5: combined coverage is 5/5, but the deterministic gate remains unmet.

## Opening the HTML report

In an interactive local session, offer to open `target/coverage-report/report.html` for the user: `open` on macOS, `xdg-open` on Linux, `start` on Windows. Do not run that unprompted in a sandboxed / remote environment where it has no effect.
