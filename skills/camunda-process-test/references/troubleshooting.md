# CPT troubleshooting

Diagnose `mvn test` failures. For a Node.js layout, run it from `test/` with `NODE_RESOURCE_DIR` set as described in [setup.md](setup.md). Each row classifies the failure as a **test problem** (fix the scenario) or a **process problem** (fix the BPMN, DMN, form, or worker). Confusing the two costs hours.

## Verify before calling it a product defect

When agent or connector output is missing or `null`, do not report a connector or engine defect, or work around one, until you have:

1. **Read the contract.** Check the connector's docs page and its element template (`c8ctl element-template get <id>`) for the field name, the result variable, and the documented behavior on failure. Use **camunda-docs** to find the page.
2. **Looked for counter-evidence.** An existing passing test that asserts the same field on the same connector type disproves "the connector never returns it".
3. **Inspected the raw result.** Compare the whole result variable with the mapped one. For an AI agent, check the response settings first: with `data.response.format.type=text`, `responseText` without `responseJson` is normal unless `data.response.format.parseJson=true`. Only with `parseJson=true` does it mean the text could not be parsed.
4. **Reproduced it** in a minimal segment test with captured input.

Exhaust the usual causes first:

| Cause | Sign |
|---|---|
| Response settings | `format.type=text` without `parseJson=true`: parsing was never requested, so there is no `responseJson` |
| Prompt or format | With `parseJson=true`, `responseText` has prose around the JSON, so `responseJson` is missing |
| Wiring gap | No upstream element produces the variable ([producer check](coverage-strategy.md#segments-that-start-mid-process)) |
| FEEL access | Wrong path or result variable name; a missing field gives `null`, not an error |

Until then, call the cause unverified in code comments, test plans, and reports. If a defect remains, report it with the reproduction and the exact versions.

## Quick triage

| Failure | Likely root cause | Class | Fix |
|---------|-------------------|-------|-----|
| Spring context fails to start | Docker not running | Infra | Start Docker. Re-run. No code change. |
| `Cannot connect to the Docker daemon at unix:///…/docker.sock` after `docker info` prints a Client section | Docker CLI installed but daemon stopped — exit code 0 from `docker info` is misleading because the client section alone returns success | Infra | Check daemon-up explicitly: `docker info --format '{{.ServerVersion}}'` returns a version string only when the daemon is reachable. Start the runtime (Docker Desktop / OrbStack / Rancher) and re-run. |
| `NoSuchMethodError` on `HttpAsyncClientBuilder.disableContentCompression()` | Spring Boot BOM downgrades `httpclient5` below what the Camunda client needs | Infra | Set `httpclient5.version` — see [setup.md](setup.md#spring-boot-4x-pin-cpt-89). |
| `processId not found` | Wrong process id in `processDefinitionSelector` | Test | Re-read `<bpmn:process id="…">` and update the scenario. |
| `elementId not found` | Wrong element id in `elementSelector` / `jobSelector` / `userTaskSelector` | Test | Re-read the `id` attribute on the BPMN element. |
| `FileNotFoundException` for BPMN / DMN / form on deploy | `classpath:` prefix in `@TestDeployment` | Test | Remove `classpath:` — CPT adds it internally. |
| `FORM_NOT_FOUND` incident, or `COMPLETE_USER_TASK` fails with `no user task is available` | `.form` file missing from `@TestDeployment` | Test | Add the form file (no `classpath:`). |
| Test times out on a service task or send task | No `COMPLETE_JOB` instruction for the task (send tasks with a `<zeebe:taskDefinition>` do not auto-complete) | Test | Add `COMPLETE_JOB` with the right `elementId`. |
| Test times out on a user task | No `COMPLETE_USER_TASK` instruction | Test | Add `COMPLETE_USER_TASK`. |
| Test hangs on `<bpmn:adHocSubProcess>` with no incident | `COMPLETE_JOB` does not handle the worker contract of a job-worker-mode AHSP (has a `<zeebe:taskDefinition>`) — the worker must return a result picking elements to activate | Test | Switch to the `COMPLETE_JOB_AD_HOC_SUB_PROCESS` JSON instruction or `context.completeJobOfAdHocSubProcess(...)` (Java). For internal-mode AHSP (no `<zeebe:taskDefinition>`), drive routing through `activeElementsCollection` input variables instead — there is no outer job. |
| Wrong end event reached | Variable name or value drives the wrong branch | **Investigate** | Read the FEEL condition on the gateway and the `CREATE_PROCESS_INSTANCE` variables. Either the variable name in the test is wrong **or** the FEEL in the BPMN uses the wrong identifier. |
| `CONDITION_ERROR` incident on a gateway, or a wait downstream of an agent times out | The routing variable is `null` or unexpected | **Investigate** | Assert the variable first ([authoring.md § Agentic integration tests](authoring.md#agentic-integration-tests)), then follow the section above. Do not add a default flow to a business outcome to silence it. |
| `THROW_BPMN_ERROR_FROM_JOB` doesn't trigger boundary | `errorCode` mismatch between the instruction and `<bpmn:error errorCode="…">` | Test or process | Compare the two strings exactly. Whichever is the typo wins. |
| `IS_COMPLETED` on process fails, an element is `IS_ACTIVE` | A waiting element has no instruction telling it to proceed | Test | Add `COMPLETE_JOB` / `COMPLETE_USER_TASK` / `THROW_BPMN_ERROR_FROM_JOB` for the active element. |
| `ClientStatusException INVALID_ARGUMENT` on deploy mentioning "must appear before" / `cvc-complex-type` | BPMN file violates BPMN20 XSD element ordering | Process | Out of scope here — run `c8ctl bpmn lint` and fix the BPMN (camunda-bpmn). |
| `Failed to parse DMN: Unable to parse model` on deploy | DMN file is not valid DMN 1.3 | Process | Out of scope — fix the DMN. Optionally remove the DMN from `@TestDeployment` temporarily to unblock unrelated tests. |
| `ClientStatusException` on deploy mentioning a `.form` file | Form fails JSON-Schema validation | Process | Fix the form (camunda-forms). |
| `BPMN error code mismatch` | `THROW_BPMN_ERROR_FROM_JOB errorCode` does not match `<bpmn:error errorCode>` | Test | Match exactly. Case-sensitive. |
| Assertion failed on variable value | Value mismatch | **Investigate** | If the variable feeds a downstream gateway or DMN, fix whichever side is wrong. If nothing reads the variable, the assertion itself is out of scope — remove it. |
| `IllegalStateException: Report resources not found in classpath` | Known SNAPSHOT bug in CPT coverage report generator | Infra | Non-blocking. Tests pass. Ignore until a GA release fixes it. |
| DMN behaves wrong but no incident; process completes normally with wrong outputs | BPMN-completes tests can't catch wrong DMN outputs unless a downstream gateway consumes them | Test | Add `ASSERT_DECISION` (JSON) or `CamundaAssert.assertThatDecision(...)` (Java) — see authoring.md § Instructions for DMN, and **camunda-dmn** § testing-decisions for what to assert per hit policy. |
| `DECISION_EVALUATION_ERROR: expected '<typeRef>' but found '[...]'` | Decision-table `<variable typeRef="string"/>` declared but the hit policy returns a list (RULE ORDER / COLLECT without aggregator) | Process | Drop the decision-level `<variable>` element on the decision table, or remove its `typeRef`. See **camunda-dmn** § Decision-level `<variable>` declarations. |

## BPMN drift sync checklist

When BPMN changed since the last passing suite, sync tests before deep debugging:

1. Diff BPMN changes: `git diff <base-branch>...HEAD -- <bpmn-path>` (often `main`).
2. Re-read BPMN IDs and compare with scenario `elementId`/`processDefinitionId` references.
3. Update broken IDs first, then variable-driven branch expectations, then add missing branch segments.
4. Re-run `mvn test` and return to the quick-triage table for remaining failures.

## Repair discipline

1. Diagnose **every** failure first. Do not start fixing until the full list is classified.
2. Group fixes by class. Test problems batch into one commit; process problems batch into another. Mixed commits make later reviews hard.
3. Re-run `mvn test` once per batch. Three repair cycles without progress means the diagnosis is wrong — stop and re-read.
4. Never silence a failure by deleting the scenario. If a scenario is genuinely redundant, the deduplication pass in the main workflow handles it — not the repair loop.

## When in doubt

- For a routing mismatch (`Wrong end event reached`, gateway not hit): run `c8ctl feel evaluate '<condition>' --vars '<scenario variables>'` to confirm what the condition resolves to. See camunda-feel.
- For a deploy-time XSD error: run `c8ctl bpmn lint <file>`. See camunda-bpmn.
- For a hung instance: list active elements at the failure point and identify which one needs an instruction.
