---
title: Camunda Marketplace listing fields (listing.md reference)
---

# Camunda Marketplace listing fields

Reference for every part of a `listing.md` in `camunda/marketplace`. The schema is
`src/content.config.ts` in that repository and is validated at build time; a malformed file fails
the build. Where `SKILL.md`, `editing-protocol.md` or `terms.md` differ from this page, they win.

## Key rules for Marketplace copy

These rules apply across all fields:

**US English.** Use color (not colour), optimize (not optimise), real-time (not realtime). Hyphenate
compound adjectives ("data-driven", "rule-based").

**"Connector" terminology.** Always lowercase for the general concept ("Use a connector to
integrate..."). Capitalize "Connector" only in the product name ("Hugging Face Connector"). When
the text means the connector, say so: "the Microsoft Dataverse connector", not "Dataverse" alone.

**ProcessOS.** Write exactly: capital P, capital OS. Never "Process OS", "ProcessOs", or "process
OS". ProcessOS is the AI intelligence layer of the Camunda platform.

**"Process" over "workflow."** Use "process" as the default term. Use "workflow" only in
established compound terms such as "workflow engine".

## About Camunda Marketplace

[Camunda Marketplace](https://marketplace.camunda.com) is where teams discover and use extensions
for Camunda. It contains three listing types, mapped to directory and `type` values:

- **Connectors** (`connectors/`, `connector`): integrate Camunda processes with external tools.
- **Blueprints** (`blueprints/`, `blueprint`): starting-point BPMN process models demonstrating
  business processes or advanced BPMN patterns.
- **Solution accelerators** (`solution-accelerators/`, `solution-accelerator`): offerings built by
  a partner or by Camunda, such as an AI agent or a migration service; listings function as lead
  generation. There is no in-Marketplace purchasing. A solution accelerator has no downloadable
  content, so its availability is always `listing-only`.

A blueprint always has downloadable content (`templates`, `saasTemplate`, `smTemplate`, or
`resources`). A solution accelerator has no downloadable content and is always `listing-only`. A
connector can also be `listing-only` and stays a connector, so missing downloads alone never change
the type. Any listing without downloadable content has `availability: listing-only` and leaves
`templates`, `smTemplate`, `runtimes`, and `connectorTypes` empty. Subcategories such as Agentic
Solutions and Migration Solutions are categories for browsing and filtering, not types. The AI
Agents link on the site filters by the use case `Agentic AI orchestration`. Recognized migration
partners are not self-service: the Technical Partner Manager team vets the partner and the
Marketplace team adds the listing.

Contributors include Camunda Engineering, Camunda employees working independently, partners, and
community members.

## File layout

```
src/content/listings/<type>s/<slug>/listing.md   # frontmatter + markdown body
                                 icon.<ext>       # the listing icon
                                 gallery-1.<ext> # optional image gallery
                                 gallery-2.<ext>
```

The directory path carries the type (`connectors/`, `blueprints/`, `solution-accelerators/`) and the slug.
A listing that belongs to more than one type adds an explicit `type: [...]` frontmatter field.

## Frontmatter fields

Only `id`, `name` and `description` are required. Omit every other field when empty.

### Identity

#### id

A number. The schema requires it, so a `listing.md` without an `id` fails the build. Listings
migrated from AppDirect keep their original product id, which keeps URLs and redirects stable. A
revision never changes the id.

For a new listing, the value depends on the submission path:

- Issue template: the form has no id field. The submission workflow sets the id, so leave it out
  of the pasted values.
- Direct pull request: use the next free id, one higher than the highest `id` in
  `src/content/listings/`. If you cannot read the repository, write `[needs answer]` and ask the
  user to set it before submitting.

#### legacySlug

Old AppDirect URL slug (`/apps/<id>/<slug>`). Set only when it differs from the directory slug.
Used for redirect pages.

#### name (product name)

| Property    | Details |
|---|---|
| Where it appears | Top of the listing page, cards, browse and search |
| Example: Connector | `Hugging Face Connector` |
| Example: Blueprint | `Intelligent Routing with Azure OpenAI` |
| Example: Solution accelerator | `Mortgage Origination` |
| Guidelines | For connectors, always include the word Connector. For blueprints, use a descriptive title that conveys the process. Keep the product name's own casing. No ending punctuation. |

### Creator

#### creatorType

One of `camunda`, `partner`, `community`. Use `camunda` only for Camunda Engineering (the issue
template calls it Camunda Connectors Team). A Camunda employee who submits independent content uses
`community` with `creatorName` set to `Camunda / First Last`.

#### creatorName (company name)

| Property | Details |
|---|---|
| Where it appears | Top of the product page next to the Creator label |
| Example: Camunda Engineering | `Camunda` |
| Example: Camunda employee (independent) | `Camunda / Pierre-Yves Monnet` |
| Example: Partner | `Infosys` |
| Example: Community member | `William Marcq` |
| Guidelines | Never `Camunda Services GmbH` or `Camunda Inc.` |

#### creatorUrl

Link to the creator's website. The issue template requires it.

### Filter facets

All optional, all default to empty: `categories`, `industries` (empty means "any industry"),
`useCases`, `resourceTypes` (BPMN, DMN, Form, Connector Template), `bpmnTypes` (for example
`bpmn:Task`), `runtimes` (`bundle`, `self-hosted`), `connectorTypes` (`inbound`, `outbound`),
`compatibleVersions` (for example `["8.4", "8.5"]`), and `availability` (`open-source`,
`listing-only`, `coming-soon`).

Version compatibility belongs in `compatibleVersions`, not in the copy. Recommend removing version
numbers from prose; that is a judgment call.

### Content

#### description (5-word description)

| Property | Details |
|---|---|
| Where it appears | Cards and search, under the product name |
| Example | `Integrate people in your processes` |
| Guidelines | Aim for approximately five words, but prioritize clarity over strict word count. Grammatically correct and readable. Sentence case. No ending punctuation. |

#### seoDescription (brief overview)

| Property | Details |
|---|---|
| Where it appears | The page's meta description; search results |
| Example: Connector | `Integrate Microsoft Dataverse into Camunda business processes and create, edit, and delete Dataverse entries on the fly.` |
| Guidelines | One or two sentences, about 160 characters; search engines show this text. Guidance from the new-listing issue template, not a hard limit; the schema enforces no length. Must not duplicate the body intro. Complete sentences. Plain text: no line breaks, bullets, or bold. |

### Action targets

All optional: `templates` (list of importable files, each with `url` and optional `id` and
`name`; element templates for a connector, or `.bpmn`, `.dmn`, and `.form` files for a blueprint; use raw downloadable URLs, because the "Use in SaaS" action imports them into Web Modeler), `saasTemplate` (only when different from `templates`), `smTemplate` (Self-Managed
template or repo URL), and `video` (a YouTube or Vimeo URL; provider and id are parsed at build).

### Links and resources

`links`: an object; only set keys appear. Keys: `github`, `docs`, `preview`, `demo`, `support`,
`website`.

`resources`: a list of additional resources, each with `url` and optional `type` and `title`.

#### links.docs (documentation link)

| Property | Details |
|---|---|
| Where it appears | Right side of the product page, labeled Documentation |
| Guidelines | https. A different page from `links.github`, because the listing page shows each URL only once: link to the rendered README (`.../blob/main/README.md`), not the repository root. Camunda Engineering links to docs.camunda.io. Community members and independent Camunda employees link to a GitHub README. Partners link to GitHub or their own docs. |

### Audit

#### lastModified

Date string of the last meaningful content change.

## Markdown body

The body renders as the main content of the detail page. Markdown formatting is supported here;
use it sparingly and consistently with other listings.

### Lead paragraph (optional)

An italic tagline as the first paragraph. Sentence case. No ending punctuation. Must not repeat
the product name or the 5-word description. Start with an active verb where possible.

### Intro (splash description)

Several sentences describing what the product does and the benefits it delivers.

| Property | Details |
|---|---|
| Guidelines | Complete sentences. A strong intro states the problem or status quo, describes what the product does, and explains the business benefit. |

### Features

A `## Features` section. Each feature is a `###` title followed by its description.

The issue-template route removes links, images, and HTML from the body.

**Feature title.** Name of a feature or benefit. Start with an active verb where possible.
Sentence case. No ending punctuation. Passes the actor check (`editing-protocol.md` rule 2).

**Feature description.** One or two sentences expanding on the title. Complete sentences with
ending punctuation. Start with an active verb where possible. Sentence case.

## Images

- `icon.<ext>`: the listing icon, shown on cards and the detail page.
- `gallery-1.<ext>`, `gallery-2.<ext>`, ...: the image gallery on the detail page. Files named `gallery-bpmn-1.<ext>` are process previews and come first.

Supported formats for all images: `png`, `jpg`, `jpeg`, `gif`, `svg`, `webp`. Keep the real format of the file. Do not rename it to `.png`.

No size minimums are enforced in the repository. When the user submits through the issue template,
they provide hosted, downloadable image URLs; the images are added to the listing directory with
these names.

## Contributor type quick reference

| Contributor | creatorType | creatorName | links.docs |
|---|---|---|---|
| Community member | `community` | Individual's name | GitHub README |
| Partner | `partner` | Partner company name | GitHub README or partner docs |
| Camunda employee (independent) | `community` | `Camunda / [First Last]` | GitHub README |
| Camunda Engineering | `camunda` | `Camunda` | docs.camunda.io |

The issue template's "I am a" answers map in `scripts/submit-listing.mjs` in camunda/marketplace:
Community Member to `community`, Camunda Partner to `partner`, and Camunda Connectors Team to
`camunda`. The form keeps Camunda Connectors Team for Camunda's official out-of-the-box connectors
and asks other Camunda employees to choose Community Member. If an independent employee chose
Camunda Connectors Team, change it to `community` and flag it for the reviewer.

## Common issues to catch when reviewing a listing

- **Lead paragraph = product name**: these must be different.
- **seoDescription = intro**: they should differ in length and angle.
- **Title case in sentence-case fields**: `Automate Your Business Processes` should be
  `Automate your business processes`.
- **Ending punctuation on title fields**: remove periods from product name, 5-word description,
  lead paragraph, and feature titles.
- **Missing verb in lead paragraph or feature title**: these should start with an active verb.
- **Passive or vague intro**: it should name the problem, the solution, and the business benefit.
- **Incorrect creatorName format**: never "Camunda Services GmbH" or "Camunda Inc."
- **Connector missing "Connector" in name**: `Hugging Face` should be `Hugging Face Connector`.
- **Docs link pointing to the wrong destination**: Camunda Engineering → docs.camunda.io;
  everyone else → GitHub README or their own docs. Never the same URL as `links.github`.
- **Open-source listing without legal terms**: the linked repository needs a `LICENSE.md` that
  starts with the legal text in `CONTRIBUTING.md` of camunda/marketplace. Flag it if missing.
- **Unnecessary version references**: do not mention "Camunda 8" unless the version is genuinely
  meaningful to the listing (for example, a "Camunda 7 to Camunda 8 migration" blueprint). Version
  numbers add noise; compatibility belongs in `compatibleVersions`.
- **"Workflow" instead of "process"**: use "process" by default. "Workflow" is acceptable only in
  established compound terms such as "workflow engine" and "human workflow".
