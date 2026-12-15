# Element-template updates and migrations

Use this guide before finalizing a new version of an existing template or a replacement. Aim for complete value coverage and a one-click result: preserve user choices, use target defaults for new behavior, and surface only real compatibility gaps.

`updatePaths` is supported by `bpmn-js-element-templates` v2.41.0+. Verify support in the target host; this library version does not establish a Modeler or c8ctl minimum. See the [shared migration specification](https://github.com/camunda/agentic-orchestration-pod/blob/3c022e3b32e4cfeef9ce45f8c82f73ae515af773/initiatives/element-template-migration-tooling/hub-ai-agent-migration/hub-ai-agent-migration.specification.md).

## 1. Inventory

Pin source and target template IDs and versions. Compare binding identities, stored values and defaults, valid choices, activation conditions, and target constraints. Trace meaningful settings through the connector contract, runtime, upgrade docs, and c8ctl recipes; treat manual upgrade steps as candidates to automate. Enumerate valid source configurations, not impossible values.

Account for every meaningful source binding as preserved/remapped, intentionally dropped or replaced by a target default, or genuinely incompatible. Check coverage by configuration branch; same-name bindings do not prove equivalent behavior. Stored values cannot resolve FEEL expressions or secrets.

## 2. Plan

Before editing, show a human-readable plan grouped by resolution:

| Resolution | Source configuration | Result or action |
|---|---|---|
| Automatic | Binding and valid branch | Target binding/value, or why normal update/default behavior is sufficient |
| Constraint | Invalid or missing value | Target constraint and expected validation error |
| Manual | Valid source configuration the target cannot support | Exact gap and required alternative or edit |

Do not repeat constraint-covered work, dropdown choices, or source-invalid cases. Every manual row needs a concrete applicability condition and action. Write `changes` for users: describe material differences from the source, what migrates automatically, and any action needed to finish manually. State the affected configuration and exact action; do not imply that migration performs it. Because the same text is shown for every element, focus on information relevant to most users (>50%). Call out intentional deprecations with their applicability and required action. Put rare configuration details in linked documentation, with a concise pointer in `changes` when users need it.

Example of concise shared guidance:

```json
{
  "changes": "- New capabilities include reasoning controls, prompt caching, more model backends and authentication options, and custom chat model providers (Self-Managed/Hybrid).\n- Providers and backends are reorganized.\n- Authentication, supported endpoints, models, prompts, and other shared settings migrate automatically.\n- Run the agent. If it does not work as expected, see the [AI Agent upgrade guide](https://docs.camunda.io/docs/components/connectors/out-of-the-box-connectors/agentic-ai-aiagent-upgrade/)."
}
```

## 3. Get feedback

Review the plan with the user before implementation. Ask only about decisions that source evidence cannot resolve.

## 4. Implement and verify

The target template declares `updatePaths` in order. An update path uses `beforeVersion`; a cross-template migration uses `templateId`. Add a hint only when normal target defaults and update behavior would not produce the intended value. If a target default already provides the right behavior, omit the hint. Hints use full binding descriptors in `from` and `to`; optional `values` remaps stored values, with `values["*"]` as the fallback.

```json
{
  "updatePaths": [
    {
      "templateId": "example.rest",
      "message": "Migration to REST v2 is available.",
      "changes": "URL is now called endpoint; HTTP methods are lower case.",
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

For a migration, source update paths run first, then the matching migration path, then target updates. They apply as one template change. `getUpdate` offers one update or migration; `getUpdateDetails` returns the ordered message and `changes`; `applyTemplate` applies it.

Hints read active source values from before each path; later paths see earlier results, so hints can swap bindings. An explicit target preset takes precedence. Missing, empty, inactive, or hidden values are not migrated; target defaults and normal update behavior apply. `Review changes` is optional, not a confirmation gate.

Lint templates and BPMN, then test representative migrations across valid branches, version boundaries, defaults/overrides, and conditional destinations. Assert resulting bindings and values; check constraints, manual actions, undo/redo, and reload. Test connector behavior on a cluster when already configured and safe; otherwise run fixture/mock checks and report what remains unverified. Never request or print secret values.

`updatePaths` does not prove complete coverage or runtime equivalence, validate cross-field behavior, or resolve FEEL/secrets. See the released [v2.41.0 examples and tests](https://github.com/bpmn-io/bpmn-js-element-templates/tree/b831feb7a469bf6c85f95ac3be3876e1bb224004/test/spec/cloud-element-templates/update-paths).
