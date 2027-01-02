# Changelog

## [1.2.0](https://github.com/camunda/skills/compare/v1.1.0...v1.2.0) (2027-01-02)


### Features

* **camunda-process-test:** add canonical sources and live-test gates ([#164](https://github.com/camunda/skills/issues/164)) ([8396cc3](https://github.com/camunda/skills/commit/8396cc399a83c96984f4fe763a49962873eaedd3)), closes [#54](https://github.com/camunda/skills/issues/54) [#57](https://github.com/camunda/skills/issues/57)
* **camunda-process-test:** add guidance for testing agentic processes ([#167](https://github.com/camunda/skills/issues/167)) ([0407734](https://github.com/camunda/skills/commit/04077345bfac036d41c81e0c4ced3e2d4a8a2156)), closes [#47](https://github.com/camunda/skills/issues/47) [#48](https://github.com/camunda/skills/issues/48) [#49](https://github.com/camunda/skills/issues/49) [#50](https://github.com/camunda/skills/issues/50)
* **camunda-process-test:** define test plans and layered evidence ([#114](https://github.com/camunda/skills/issues/114)) ([86d3628](https://github.com/camunda/skills/commit/86d3628dd098ecb84793630a6c727be9b418752b))


### Fixes

* **camunda-job-workers:** use current Spring starter property names ([#158](https://github.com/camunda/skills/issues/158)) ([1d25a9c](https://github.com/camunda/skills/commit/1d25a9c939326f42266c77987f3d11e37cce3b83)), closes [#93](https://github.com/camunda/skills/issues/93)
* **camunda-process-test:** correct AHSP completion and test display names ([#161](https://github.com/camunda/skills/issues/161)) ([b219e86](https://github.com/camunda/skills/commit/b219e8632e179c7bad17f2d61c14a52d0ec8e8e7)), closes [#39](https://github.com/camunda/skills/issues/39)
* **camunda-process-test:** read coverage from report.json ([#160](https://github.com/camunda/skills/issues/160)) ([8cdd266](https://github.com/camunda/skills/commit/8cdd266b75fddf277315c8cd102735c2b564da25)), closes [#41](https://github.com/camunda/skills/issues/41) [#56](https://github.com/camunda/skills/issues/56)
* **camunda-process-test:** use camunda.process-test property prefix for connectors ([#159](https://github.com/camunda/skills/issues/159)) ([23f52d2](https://github.com/camunda/skills/commit/23f52d2dbbf68742296ea4b19ef7af6ac952654c)), closes [#92](https://github.com/camunda/skills/issues/92)

## [1.1.0](https://github.com/camunda/skills/compare/v1.0.0...v1.1.0) (2027-01-01)


### Features

* **camunda-ai-agents:** link the Agentic Orchestration book ([5f51f44](https://github.com/camunda/skills/commit/5f51f440a8f029d7a90191e7d637cfb5ae865636))
* **camunda-ai-agents:** link the Agentic Orchestration book as further reading ([1a1642d](https://github.com/camunda/skills/commit/1a1642d0e04a07478ef688b0cfc68a33d6078157))
* **camunda-ai-agents:** move book pointer under Authoritative References and simplify ([08be3f9](https://github.com/camunda/skills/commit/08be3f9e192396a7be71b466ce0478a84a5f576e))
* **camunda-ai-agents:** v2 element template guidance and v1 to v2 upgrade ([#121](https://github.com/camunda/skills/issues/121)) ([d1cb382](https://github.com/camunda/skills/commit/d1cb3826cd3d9c521b97ebbb78af9f98bb00d5f5))
* **camunda-c8ctl:** guide full local setup with c8ctl setup ([#149](https://github.com/camunda/skills/issues/149)) ([261d717](https://github.com/camunda/skills/commit/261d717ad5a7993af57b3b7839cff09aa9fe471b))
* **camunda-marketplace:** add approval-gated submit stage ([7432156](https://github.com/camunda/skills/commit/7432156bd34581fe386b69598418ef235059493f))
* **camunda-marketplace:** add marketplace listing contribution skill ([214171c](https://github.com/camunda/skills/commit/214171cfd757c0201bbf15a842978a124929056f))
* **camunda-marketplace:** add marketplace listing contribution skill ([6c9a633](https://github.com/camunda/skills/commit/6c9a6336efb5a0169b15432ab0134222d52624f0))
* **ci:** guard plugin manifest version consistency ([9dd532c](https://github.com/camunda/skills/commit/9dd532cc1a3619317d974e372be90899b8ad70f4))
* **compatibility:** declare per-skill requires{} dependency envelope ([24864a1](https://github.com/camunda/skills/commit/24864a1b1da7ccd1781a3c2ba609d59605ce5713))
* **evals:** bridge eval-defined tools to Copilot; keep ai-agents in the matrix ([74ce69e](https://github.com/camunda/skills/commit/74ce69e441f462bd656ef312a9eec93045984a2a))
* **evals:** writable npm prefix for the sandbox agent; bake Copilot CLI into with-c8ctl ([461f75e](https://github.com/camunda/skills/commit/461f75e702934892c7a1e6e3ee2ab334b5a5e049))
* **evals:** writable npm prefix for the sandbox agent; bake Copilot CLI into with-c8ctl ([7ed3bbd](https://github.com/camunda/skills/commit/7ed3bbd93f6f9280b84da7a4892e99a540bb745d))
* **repo:** automate bundle releases with release-please ([1304ec2](https://github.com/camunda/skills/commit/1304ec249b382c8abfddb551d517ca0a733243f2))
* **repo:** publish compatibility triple in release notes and README ([ac78c45](https://github.com/camunda/skills/commit/ac78c45317e5dd8c1d2aaf59243fbba39c7c7036))
* semantic versioning for stable skill deployments ([95b1455](https://github.com/camunda/skills/commit/95b1455b6bbfb13768270a721218f8350d43cba0))
* **skills:** gate camunda-forms on a clean schema validation ([46baf78](https://github.com/camunda/skills/commit/46baf78f4cf12db9f91e6cb1e4f250a4d08ab6c4))
* **skills:** improve skill discoverability with situation-first descriptions ([#125](https://github.com/camunda/skills/issues/125)) ([8802b5d](https://github.com/camunda/skills/commit/8802b5dead8a86fc7d446efbc8f52dac99cd5442))
* **skills:** loop BPMN-producing skills on c8ctl bpmn lint ([976917c](https://github.com/camunda/skills/commit/976917c1b9203f6dffc9d7830fbe0495ffc61559))
* **skills:** validate-until-clean gate for BPMN, DMN and Forms ([65634f2](https://github.com/camunda/skills/commit/65634f22ed80e06c4053fa06fe79a0401010ea03))


### Fixes

* **camunda-ai-agents:** lint-clean gate after the v1 to v2 upgrade ([7932970](https://github.com/camunda/skills/commit/7932970520ce872e6bd7cebaf1df3635815ee35d))
* **camunda-bpmn:** add flow refs to intermediate catch examples ([b508f70](https://github.com/camunda/skills/commit/b508f70787fdefef61ed22c8608626fb33498cb7))
* **camunda-bpmn:** document XSD child order for event definitions ([8510558](https://github.com/camunda/skills/commit/85105585961e8ae79b0348c7bfe36e84418e943e))
* **camunda-bpmn:** order flow refs before event definitions in catalog examples ([39bd5bb](https://github.com/camunda/skills/commit/39bd5bbca1f0c1af7493d8c767ace1c90cd8a8e7))
* **camunda-bpmn:** require c8ctl 3.1.0 for the lint ruleset check ([2752d2e](https://github.com/camunda/skills/commit/2752d2ed3d2519c47f861b0b499fa8b65471836c))
* **camunda-dmn:** frame the trigger as rules living outside code ([ba3c924](https://github.com/camunda/skills/commit/ba3c924a924fbb8a9e0d072a99f725ca2e0b01e1))
* **camunda-dmn:** state the lint loop on the single-file gate ([d35e19d](https://github.com/camunda/skills/commit/d35e19df378231c78e54a2350893e441557e3a1a))
* **camunda-marketplace:** address Copilot review findings ([97177ff](https://github.com/camunda/skills/commit/97177ff9a8eb0f4f944fd084b2a0c6821ef8f2b7))
* **camunda-marketplace:** address second Copilot review ([1df048f](https://github.com/camunda/skills/commit/1df048f8ad7dd51fd70e2d640950ca0ac84588fc))
* **camunda-marketplace:** AI Agents is a use case filter, not a category ([d8275f4](https://github.com/camunda/skills/commit/d8275f4db9550c9927f654d31e07e0e6f672d7aa))
* **camunda-marketplace:** align with accelerator typing, form rules, and previews ([2f49f7b](https://github.com/camunda/skills/commit/2f49f7bebaefa4b7fdbb9a0c50c31e10881fa1a9))
* **camunda-marketplace:** correct creatorType and seoDescription guidance ([27eb036](https://github.com/camunda/skills/commit/27eb036142eab8449bb5513430a491651ac7e23c))
* **camunda-marketplace:** declare requires in portability.json ([#157](https://github.com/camunda/skills/issues/157)) ([ac86cb9](https://github.com/camunda/skills/commit/ac86cb9aedebf8c38207d215bbc70e31b5a50779))
* **camunda-marketplace:** describe only what the issue form removes ([a3a98ef](https://github.com/camunda/skills/commit/a3a98ef37a6fa10b24a522e333a433d21fc0fdbb))
* **camunda-marketplace:** missing downloads alone do not make a listing a solution accelerator ([e842128](https://github.com/camunda/skills/commit/e842128b928f60eac46600eb285d74d90cc497a2))
* **camunda-marketplace:** resolve creator type rule and review feedback ([c952f7b](https://github.com/camunda/skills/commit/c952f7b8e1e98848fc5750d80b96f714532e016e))
* **camunda-marketplace:** solution accelerator is a listing type ([4bd42fd](https://github.com/camunda/skills/commit/4bd42fd54ee93a139635430f95c6830e49f82f3b))
* **camunda-marketplace:** solution accelerator is a listing type ([#147](https://github.com/camunda/skills/issues/147)) ([4bd42fd](https://github.com/camunda/skills/commit/4bd42fd54ee93a139635430f95c6830e49f82f3b))
* **camunda-marketplace:** solution accelerator is a type, solution is removed ([7cde367](https://github.com/camunda/skills/commit/7cde367613b5e32a5c76946418770c5192c90dba))
* **camunda-marketplace:** the issue form keeps headings ([33228ad](https://github.com/camunda/skills/commit/33228adca77360276bf8b4e586929c6e36ac2676))
* **camunda-process-mgmt,camunda-c8ctl:** correct list/search examples and tag c8ctl 5.0 list defaults ([#155](https://github.com/camunda/skills/issues/155)) ([c44623a](https://github.com/camunda/skills/commit/c44623a65774bddcf003da3d8af79c70c5491430))
* **camunda-process-test:** name end-to-end and Tasklist tests in the exclusion ([d6ecba9](https://github.com/camunda/skills/commit/d6ecba9d3b9252426a0a70652027bb30d07e1a4c))
* **compatibility:** address PR review findings ([7a9879a](https://github.com/camunda/skills/commit/7a9879abaa51e5872adc8e9dce07f4cc7be75ce7))
* **compatibility:** reject strict lower bounds and guard version.txt drift ([4713961](https://github.com/camunda/skills/commit/47139611412234386fbdc820875e2aeb96a39785))
* **evals:** don't let model-preflight crashes read as unavailable models ([fbf829c](https://github.com/camunda/skills/commit/fbf829c1bd91b6eac8ddfb95c02e56aec40c7418))
* **evals:** fail the image build when the Copilot CLI version lookup fails ([8ca7631](https://github.com/camunda/skills/commit/8ca763146cc3e57f6e612f20d706fed2d1c7c731))
* **evals:** follow xargs/find wrappers and read_bash output in lint attempts ([f47651a](https://github.com/camunda/skills/commit/f47651a9f32331409372ef27a9c8b6da40aeea71))
* **evals:** harden model-matrix metrics per review ([c492095](https://github.com/camunda/skills/commit/c4920956e1126806537adb48eaafb7285a90501d))
* **evals:** harness-independent c8ctl/DMN scorers; bridge eval tools to Copilot ([1d1b3ee](https://github.com/camunda/skills/commit/1d1b3eed6fa0216c121db6f2c78139ec89601348))
* **evals:** keep Copilot usage when the transcript replay hits a limit ([6be3341](https://github.com/camunda/skills/commit/6be3341e0d9c3a9cb884c3a4ebe778b586289056))
* **evals:** keep Copilot usage when the transcript replay hits a limit ([a377562](https://github.com/camunda/skills/commit/a377562ea3595f0056f6bc55749d9f2d945415b6))
* **evals:** let the trigger router reason before naming skills ([17fcdea](https://github.com/camunda/skills/commit/17fcdea15e69cf68242a289032aacc11773de3c0))
* **evals:** let the trigger router reason before naming skills ([85389f9](https://github.com/camunda/skills/commit/85389f9b342ce4667adc3fd05c064fb316499fd1))
* **evals:** make c8ctl/DMN scorers harness-independent; opt ai-agents out of the model matrix ([79508a0](https://github.com/camunda/skills/commit/79508a01a76da881c98f7aa491f65beeb63fe102))
* **evals:** preflight Copilot models and surface errored runs in the matrix ([f94bbc6](https://github.com/camunda/skills/commit/f94bbc6ee738845a063f428615126f38fb5e2602))
* **evals:** preflight Copilot models and surface errored runs in the matrix ([036167c](https://github.com/camunda/skills/commit/036167c3afd5bb71397d7a757a474a52af2228c8))
* **evals:** rank model errors from full counts; test the CLI exit path ([92728e3](https://github.com/camunda/skills/commit/92728e374b2fc23e829cc3031218eee0e219da42))
* **evals:** robust error text and catalogue reads in model preflight ([57d8994](https://github.com/camunda/skills/commit/57d8994da72c66c05947dfe97eb1b93c5d668bdc))
* **evals:** stabilise camunda-docs and rocket-launch eval runs ([7d6acc5](https://github.com/camunda/skills/commit/7d6acc5115d56870bbc07f733b3ea98107263622))
* **evals:** tighten lint matching and matrix aggregation per review ([914a5fd](https://github.com/camunda/skills/commit/914a5fd7b2e5351bd161fccbd755f58d967ff137))
* **release:** add version.txt and correct floor rendering for upper-only ranges ([12a3e4b](https://github.com/camunda/skills/commit/12a3e4b6fd6d6a782280e13c7125f42fa7c7039f))
* **release:** guard release-please manifest drift and trigger version-check on version files ([5d2359e](https://github.com/camunda/skills/commit/5d2359ef5ce2cc342c28ad1b16fc947874dbd49e))
* **skills:** fold the ruleset check and lint into one command ([4714e61](https://github.com/camunda/skills/commit/4714e6126521cd76bd71cd22f0af1981a28761e9))
* **skills:** require the Camunda ruleset before accepting a clean lint ([72bf6ef](https://github.com/camunda/skills/commit/72bf6ef5d94e291613ab86e808639d5f3c4dd7a5))
* **skills:** restore concrete lint commands in BPMN closing steps ([507cb67](https://github.com/camunda/skills/commit/507cb673aa043eed5fbbbeb17b1dec5ec2f3c9a5))
* **skills:** sharpen dmn and process-test near-miss exclusions ([0995d3b](https://github.com/camunda/skills/commit/0995d3be86c6546e16ecc08faf63ac2ecd0ba22c))


### Documentation

* **contributing:** document hybrid SemVer versioning and releases ([7a11aad](https://github.com/camunda/skills/commit/7a11aade45cb5db6fa9cb1e4659341a60e0e8df5))
* **evals:** align model_matrix docstring with bridged-tool guidance ([280e497](https://github.com/camunda/skills/commit/280e497290176462fdd46d442323622b70a561a6))
* **repo:** align Copilot marketplace name with Claude Code ([#123](https://github.com/camunda/skills/issues/123)) ([0949856](https://github.com/camunda/skills/commit/0949856f69bd4532c08f32fd55f52d14704f6524))
* **repo:** fix Copilot CLI plugin installation ([#122](https://github.com/camunda/skills/issues/122)) ([7c222cb](https://github.com/camunda/skills/commit/7c222cbf41d7aaa43603544a9742e7793b995f6d))
