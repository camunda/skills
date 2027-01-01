---
name: camunda-process-mgmt
description: |
  Use this skill when a modeled process has to run or be operated — deploy it, start it with test data, find where a case is or why it's stuck, resolve incidents, complete tasks, publish messages, or cancel — even if Camunda or c8ctl isn't mentioned. Operates Camunda 8 clusters with c8ctl; it does not author models.
---

# Camunda Process Management

Runtime operations for Camunda 8.8+ clusters via c8ctl: deploy resources, start instances, inspect state, resolve incidents, complete tasks, publish messages, cancel instances. Single skill for everything that happens *after* the model is written.

## Prerequisites

- Camunda 8.8+ cluster (local via c8run, SaaS, or Self-Managed)
- [c8ctl](https://github.com/camunda/c8ctl) CLI installed and a profile configured for the target cluster — see **camunda-c8ctl** for setup

## Cross-References

- **camunda-c8ctl**: Use for c8ctl setup, cluster safety, and shared conventions (flags, profiles, output modes)
- **camunda-bpmn**: Use for fixing BPMN process issues found during debugging
- **camunda-dmn**: Use for fixing DMN decision issues — `EXTRACT_VALUE_ERROR` / `DECISION_EVALUATION_FAILED` incidents typically trace back to the decision file
- **camunda-connectors**: Use for fixing connector configuration issues found during debugging
- **camunda-job-workers**: Use when an incident traces back to handler code rather than the process model — the worker side of `zeebe:taskDefinition type`
- **camunda-connectors-development**: Use when an incident traces back to a custom connector's runtime / registration / hosting rather than its template configuration
- **camunda-feel**: Use for diagnosing FEEL evaluation errors (EXTRACT_VALUE_ERROR, CONDITION_ERROR) in incidents
- **camunda-process-test**: Use for testing processes against an embedded Zeebe engine

## Instructions

### Deploying Resources

**Cluster safety — ask before deploying to anything that isn't local c8run.**

The globally-active c8ctl profile might still point at a shared cluster (`prod`, `staging`, customer name, …) from a previous session. A bare `c8ctl deploy process.bpmn` then silently writes there.

- Run `c8ctl which profile` first. If the name suggests a shared environment, confirm with the user before deploying.
- **Always pass `--profile=<name>` explicitly** on `deploy` and other mutating commands (`run`, `cancel`, `resolve`, `complete`, `publish`, `watch`).
- For validation deploys (just running the change once to check it works), prefer `--profile=local` against a running c8run cluster — `c8ctl cluster start` if not running.

See **camunda-c8ctl** for the authoritative cluster-safety rules.

**Example** — deploy a single BPMN file to the local profile:

```bash
c8ctl deploy process.bpmn --profile=local
```

Deploy multiple resources at once (BPMN, DMN, forms):

```bash
c8ctl deploy process.bpmn decision.dmn approval-form.form
```

Deploy an entire directory (recursive):

```bash
c8ctl deploy ./my-project
```

Pre-deploy checks:

1. Every BPMN resource must be lint-clean before deployment — Camunda ruleset applied, zero errors, zero warnings. Run the full BPMN lint loop (see **camunda-bpmn**) on each one, including existing files you didn't edit. A zero-issue `c8ctl bpmn lint` report alone is not enough: without `modeler:executionPlatformVersion` it skips the Camunda rules.

   ```bash
   # One command: lints only once the Camunda ruleset is confirmed. Fix and re-run until errorCount and warningCount are 0.
   if c8ctl --dry-run bpmn lint --json process.bpmn | grep -q 'camunda-compat/camunda-cloud-'; then c8ctl bpmn lint --json process.bpmn; else echo "Camunda ruleset not applied: set modeler:executionPlatformVersion, or upgrade c8ctl to >= 3.1.0"; false; fi
   ```

2. Validate DMN and form files if present (see **camunda-dmn** and **camunda-forms** workflows), then deploy only the resources that are ready.

Spring Boot resource-tree tip:

- In projects that keep deployables under `src/main/resources/`, prefer deploying `processes/`, `decisions/`, and `forms/` paths explicitly.
- Avoid deploying the parent `src/main/resources` directory wholesale when it contains non-deployable files (`application.yaml`, `application.properties`, etc.).

Example:

```bash
c8ctl deploy \
  src/main/resources/processes \
  src/main/resources/decisions \
  src/main/resources/forms \
  --profile=local
```

After deploying, verify:

```bash
c8ctl list pd
c8ctl search pd --iname="MyProcess"
```

Each deployment creates a new version of any resource it contains. Use `c8ctl list pd --fields Key,Name,Version` to see versions. *(c8ctl 5.0+)* `list pd` shows only the latest version of each definition by default; add `--allVersions` to see every version.

### Starting Process Instances

Pick the start verb by intent:

| Need | Command |
|---|---|
| Start and return immediately (default) | `c8ctl create pi --id <bpmnProcessId> [--variables '{...}']` |
| Deploy + start in one shot | `c8ctl run <file.bpmn> [--variables '{...}']` |
| Start and block until completion | `c8ctl await pi --id <bpmnProcessId> [--variables '{...}']` |

Create an instance for a deployed process:

```bash
c8ctl create pi --id MyProcess
```

With input variables:

```bash
c8ctl create pi --id MyProcess --variables '{"orderId": "ORD-123", "amount": 1500}'
```

`--id` maps to `<bpmn:process id="...">` (the BPMN process ID), not the numeric process-definition key.

Deploy and start in one step:

```bash
c8ctl run process.bpmn --variables '{"orderId": "ORD-123"}'
```

Start and block until the instance completes (useful for tests / smoke checks):

```bash
c8ctl await pi --id MyProcess --variables '{"orderId": "ORD-123"}'
```

With a custom request timeout:

```bash
c8ctl await pi --id MyProcess --requestTimeout 60000
```

**Not for long-running activities.** `await pi` uses the cluster's start-and-wait REST endpoint, which times out before any single activity that runs longer than the request timeout (LLM agents, slow HTTP calls, user tasks). The timed-out response carries no instance key, so you can't follow up on the partial run. For those processes, use `c8ctl create pi` and poll `c8ctl get pi <key>` until terminal state, or fall back to `c8ctl search pi --state=ACTIVE` to recover the orphaned instance after a failed `await`.

For scripting, run `create pi` with `--json`, capture the returned `key` field (the process-instance key), then use it for follow-up operations (`c8ctl get pi <key>`, `c8ctl cancel pi <key>`, incident lookups by process-instance key).

### Watch Mode (Development)

Auto-redeploy on file changes during local development:

```bash
c8ctl watch ./my-project
```

Watches `.bpmn`, `.dmn`, and `.form` files and redeploys on save.

### Inspecting Process Instances

List active instances:

```bash
c8ctl list pi
```

Filter by process ID (the BPMN process `id`, exact match):

```bash
c8ctl list pi --id=<bpmnProcessId>
```

Get instance details with variables:

```bash
c8ctl get pi <instanceKey> --variables
```

Dump variable values for a specific instance (use `--fullValue` to avoid truncation):

```bash
c8ctl search variables --processInstanceKey=<key> --fullValue
```

Retrieve the deployed BPMN XML for a process definition:

```bash
c8ctl get pd <key> --xml
```

### Resolving Incidents

Incidents are the cluster's way of pausing an instance when something fails non-recoverably (FEEL error, missing variable, connector failure, job timeout exceeded retries). Always inspect before resolving.

**First-response triage** — when a user reports "instance X is stuck", run these four in sequence to assess before deciding to resolve:

```bash
PI=<instanceKey>
c8ctl get pi $PI                                              # state (ACTIVE = stuck on a step), processDefinitionId
c8ctl search inc --processInstanceKey=$PI                     # any incidents on this PI, with errorType
c8ctl search variables --processInstanceKey=$PI --fullValue   # variables at the failure point
c8ctl get inc <incidentKey> --json                            # full error message
```

The four together usually localise the cause without needing to open Operate.

List active incidents:

```bash
c8ctl list inc
c8ctl list inc --state=ACTIVE
```

*(c8ctl 5.0+)* `list inc` returns only active incidents by default; pass `--state=any` to include resolved ones.

Filter by error message:

```bash
c8ctl search inc --ierrorMessage="Connection refused"
```

Keep `search` for case-insensitive and wildcard filters (`--iname`, `--ierrorMessage`, …): older c8ctl versions ignore them on `list`. From c8ctl 5.0, `search pi|pd|ut|inc|jobs` still works but prints a deprecation notice on stderr (`search variables` is not deprecated).

**Debug workflow** when a process has an incident:

1. **Find the incident** and read the error type + message:

   ```bash
   c8ctl list inc --state=ACTIVE
   ```

2. **Inspect the instance variables** at the failure point:

   ```bash
   c8ctl search variables --processInstanceKey=<key> --fullValue
   ```

3. **Identify root cause**. Common categories:
   - FEEL error (EXTRACT_VALUE_ERROR / CONDITION_ERROR) → cross-ref **camunda-feel** for expression fixes; check for dotted-variable shadowing or null inputs
   - Job worker missing or timing out → check the `<zeebe:taskDefinition type="...">` matches a running worker
   - Connector misconfiguration → cross-ref **camunda-connectors** to fix the element template binding
   - BPMN logic bug → cross-ref **camunda-bpmn** to fix and redeploy

4. **Fix the underlying issue** (BPMN edit, connector reconfig, worker fix, or variable correction).

5. **Resolve the incident** to retry the failed step:

   ```bash
   c8ctl resolve inc <incidentKey>
   ```

Resolving without fixing the root cause just re-triggers the same incident. Always fix first.

### Completing User Tasks

List pending user tasks:

```bash
c8ctl list ut
```

Complete with output variables:

```bash
c8ctl complete ut <taskKey> --variables '{"approved": true, "comments": "Looks good"}'
```

Variable keys must match the form's component `key` values (see **camunda-forms**) — extra keys are ignored; missing required keys block completion downstream.

### Publishing Correlation Messages

Publish a message to wake up a waiting message event in an instance:

```bash
c8ctl publish msg <messageName> --correlationKey=<key> --variables '{"status": "approved"}'
```

The correlation key must match the value resolved from the process's message subscription expression (typically a FEEL expression over a variable, e.g. `=orderId`).

### Cancelling Instances

```bash
c8ctl cancel pi <instanceKey>
```

### Production monitoring loop

Use this lightweight loop for ongoing process health checks:

1. **Scan active incidents** — the command returns a flat JSON list; group by `Type` and `Message` (cut to 50 characters) in your tooling or shell:

   ```bash
   c8ctl list inc --state=ACTIVE --json --fields="Key,Type,Message,Process Instance"
   ```

2. **Measure whether incidents are recurring** by looking for the same `Type` + similar `Message` across multiple instances. The list has no element ID: run `c8ctl get inc <incidentKey> --json` on a few matches to compare `elementId` and the full `errorMessage`. Recurrence signals a process/model/worker defect, not a one-off runtime glitch.
3. **Correlate with variables and instance state** on at least one failing example:

   ```bash
   c8ctl get pi <instanceKey>
   c8ctl search variables --processInstanceKey=<instanceKey> --fullValue
   c8ctl get inc <incidentKey> --json
   ```

4. **Apply the smallest root-cause fix**, then resolve one incident and confirm new instances no longer fail in the same way. Repeat from step 1 until the flat list shows no active incidents of that type.

For SLA and throughput trends (not just incident triage), pair this runbook with your metrics tooling (Operate/Optimize dashboards) and feed findings back into BPMN changes or worker reliability work.

### JSON Output for Scripting

Pass `--json` per call, optionally narrowed with `--fields`. Don't toggle session-wide output mode — see **camunda-c8ctl** for the why.

```bash
c8ctl list pi --json --fields="Key,State,Process ID"
c8ctl list pd --json --fields="Key,Process ID,Version"
```

On `list` and `search`, `--fields` matches the column headers (case-insensitive), not API field names: `bpmnProcessId` selects nothing. Quote headers with spaces, such as `"Process ID"`, so they work on every c8ctl version. `get` returns the API object, so use API field names there (`processInstanceKey`, `elementId`).

```bash
c8ctl get inc <key> --json
```

### Troubleshooting

**Deployment fails** — Run the BPMN lint loop first (see **camunda-bpmn**). Most deploy errors are caught by the linter pre-deploy, provided the Camunda ruleset applies.

**Process won't start** — Verify the process ID matches a deployed definition (`c8ctl list pd`). Check required input variables.

**Instance hangs at a service task** — No worker is registered for that task type, the worker crashed, or the job timed out beyond max retries. Check `c8ctl list jobs --processInstanceKey=<key>` (*(c8ctl 5.0+)* add `--state=any`: `list jobs` shows only `CREATED` and `FAILED` jobs by default, which hides timed-out jobs and jobs with updated retries; before 5.0 `--state=any` is an error) and confirm a worker process is running for the matching task type.

**Repeated identical incidents** — You're resolving without fixing. Read the error message every time; if it doesn't change, the root cause hasn't been addressed.
