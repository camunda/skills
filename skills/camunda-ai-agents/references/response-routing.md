# Routing on an agent response

Use this when a gateway or DMN decision reads a value the agent produced, such as `decision`.

## Why `parseJson` alone is not enough

With `format=text` + `parseJson=true`, the connector parses the whole response text. It strips a ` ``` ` fence only when the fence wraps the entire response. Prose before the JSON makes parsing fail:

```
All three tools have returned. Compiling the final assessment now.

{"claimSummary": "…", "decision": "ESCALATE"}
```

The failure is silent: `responseJson` is missing, `agent.responseJson.decision` evaluates to `null`, and there is no incident on the agent. Models are prone to this after tool rounds, so a single-shot agent with the same settings can work while a tool-calling one fails.

## Choose the extraction

1. **Prefer native JSON with a schema** (`format=json` + `data.response.format.schema`) where the template and provider support it. List the allowed values as an `enum` in the schema. Invalid JSON then raises an incident on the agent instead of a `null` further on.
2. **Otherwise use `parseJson=true` plus a tolerant output mapping**, and tell the model to return only the JSON object, with no text or fence around it. The prompt reduces the problem; it does not remove it.

```feel
=if agent.responseJson.decision != null
  then agent.responseJson.decision
  else {
    allowed: ["APPROVE", "MANUAL_REVIEW", "ESCALATE"],
    matched: extract(agent.responseText, "\"decision\"\s*:\s*\"?[^\",}]*\"?"),
    found: distinct values(for m in matched return replace(m, "^\"decision\"\s*:\s*", "")),
    decision: if count(found) = 1 then allowed["\"" + item + "\"" = found[1]][1] else null
  }.decision
```

Map it on the agent element, for example to `claimDecision`. In BPMN XML, write each `"` in the `source` attribute as `&quot;`.

- `\s*` accepts compact and pretty-printed JSON. A plain `contains(text, "\"decision\": \"ESCALATE\"")` misses `"decision":"ESCALATE"`.
- `found` holds every distinct `decision` value, including unexpected ones such as `"DENY"` or `null`. Two different values give `null`, even if only one is allowed. Do not pick one by order, and do not filter by `allowed` before counting: both can turn a final `"DENY"` into an earlier `"APPROVE"`.
- List only the values the process routes on in `allowed`. Any other single value gives `null`.
- The fallback is a text match, not a parser: it also matches a lone example the model quotes. Use it for short enum values, never for free text, amounts, or nested data.

## Make a bad value visible at the gateway

Give every expected value its own condition (`=claimDecision = "APPROVE"`, and so on). Then choose what happens to `null` or an unexpected value:

- **No default flow:** the gateway raises a `CONDITION_ERROR` incident, and an operator can correct the variable and resolve it. This is a deliberate exception to the safe-default rule in **camunda-bpmn**; record it in the gateway's documentation.
- **Default flow to a human review step:** the instance continues safely without an operator.

Never make a business outcome such as "Approve" the default. A failed parse would then take that path with no error.

Test the failure as well as the happy path: a response with prose before the JSON, one with no usable value, and one with an allowed value followed by an unexpected one. See **camunda-process-test**.
