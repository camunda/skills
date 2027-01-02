# CPT CI setup patterns

Run CPT suites in CI as a quality gate and publish test artifacts.

## Baseline requirements

- Java toolchain compatible with project build
- Maven cache enabled where possible
- Docker available to the test job (CPT/Testcontainers requirement)
- JUnit XML artifact upload from `**/target/surefire-reports/*.xml` (glob covers multi-module layouts)

## GitHub Actions baseline

```yaml
name: process-tests

on:
  pull_request:
  push:
    branches: [main]

jobs:
  cpt:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
          cache: maven
      - name: Run CPT tests (standard Java layout)
        run: mvn test
      - name: Upload Surefire reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: surefire-reports
          path: "**/target/surefire-reports/*.xml"
```

For a Node.js layout, replace the test step with a step that runs from the generated `test/` directory
and sets `NODE_RESOURCE_DIR` to the resource directory declared by the project build:

```yaml
      - name: Run CPT tests (Node.js harness)
        working-directory: test
        env:
          NODE_RESOURCE_DIR: ${{ github.workspace }}/<resource-path-declared-by-project-build>
        run: mvn test
```

## Optional split: process vs integration profile

- Keep the Maven test command on pull requests for fast feedback. For Node.js layouts, run it from
  `test/` with the same `NODE_RESOURCE_DIR` environment setting.
- Run the integration profile (`mvn verify -P integration-test`) on protected branches or scheduled runs,
  using the same working directory and environment setting for Node.js layouts.
- Store required cluster credentials in CI secrets, never in repo files.
- Gate any test that calls a live service, whichever profile it runs in (see below).

## Gating Expensive Operations

The default lifecycle stays offline and credential-free, and live checks stay outside it: see
[three-layer-strategy.md § Live extension points](three-layer-strategy.md#live-extension-points). A gate
enforces that for live tests in the same source tree: they are skipped unless someone opts in.

### When to gate

Gate a test when it needs any of these:

- a real external API, model provider, or identity provider;
- credentials, or calls that cost money or count against a rate limit;
- long waits, such as an authentication flow or model response that can take minutes.

Do not gate a test to hide flakiness in a deterministic suite; fix the test or stub the dependency. A
gated test must not be the only evidence for a required guarantee, because it does not run on pull
requests. Keep a mocked or local-stub test for that guarantee, and never count coverage from gated runs
toward a required coverage goal.

### Name the gate

Use `RUN_<DEPENDENCY>_TESTS`, with `true` as the only enabling value. Use one variable per dependency, so
opting in to one never triggers another. Record each gate in the test specification.

| Variable | Enables |
|---|---|
| `RUN_BEDROCK_TESTS` | Calls to models on Amazon Bedrock |
| `RUN_OPENAI_TESTS` | Calls to another LLM provider (one variable per provider) |
| `RUN_OAUTH_TESTS` | Token requests to a real identity provider and the API behind it |

### Annotate the test class

Use JUnit's `@EnabledIfEnvironmentVariable`. Put live tests in their own class and annotate the **class**.
With the annotation only on a method, CPT still starts its runtime before the method is skipped, so the
skipped test still needs Docker.

Bedrock: an AI agent process that calls the real model through the Connectors runtime:

```java
@SpringBootTest(properties = {
    "camunda.process-test.connectors-enabled=true",
    "camunda.process-test.connectors-secrets.AWS_ACCESS_KEY=${AWS_ACCESS_KEY_ID}",
    "camunda.process-test.connectors-secrets.AWS_SECRET_KEY=${AWS_SECRET_ACCESS_KEY}",
    "camunda.process-test.assertion.timeout=PT2M" // 8.9+; the default is 10 seconds
})
@CamundaSpringProcessTest
@TestDeployment(resources = "processes/support-agent.bpmn")
@EnabledIfEnvironmentVariable(named = "RUN_BEDROCK_TESTS", matches = "true")
class BedrockLiveTest {

    @Autowired private CamundaClient client;

    @Test
    void shouldAnswerThroughBedrock() {
        final ProcessInstanceEvent instance = client.newCreateInstanceCommand()
            .bpmnProcessId("support-agent")
            .latestVersion()
            .variables(Map.of("request", "Where is order 4711?"))
            .send()
            .join();

        // Assert the path, never the model's wording.
        assertThat(instance).hasCompletedElements("SupportAgent").isCompleted();
    }
}
```

OAuth: a REST connector that gets a token from a real identity provider:

```java
@SpringBootTest(properties = {
    "camunda.process-test.connectors-enabled=true",
    "camunda.process-test.connectors-secrets.OAUTH_TOKEN_URL=${OAUTH_TOKEN_URL}",
    "camunda.process-test.connectors-secrets.OAUTH_CLIENT_ID=${OAUTH_CLIENT_ID}",
    "camunda.process-test.connectors-secrets.OAUTH_CLIENT_SECRET=${OAUTH_CLIENT_SECRET}",
    "camunda.process-test.assertion.timeout=PT1M" // 8.9+
})
@CamundaSpringProcessTest
@TestDeployment(resources = "processes/customer-lookup.bpmn")
@EnabledIfEnvironmentVariable(named = "RUN_OAUTH_TESTS", matches = "true")
class OAuthLiveTest {

    @Autowired private CamundaClient client;

    @Test
    void shouldCallApiWithOAuthToken() {
        final ProcessInstanceEvent instance = client.newCreateInstanceCommand()
            .bpmnProcessId("customer-lookup")
            .latestVersion()
            .variables(Map.of("customerId", "test-customer"))
            .send()
            .join();

        assertThat(instance).hasCompletedElements("LookUpCustomer").isCompleted();
    }
}
```

`assertThat` is the static import from `io.camunda.process.test.api.CamundaAssert`. The BPMN refers to
the secrets as `{{secrets.AWS_ACCESS_KEY}}`; see [connectors-runtime.md](connectors-runtime.md). On 8.8,
call `CamundaAssert.setAssertionTimeout(...)` instead of setting the timeout property.

### Run locally

`mvn test` reports gated tests as skipped. To opt in, export the credentials and set the gate for one
command:

```bash
RUN_BEDROCK_TESTS=true mvn test -Dtest=BedrockLiveTest
```

Do not set a gate in a shell profile or a committed file: that makes the default run live.

### Run in GitHub Actions

Set the gate only in a dedicated job. Leave the pull-request workflow above unchanged, and do not make
the live job a required check.

```yaml
name: live-tests

on:
  workflow_dispatch:
  schedule:
    - cron: '0 3 * * 1'

jobs:
  bedrock:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    env:
      RUN_BEDROCK_TESTS: 'true'
      AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
      AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
          cache: maven
      - name: Check credentials
        run: |
          : "${AWS_ACCESS_KEY_ID:?secret is not set}"
          : "${AWS_SECRET_ACCESS_KEY:?secret is not set}"
      - name: Run Bedrock tests
        run: mvn test -Dtest=BedrockLiveTest
      - name: Upload Surefire reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: surefire-reports-bedrock
          path: "**/target/surefire-reports/*.xml"
```

- `timeout-minutes` stops a hung authentication or model call.
- The credentials check makes a missing secret fail at once. Do not turn missing credentials into a
  second skip condition: the live job would pass without testing anything.
- Add one job per dependency, each with only its own gate and secrets.

JUnit reference: [conditional test execution](https://docs.junit.org/current/writing-tests/conditional-test-execution.html)
and [`@EnabledIfEnvironmentVariable`](https://docs.junit.org/current/api/org.junit.jupiter.api/org/junit/jupiter/api/condition/EnabledIfEnvironmentVariable.html).

## Common CI failure causes

- Docker unavailable on runner
- Missing test resources in `@TestDeployment`
- Branch-specific test data assumptions not mirrored in CI environment

When failures are recurrent, feed them back into [run-and-diagnose.md](run-and-diagnose.md) and harden the suite.
