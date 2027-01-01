---
title: Terms for Marketplace listings
status: current
---

# Terms for Marketplace listings

Read this file every time, before drafting or checking any field. It lists only the Camunda terminology and writing-style rules that come up in Marketplace listings. Sources: Camunda terminology guidelines (T), product naming (N), technical writing glossary (G), AI glossary (A), punctuation guidelines (P), writing style guidelines (W), and the Marketplace listing guidelines (M). (D) means current usage on docs.camunda.io, version 8.10.

**How to apply.** Casing and spelling fixes are mechanical: make them. Swapping one word for another changes meaning, so treat it as a judgment call and record the decision. Never change text inside URLs, commands, code, CLI flags or MIME types. These rules apply to prose only. Never change schema values in the frontmatter, such as `availability: open-source`, `runtimes: self-hosted`, or `type`: the schema rejects other spellings and CI fails.

## Contents

- [Camunda and versions](#camunda-and-versions)
- [Product components (capitalized)](#product-components-capitalized)
- [Generic terms (lowercase)](#generic-terms-lowercase)
- [Process vs. workflow](#process-vs-workflow)
- [BPMN elements](#bpmn-elements)
- [AI and agents](#ai-and-agents)
- [Formats and technical names](#formats-and-technical-names)
- [US English](#us-english)
- [Other spelling](#other-spelling)
- [Punctuation](#punctuation)

## Camunda and versions

| Write | Not | Notes |
|---|---|---|
| Camunda | Camunda 8, C8, Camunda Platform 8, Camunda Cloud SaaS, SaaS Camunda | Listings say "Camunda". Override of T rule 4 for Marketplace copy (Marketplace style decision, 2026-09-15). Source: N, G |
| Camunda 7 | C7 | Only when the listing is specific to Camunda 7. Source: N |
| Camunda 8 Run | Camunda Run, C8 Run | Product name; keep the 8. |
| Camunda 7, Camunda 8 | Camunda | Keep the version numbers only where the distinction is the point of the listing, such as a Camunda 7 to Camunda 8 migration blueprint. Source: M |
| ProcessOS | Process OS, ProcessOs, process OS | Capital P, capital OS. Source: M |
| the Camunda platform | the Camunda Platform | "platform" lowercase. Source: N |
| (remove) | from 8.5, 8.5+, Camunda 8.5 and later | Version compatibility goes in tags. Recommend removing; judgment call. |
| edition | plan | Source: N |
| Self-Managed | on-prem, on-premises, self-managed | Source: T rule 3, G |
| SaaS | Software as a Service (SaaS) | No spell-out; fields render separately. Override of T rule 5 (Marketplace style decision, 2026-09-15). |

## Product components (capitalized)

Modeler, Desktop Modeler, Web Modeler, Zeebe, Zeebe Broker, Operate, Tasklist, Optimize, Identity, Management Identity, Hub, Orchestration Cluster (full entity only), Camunda Forms (the product), Camunda Marketplace. Camunda 7 only: Workflow Engine, Decision Engine, Cockpit. Source: N, G.

- Write the component name alone: "Hub", "Modeler". If the submitted text uses a "Camunda" prefix ("Camunda Hub", "Camunda Operate"), keep one prefixed mention of each component across the listing, usually in the splash description, and drop the prefix from that component's other mentions. A component mentioned once keeps its prefix. Do not add "Camunda" where the submitter did not use it (Marketplace style decision, 2026-10-14).

## Generic terms (lowercase)

connector, connectors, connector SDK, connector runtime, connectors container, element template, blueprint, blueprints, agents, forms, process, process instance, cluster, the cloud, web, internet. Source: N, G.

- "blueprint", not "process blueprint". In Marketplace copy the shorter word is enough (Marketplace style decision, 2026-10-14). A blueprint's name does not need to contain "blueprint".
- "Connector" is capitalized only in the product name field (Listing Info), which must contain it: `Amazon Bedrock Connector`. Everywhere else, including when copy mentions a Camunda connector, it is lowercase: "The Amazon Bedrock connector lets you...", "the AI Agent connector". This applies even where the technical docs differ (Marketplace style decision, 2026-10-14).
- When the text means the connector, say so: "the Microsoft Dataverse connector", not "Dataverse" alone. "Dataverse" alone refers to Microsoft's product. Source: M
- The part before "connector" keeps the vendor's or product's own name: Amazon SQS, not AWS SQS; AWS Lambda, not Amazon Lambda. Source: G.

## Process vs. workflow

Prefer "process". Allowed exceptions: workflow engine, workflow patterns, advanced workflow patterns, workflow automation tools, human workflow. Source: T.

| Write | Not |
|---|---|
| process, business process | workflow (meaning a process) |
| process model | workflow model, process definition, process template |
| process automation | workflow automation, business process automation, BPM |
| end-to-end business process | end-to-end workflow |
| workflow engine | process engine |

## BPMN elements

| Write | Not | Notes |
|---|---|---|
| sub-process, sub-processes | subprocess, sub process | All kinds: ad-hoc sub-process, embedded sub-process, event sub-process. Capitalize only at the start of a sentence or title. The docs and the BPMN specification are inconsistent, so expect this often (Marketplace style decision, 2026-10-14). |
| ad-hoc | adhoc, ad hoc | As in "ad-hoc sub-process". |
| service task, user task, script task, job worker, sequence flow | Service Task, User Task | Lowercase. Source: D |

## AI and agents

Source: A, D.

- A connector that calls an LLM is not an agent. It can feed an agent or be used by one.
- "agentic orchestration", not "agent orchestration", when describing what Camunda does.
- Never "enterprise agentic automation" or "EAA".
- The two agent types are "Camunda AI agent" and "external agent".
- Camunda connector names follow the connector rule above: AI Agent connector, MCP Client connector, MCP Remote Client connector, Vector Database connector. Element template names: AI Agent Task, AI Agent Sub-process. Generic uses stay lowercase: "an AI agent", "MCP clients", "a vector database".
- Lowercase generic terms: agentic orchestration, agentic AI, agent loop, tool, tool calling, tool definitions, system prompt, model provider, embedding model, vector store, vector database, MCP server.
- human-in-the-loop, hyphenated and lowercase. Not "human in the loop".
- LLM and MCP stay as acronyms, like the others below. "LLM model" is redundant: write "LLM" or "model".

| Write | Not | Source |
|---|---|---|
| Amazon Bedrock | AWS Bedrock | D |
| Google Vertex AI | Google VertexAI | D |
| OpenAI, Azure OpenAI | Open AI, OpenAi | D |
| Elasticsearch, OpenSearch | ElasticSearch, Opensearch | D |

## Formats and technical names

| Write | Not | Notes |
|---|---|---|
| JAR | jar | Format name. Dotted extension stays lowercase: `.jar`. Same pattern for XML, JSON, YAML. Source: G |
| REST API, REST APIs | Rest API | Source: G |
| OpenAPI | Open API | The specification. Source: G |
| API client | Api client | Source: G |
| ID | Id, id | Outside code. Source: G |
| element template | Element Template | Source: G |
| Docker, Docker Compose, Docker Hub, Docker Desktop | docker, Docker compose | Source: G |
| Kubernetes ConfigMap | Configmap, Config Map | Source: G |
| Ingress | ingress | Source: G |

## US English

All listing copy is US English, following AP style. Source: W.

- American spelling: analyze, capitalize, organize, optimize, color, behavior, center, license (noun and verb), catalog, modeling, canceled. Not analyse, capitalise, organise, optimise, colour, behaviour, centre, licence, catalogue, modelling, cancelled. Spelling fixes are mechanical.
- Oxford comma in lists of three or more: "GitHub, Jira, and Confluence".
- "real-time", not "realtime". Hyphenate compound adjectives before a noun: "data-driven", "rule-based". Source: M
- No Latin abbreviations: "for example", not "e.g."; "that is", not "i.e.".
- Numbers: spell out one through nine in prose; numerals for 10 and above. Technical terms and versions keep their digits ("1-based", "8.5"). Percentages as numerals with the % symbol (10%).
- "if", not "whether or not".
- Gender-neutral: "they" for a person or group, "it" for a company.
- Umlauts written out with an "e" (ü becomes ue: Rücker becomes Ruecker).
- Leave names, product names, quoted UI text, URLs and code exactly as written, even when they use British spelling.

## Other spelling

| Write | Not | Notes |
|---|---|---|
| open source | open-source | No hyphen, even before a noun. Source: T rule 6. Not for the frontmatter value `availability: open-source`, which keeps its hyphen. |
| email | e-mail | Source: T rule 7 |
| GitHub, LinkedIn, Salesforce | Github, Linkedin, SalesForce | Match the brand's own casing. Source: T rule 8 |
| log in (verb), login (noun) | login (verb) | Source: G |
| patch | hotfix | Interim until the glossary's two Hotfix entries are reconciled (Marketplace style decision, 2026-09-15). Judgment call. |

## Punctuation

- No em dashes anywhere. Rewrite the clause rather than swapping in another character. En dashes in ranges are fine. Override of P (Marketplace style decision, 2026-09-15).
- Acronyms stay as written: SaaS, API, BPMN, DMN, FEEL, JSON, REST, LLM, MCP.
