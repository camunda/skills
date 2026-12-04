# Element-template updates and migrations

Before finalizing a new version of an existing template or a replacement, produce a review-ready migration from the exact source and target templates and representative BPMN. Minimize risk and user effort: account for every meaningful source binding, preserve user decisions, adopt safe target defaults, automate deterministic conversions, and surface only genuine compatibility gaps.

The `updatePaths` contract is supported by `bpmn-js-element-templates` v2.41.0+. This library version does not establish support in a particular Modeler or a minimum c8ctl version; verify the host integration. See the [shared migration specification](https://github.com/camunda/agentic-orchestration-pod/blob/3c022e3b32e4cfeef9ce45f8c82f73ae515af773/initiatives/element-template-migration-tooling/hub-ai-agent-migration/hub-ai-agent-migration.specification.md).

## 1. Inventory source evidence

Pin source/target template IDs and versions. Diff bindings, stored values, defaults (including stored source defaults), dropdown choices, visibility conditions, and target constraints. Trace meaningful settings through the connector contract and runtime: include inputs, headers, outputs, authentication, endpoints, removed fields, and new functionality. Enumerate source-valid branches, not impossible dropdown values.

Account for each source binding as an automatic copy/remap, an intentional target default/drop, or a genuine loss. Show coverage by branch; same-name bindings do not prove equivalent behavior. Distinguish overrides from defaults where stored BPMN permits it.

Keep migration paths separate. Treat existing manual upgrade-guide steps as candidates to automate, not steps to repeat after migration. Inspect c8ctl recipes and separately labeled notes as independent evidence; trace actual recipe values, overrides, and target runtime behavior. Infer only deterministic behavior from evidence; do not resolve FEEL or secrets.

## 2. Present the plan

Write shared `changes` for the majority of users on that migration step (>50%). In a few bullets summarize new capabilities, major configuration reorganizations, what migrates automatically, broadly required deployment actions, and a generic fallback: run the migrated connector and consult an agent or linked guide if it does not work. Put rare provider/backend/auth cases in detailed documentation, not guidance shown to everyone. Call out conscious deprecations in `changes` only when they affect the majority.

Then show a human-readable table grouped by effort:

| Resolution | Source configuration / predicate | Result or remaining gap / action |
|---|---|---|
| Automatic / no action | Exact binding, valid branch, or default case | Target binding/value or why normal update/default is sufficient |
| Target constraints | Exact invalid or missing value | Constraint and expected validation error |
| Manual review/action | Technically valid source configuration that the target may not support | Exact gap and required alternative or edit |

Do not duplicate constraint-covered work, restate dropdown choices, or report source-invalid values as migration failures. Every manual row must identify affected configurations and the gap automation/constraints cannot close. If stored values cannot identify applicability, document exactly what to inspect and how to resolve it; keep rare-case detail out of shared `changes`.

Present the plan for review before implementing it. Ask only about real decisions not answerable from source evidence, then incorporate feedback.

## 3. Declare and apply `updatePaths`

The target template declares an `updatePaths` array in oldest-first order:

- An update path has `beforeVersion`, optional `changes`, and `hints`; it applies to older versions of the declaring template.
- A migration path has `templateId` (the source template ID), optional `message`, `changes`, and `hints`.
- A hint uses full binding descriptors in `from` and `to`; optional `values` remaps stored values. `values["*"]` maps any value not explicitly listed.

```json
{
  "updatePaths": [
    {
      "templateId": "example.rest",
      "message": "Migration to REST v2 is available.",
      "changes": "- URL is now called endpoint.\n- HTTP methods are lower case.\n- Settings migrate automatically.\n- Deploy the v2 worker and a new process version; retain the v1 worker for existing instances.\n- Run the agent. If it does not work as expected, see the [upgrade guide](https://docs.camunda.io/docs/components/connectors/protocol/rest/).",
      "hints": [
        {
          "from": { "type": "zeebe:input", "name": "url" },
          "to": { "type": "zeebe:input", "name": "endpoint" }
        },
        {
          "from": { "type": "zeebe:taskHeader", "key": "method" },
          "to": { "type": "zeebe:taskHeader", "key": "method" },
          "values": { "GET": "get", "POST": "post" }
        }
      ]
    }
  ]
}
```

For a migration, the library resolves the source's update paths first, then the matching migration path, then target update paths declared after it. These steps apply together as one template change on the existing undo stack. `getUpdate(element)` prefers an available migration over a source update and offers one step at a time. `getUpdateDetails(element, target)` returns the first migration message and ordered `changes` for source updates, migration, and target updates. `applyTemplate(element, target)` performs the chosen update or migration.

Hints read **active source properties**. Hints within one path read values from before that path, so swaps do not depend on hint order; later paths see earlier results. Moved values apply with the template change, independent of hint order, but an explicitly selected target preset takes precedence. Missing, empty, inactive-source, or hidden-destination values are not migrated; target defaults and ordinary update behavior apply. Values are stored text: do not infer FEEL or secret results.

In the properties-panel menu, `Update` or `Migrate` applies immediately. `Review changes` is optional and appears when the target declares changes; hosts can handle the `elementTemplates.reviewChanges` event. It is not a required confirmation gate.

For example, concise shared `changes` for a broad AI Agent migration can summarize new capabilities, configuration reorganization, automatic transfers, required deployment work, and an upgrade-guide fallback:

```json
"changes": "- New capabilities include reasoning controls, prompt caching, more model backends and authentication options, and custom chat model providers (Self-Managed/Hybrid).\n- Providers and backends are reorganized: Azure OpenAI and OpenAI-compatible move under OpenAI; Vertex AI moves under Google Gemini.\n- Authentication, supported endpoints, models, prompts, and other shared settings migrate automatically.\n- Make the v2 worker available and deploy a new process version; keep the v1 worker for deployed v1 processes.\n- Run the agent. If it does not work as expected, see the [upgrade guide](https://docs.camunda.io/docs/components/connectors/out-of-the-box-connectors/agentic-ai-aiagent-upgrade/)."
```

Keep rare provider/backend/auth cases in detailed guidance, not this shared `changes` text.

## 4. Validate

Lint templates/BPMN and run migration tests. Apply a sample in the actual host and assert resulting BPMN bindings and values for each valid source branch, version boundary, default/override, and conditional destination. Check constraints and remaining manual actions, then exercise undo/redo and reload. Test connector behavior on a cluster when credentials are already configured and the operation is safe. Otherwise run the strongest fixture/mock checks available and report what remains unverified. Never request or print secret values.

`updatePaths` does not prove complete coverage or runtime equivalence, validate cross-field behavior, or resolve FEEL/secrets. See the released [v2.41.0 example templates and tests](https://github.com/bpmn-io/bpmn-js-element-templates/tree/b831feb7a469bf6c85f95ac3be3876e1bb224004/test/spec/cloud-element-templates/update-paths).
