# Canonical sources

The authoritative sources for Camunda Process Test (CPT). Use them to check this skill for drift after a
CPT release, or to settle a question the other references do not answer. If a source and this skill
disagree, the source for the user's CPT version wins.

All URLs below were checked on 2027-01-01.

## Releases and source code

CPT is developed in the `camunda/camunda` monorepo and released with it; it has no repository of its own.

| Source | Use it for |
|---|---|
| [GitHub releases](https://github.com/camunda/camunda/releases) | Changes per version. CPT entries are usually prefixed `[CPT]`. |
| [8.10](https://docs.camunda.io/docs/reference/announcements-release-notes/8100/8100-release-notes/), [8.9](https://docs.camunda.io/docs/reference/announcements-release-notes/890/890-release-notes/), [8.8](https://docs.camunda.io/docs/reference/announcements-release-notes/880/880-release-notes/) release notes | New CPT features per minor version; the basis for `*(8.9+)*` tags |
| [8.10](https://docs.camunda.io/docs/reference/announcements-release-notes/8100/8100-announcements/), [8.9](https://docs.camunda.io/docs/reference/announcements-release-notes/890/890-announcements/), [8.8](https://docs.camunda.io/docs/reference/announcements-release-notes/880/880-announcements/) announcements | Breaking changes, deprecations, supported environments |
| [CPT source](https://github.com/camunda/camunda/tree/main/testing) | Unreleased behavior on `main`. For a released minor, use its branch: [8.10](https://github.com/camunda/camunda/tree/stable/8.10/testing), [8.9](https://github.com/camunda/camunda/tree/stable/8.9/testing), [8.8](https://github.com/camunda/camunda/tree/stable/8.8/testing). |
| [Example project](https://github.com/camunda/camunda/tree/main/testing/camunda-process-test-example) | Working tests maintained with the library |

Do not use the monorepo's [CHANGELOG.md](https://github.com/camunda/camunda/blob/main/CHANGELOG.md) for
CPT: its newest entry is 8.3.0, which predates CPT. Use the GitHub releases.

## Documentation

These pages describe the latest stable minor. For another version, insert it after `/docs/`, for example
[`/docs/8.9/…`](https://docs.camunda.io/docs/8.9/apis-tools/testing/getting-started/), or
[`/docs/next/…`](https://docs.camunda.io/docs/next/apis-tools/testing/getting-started/) for unreleased
changes. Not every page exists in every version.

| Page | Check against |
|---|---|
| [Getting started](https://docs.camunda.io/docs/apis-tools/testing/getting-started/): prerequisites, install, coverage report | [setup.md](setup.md), coverage steps in `SKILL.md` |
| [Configuration](https://docs.camunda.io/docs/apis-tools/testing/configuration/): runtime, coverage report and judge properties | [setup.md](setup.md), [test-context.md](test-context.md) |
| [JSON test cases](https://docs.camunda.io/docs/apis-tools/testing/json-test-cases/): instruction and selector reference *(8.9+)* | [authoring.md](authoring.md) |
| [Assertions](https://docs.camunda.io/docs/apis-tools/testing/assertions/) | [authoring.md](authoring.md), [test-context.md](test-context.md) |
| [Utilities](https://docs.camunda.io/docs/apis-tools/testing/utilities/): mocks, clock, job completion, conditional behavior | [test-context.md](test-context.md), [coverage-strategy.md](coverage-strategy.md) |
| [Connectors](https://docs.camunda.io/docs/apis-tools/testing/connectors/) | [connectors-runtime.md](connectors-runtime.md) |
| [Testing process definitions](https://docs.camunda.io/docs/components/best-practices/development/testing-process-definitions/) (best practice) | [three-layer-strategy.md](three-layer-strategy.md), [coverage-strategy.md](coverage-strategy.md) |

## Schema, artifacts, and API

| Source | Use it for |
|---|---|
| JSON test case schema: [8.10](https://camunda.com/json-schema/cpt-test-cases/8.10/schema.json), [8.9](https://camunda.com/json-schema/cpt-test-cases/8.9/schema.json) | Exact instruction names, required fields, and enums for `.test.json` |
| Maven metadata: [`camunda-process-test-spring`](https://repo1.maven.org/maven2/io/camunda/camunda-process-test-spring/maven-metadata.xml), [`camunda-process-test-java`](https://repo1.maven.org/maven2/io/camunda/camunda-process-test-java/maven-metadata.xml) | Published versions |
| [Maven Central page](https://central.sonatype.com/artifact/io.camunda/camunda-process-test-spring) | Dependency details of the Spring artifact |
| Javadoc: [`camunda-process-test-java`](https://javadoc.io/doc/io.camunda/camunda-process-test-java/latest/index.html), [`camunda-process-test-spring`](https://javadoc.io/doc/io.camunda/camunda-process-test-spring/latest/index.html) | Java signatures |

When checked, javadoc.io's `latest` was an 8.10 alpha. For a released version, use the `-javadoc.jar`
next to the artifact on Maven Central, or the matching `stable/` branch.

## Refresh the skill

1. Find the latest patch of each supported minor in the Maven metadata, and compare it with the versions
   named in this skill.
2. Read the releases and release notes published since the last refresh. Note every CPT change.
3. Compare each affected page, the schema, and the Java API with the reference in the table above.
4. Fix what drifted. Tag features above 8.8 with the version that introduced them, and confirm behavior
   with a test run where the sources are unclear.
5. Re-check every URL on this page, then update the date at the top.
