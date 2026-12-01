---
title: Marketplace listing editing protocol
status: draft
---

# Editing protocol

Six judgment rules for drafting and revising Marketplace listings. Each one exists because of a failure seen in an editing session on submitted listings.

## 1. Minimal intervention

Keep the submitter's meaning and voice. Change what a rule requires, or what is unclear. A listing that reads differently from how you would have written it is not a defect.

## 2. Actor check (feature titles)

Before writing an imperative feature title, name its subject. An imperative's subject is the reader.

- `Native Camunda Modeler Integration` rewritten as `Ship a native Camunda Modeler template` claims the reader ships the template, when the product includes it.
- `Docker-Ready Setup` rewritten as `Extend the official Docker Compose setup` claims the reader extends it, when the connector does.

If the actor is the product, do not use an imperative. Rewrite the title so it describes what the reader does or gets, or as a sentence-case noun phrase. This applies to new and existing titles alike; record each rewrite as a judgment call.

This applies to titles only. Descriptions may take the product as subject. Good listings pair reader-subject titles (`Score up to 1,000 customers concurrently per instance`) with product-subject descriptions (`Provides high-performance iteration...`).

## 3. Outcome over mechanism

The splash description covers the problem or status quo, what the product helps the reader achieve, and the business benefit. Features cover the mechanics: endpoints, URLs, environment variables, secrets and authentication, API and method names, message formats and payload schemas, model names, templates, configuration and setup steps.

Some overlap is fine. Most specific detail belongs in features.

This is not a length rule. A good blueprint's splash description runs 862 characters; a rejected one ran 875. What fills the space separates them, not the length.

## 4. Fact traceability

Every claim you add to the copy maps to an item in the fact inventory from the Ground stage. No invented benefits, no inferred capabilities, no invented problem statements, no plausible detail that the source does not support. Where the source is unclear, ask.

A claim you inferred does not go into a field even if you flag it; offer it under Open questions instead.

This applies to what you write, not to the submitter's own claims. Keep a claim the submitter made; if it looks doubtful, flag it rather than delete it.

## 5. Flag, don't fix, for positioning

Report these; do not edit them:

- Fields the listing editor does not own: contributor-type tags, category tags, version tags, images.
- Positioning concerns, such as Self-Managed wording throughout that implies the product does not support SaaS.
- Facts that need the submitter's input.
- Claims that could not be checked against the documentation.

## 6. No agent language for non-agents

A connector that calls an LLM once, with no loop and no tool selection by the model, is not an agent (see `terms.md`, AI and agents). Describing a connector as feeding an agent is correct; describing it as being one is not. Example of correct wording: "before an AI agent or a human sees them."
