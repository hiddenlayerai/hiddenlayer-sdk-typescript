# Changelog


## 6.0.0

### Major Changes

- [#406](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/406) [`3c7b93e`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/3c7b93e1415ac5bc5bc7941a91b3851dc0111f2f) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification
  
  - added: client.compliance.projects.list query parameter alias
  - added: client.compliance.projects.list query parameter risk_level
  - added: client.compliance.projects.create body field is_default
  - added: client.compliance.projects.update body field is_default
  - added: client.compliance.rule_sets.create body field establish_as_baseline
  - added: client.compliance.rule_sets.update body field establish_as_baseline
  - added: client.compliance.rule_sets.settings.get header parameter If-None-Match
  - added: client.compliance.rule_sets.settings.update header parameter If-Unmodified-Since
  - added: response type GetProjectItem field is_default (`boolean`), returned by client.compliance.projects.get and 1 more
  - removed: client.compliance.projects.list query parameter q
  - removed: client.compliance.projects.create body field assets
  - removed: client.compliance.projects.create body field tags
  - removed: client.compliance.projects.update body field assets
  - removed: client.compliance.projects.update body field tags
  - removed: client.compliance.rule_sets.list query parameter q
  - removed: client.compliance.rule_sets.create body field created_at
  - removed: client.compliance.rule_sets.create body field created_by
  - removed: client.compliance.rule_sets.create body field is_editable
  - removed: client.compliance.rule_sets.create body field is_established
  - removed: client.compliance.rule_sets.create body field modified_at
  - removed: client.compliance.rule_sets.create body field modified_by
  - removed: client.compliance.rule_sets.update body field created_at
  - removed: client.compliance.rule_sets.update body field created_by
  - removed: client.compliance.rule_sets.update body field is_editable
  - removed: client.compliance.rule_sets.update body field is_established
  - removed: client.compliance.rule_sets.update body field modified_at
  - removed: client.compliance.rule_sets.update body field modified_by
  - removed: client.compliance.rule_sets.settings.update header parameter If-Match
  - removed: enum type TriageSeverity
  - removed: response type GetProjectItem field assets, returned by client.compliance.projects.get and 1 more
  - removed: response type GetProjectItem field tags, returned by client.compliance.projects.get and 1 more
  - changed: client.compliance.projects.list query parameter limit type `Limit` → `integer`
  - changed: client.compliance.projects.create body field risk_level type `union` → `ProjectRiskLevel`
  - changed: client.compliance.projects.update body field risk_level type `union` → `ProjectRiskLevel`
  - changed: client.compliance.projects.delete path parameter id type `string(uuid)` → `union`
  - changed: client.compliance.rule_sets.create body field description no longer required
  - changed: client.compliance.rule_sets.create request body type `RuleSetDetails` → `RuleSetRequest`
  - changed: client.compliance.rule_sets.update body field description no longer required
  - changed: client.compliance.rule_sets.update request body type `RuleSetDetails` → `RuleSetRequest`
  - changed: client.compliance.rule_sets.settings.list query parameter overlay type `string` → `SettingsOverlay`
  - changed: client.compliance.rule_sets.settings.get query parameter overlay type `string` → `SettingsOverlay`
  - changed: client.triage.issues.list query parameter severity type `array<TriageSeverity>` → `array<ThreatLevel>` (beta)
  - changed: client.triage.issues.update body field severity type `TriageSeverity` → `ThreatLevel` (beta)
  - changed: client.compliance.projects.get returns `compliance/projects:GetProjectsResponse` → `GetProjectItem`
  - changed: client.compliance.projects.delete returns `none` → `map<string, any>`
  - changed: client.compliance.rule_sets.create returns `GetRuleSetItem` → `RuleSetId`
  - changed: client.compliance.rule_sets.update returns `none` → `RuleSetId`
  - changed: client.compliance.rule_sets.delete returns `none` → `map<string, any>`
  - changed: client.compliance.rule_sets.settings.create returns `SettingsId` → `UpsertRuleSetSettingsResult`
  - changed: client.compliance.rule_sets.settings.update returns `none` → `UpsertRuleSetSettingsResult`
  - changed: client.compliance.rule_sets.settings.delete returns `none` → `map<string, any>`
  - changed: response type GetProjectItem extended types ProjectAlias, ProjectId → ProjectId, returned by client.compliance.projects.get and 1 more
  - changed: response type GetProjectItem field created_by type `optional<nullable<string>>` → `optional<string>`, returned by client.compliance.projects.get and 1 more
  - changed: response type GetProjectItem field escalation_details type `optional<ProjectDetailsEscalationDetails>` → `ProjectDetailsEscalationDetails`, returned by client.compliance.projects.get and 1 more
  - changed: response type GetProjectItem field modified_by type `optional<nullable<string>>` → `optional<string>`, returned by client.compliance.projects.get and 1 more
  - changed: response type GetProjectItem field risk_level type `optional<ProjectDetailsRiskLevel>` → `optional<ProjectRiskLevel>`, returned by client.compliance.projects.get and 1 more
  - changed: response type GetProjectItem field project_alias type `optional<string>` → `string`, returned by client.compliance.projects.get and 1 more
  - changed: response type InteractionEvaluationDetection field risk_level type `TriageSeverity` → `ThreatLevel`, returned by client.runtime.evaluate_interaction
  - changed: response type InteractionEvaluationOutcome field action type `InteractionEvaluationOutcomeAction` → `RuntimeAction`, returned by client.runtime.evaluate_interaction
  - changed: response type PolicyPack field settings type `list<SettingsDetailsWithSchema>` → `list<SettingsDetails>`, returned by client.governance.policy_packs.create and 2 more (beta)
  - changed: response type RuleSetDetails extended types Tags → none, returned by client.compliance.rule_sets.create and 2 more
  - changed: response type RuleSetDetails field created_by type `optional<nullable<string>>` → `optional<string>`, returned by client.compliance.rule_sets.create and 2 more
  - changed: response type RuleSetDetails field modified_by type `optional<nullable<string>>` → `optional<string>`, returned by client.compliance.rule_sets.create and 2 more
  - changed: response type RuleSetDetails field tags type `optional<map<string, string>>` → `map<string, string>`, returned by client.compliance.rule_sets.create and 2 more
  - changed: response type RuleSetSettingsIdCollection field settings type `optional<list<RuleSetSettingsIdCollectionSettingsItem>>` → `list<RuleSetSettingsIdCollectionSettingsItem>`, returned by client.compliance.rule_sets.create and 2 more
  - changed: response type TriageIssue field severity type `TriageSeverity` → `ThreatLevel`, returned by client.triage.issues.get and 3 more (beta)
  - changed: response type TriageSeverityCount field severity type `TriageSeverity` → `ThreatLevel`, returned by client.triage.reports.list (beta)

### Minor Changes

- [#405](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/405) [`39e8bb7`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/39e8bb73674219d4a4968a3c016351252e4e7dcb) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification
  
  - changed: client.scans.upload.start body field model_name no longer required
  - changed: client.scans.upload.start body field model_version no longer required

- [#407](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/407) [`e34d49f`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/e34d49fb4140259cf75bcfbf6fd1e482f6c3f0fd) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification
  
  - added: response type SsoIntegrationSamlV2 field request_signing (`SsoIntegrationRequestSigning`), returned by client.sso_integrations.create and 3 more

- [#408](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/408) [`c303ccb`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/c303ccbc50d589cde8acb5a5f6b01a5a0488f7a7) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification
  
  - added: GET /supply-chain/v3/scans/{scan_id} parameter Accept member APPLICATION_JSON

- [#410](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/410) [`09f026d`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/09f026deafdb2d6201c45422eeaf5c383e2eb1fd) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification
  
  - added: client.reporting.runtime_security.interactions.traffic.timeseries
  - added: client.reporting.runtime_security.detections.by_rule
  - added: client.reporting.runtime_security.detections.threat_levels.timeseries
  - added: client.reporting.runtime_security.interactions.top_tools
  - added: client.reporting.runtime_security.interactions.traffic.control_actions.timeseries
  - added: client.reporting.runtime_security.interactions.top_requesters_by_detection
  - added: client.reporting.runtime_security.interactions.top_models
  - added: client.reporting.runtime_security.projects
  - added: client.compliance.project_searches.create
  - added: client.governance.detection_rules.list
  - added: client.governance.detection_rules.create
  - added: client.governance.detection_rules.get
  - added: client.governance.detection_rules.update
  - added: client.governance.detection_rules.delete
  - added: client.detection.interactions.create
  - added: client.detection.saved_queries.list
  - added: client.detection.saved_queries.create
  - added: client.detection.saved_queries.get
  - added: client.detection.saved_queries.update
  - added: client.detection.saved_queries.delete
  - added: client.detection.interaction_searches.create
  - added: client.detection.session_searches.create
  - added: client.detection.sessions.get
  - changed: client.compliance.rule_sets.settings.list no longer deprecated
  - changed: client.governance.policy_packs.list no longer beta
  - changed: client.governance.policy_packs.create no longer beta
  - changed: client.governance.policy_packs.recommendations no longer beta
  - changed: client.governance.policy_packs.get no longer beta
  - changed: client.governance.policy_packs.update no longer beta
  - changed: client.governance.policy_packs.delete no longer beta
  - changed: client.governance.rule_packs.list no longer beta
  - changed: client.interactions.analyze now deprecated
  - changed: client.prompt_analyzer.create now deprecated

- [#412](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/412) [`9c41cf4`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/9c41cf48f9ee080681325870c33a37468fe86d2d) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification

- [#414](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/414) [`908c42e`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/908c42ec57ed537f86c8f059c7ea59df07306da6) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification
  
  - added: response type InteractionEvaluationProjectContext field policy_pack_id (`string`), returned by client.runtime.evaluate_interaction

### Patch Changes

- [#403](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/403) [`6b92a25`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/6b92a2526e876a01bffb45a7103441df05df79b3) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification

- [#404](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/404) [`9e7d33b`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/9e7d33b955e8854bece62e2cd8a5f4122c05ec02) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification

- [#409](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/409) [`cc6413e`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/cc6413ec2ed28aeba370b5426438f1fc3e23a8b5) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification

- [#411](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/411) [`45697f7`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/45697f7baf261ada982165726a58dffb5eb3ce9d) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification

- [#413](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/413) [`507b8e3`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/507b8e33215d9c84a9f3cf208ad93839ec561ca3) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification

## 5.0.0

### Major Changes

- [#402](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/402) [`e1d0e06`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/e1d0e06f921f207e856f5c3c4b0e0f92ba7451de) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification
  
  - changed: response type ScanModelInventoryDetailsV3 field requested_scan_location type `string` → `optional<string>`, returned by client.scans.jobs.list and 2 more

## 4.3.1

### Patch Changes

- [#398](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/398) [`ccec4cb`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/ccec4cb2c9db9d8f92e2be4d39ad40c041bffa4e) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification

- [#399](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/399) [`7e026a5`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/7e026a59aa14f679b3144f0008fb67b1a1bf21ec) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification

## 4.3.0

### Minor Changes

- [#389](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/389) [`30226eb`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/30226eb2db52449ef02d019c9bcca35bfd9a4256) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification
  
  - added: client.compliance.projects.list query parameter detection_count_start_at

- [#393](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/393) [`a8abe26`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/a8abe264a15b9ca3652bbbc01a2c881c42ded578) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification
  
  - added: enum type RedTeamSessionNotMeasuredReason member CLIENT_TIMEOUT (beta)

### Patch Changes

- [#386](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/386) [`7801707`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/7801707eb3f91149e94d8858a429aa04c50c4f23) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification

- [#387](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/387) [`66f5371`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/66f5371dbf1a0b1db977cf3932dfc0a3137580d5) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification

- [#388](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/388) [`a13a450`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/a13a4504e37e3ba18216184dce53c9764a7a40cb) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification

- [#390](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/390) [`b8b6b1f`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/b8b6b1f4963b8590079a99ddf283c4768c4e0f95) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generator updates
  
  - generator: fernapi/fern-typescript-sdk 3.109.1 → 3.109.3

- [#392](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/392) [`d6b345c`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/d6b345c5e4fbfa6bd1b9667e64760a1d82946642) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification

- [#395](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/395) [`531b1a5`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/531b1a541bbe7fe669d16dd81a65f4ae6768446b) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification

- [#394](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/394) [`1dbe1a3`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/1dbe1a36c916775b00f82bea292e75a249c25f3f) Thanks [@hl-dbohling](https://github.com/hl-dbohling)! - `scanHuggingFaceModel` sends the Hugging Face token configured on the machine when `hfToken` is `true`
  
  - fixed: `hfToken: true` now sends the token configured on the machine: `HF_TOKEN`, then `HUGGING_FACE_HUB_TOKEN`, then the file `hf auth login` saves (`HF_TOKEN_PATH`, else `$HF_HOME/token`), as `hf_token=True` does in the Python SDK. It used to send no token, so a private or gated repository failed as an anonymous request. A string token, `false` and no value behave as before.
  - fixed: with `hfToken: true` and no token configured, the scan now rejects before downloading anything, with an error naming where it looked, instead of scanning anonymously. Leave `hfToken` out to scan a public repository without a token.

## 4.2.0

### Minor Changes

- [#384](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/384) [`a551458`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/a5514587d12f5394b7f1935447d75b5313d541da) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification
  
  - added: client.evaluations.red_team_v2.list (beta)
  - added: client.evaluations.red_team_v2.create (beta)
  - added: client.evaluations.red_team_v2.simulated (beta)
  - added: client.evaluations.red_team_v2.settings (beta)
  - added: client.evaluations.red_team_v2.get (beta)
  - added: client.evaluations.red_team_v2.delete (beta)
  - added: client.evaluations.red_team_v2.status (beta)
  - added: client.evaluations.red_team_v2.next_action (beta)
  - added: client.evaluations.red_team_v2.target_response (beta)
  - added: client.evaluations.red_team_v2.csv (beta)
  - added: client.evaluations.red_team_v2.sessions.list (beta)
  - added: client.evaluations.red_team_v2.sessions.get (beta)
  - added: client.evaluations.red_team_v2.sessions.runtime_session (beta)
  - changed: RedTeamRunOutcome.run_status enum type unnamed → RedTeamRunStatus (beta)
  - generator: fernapi/fern-typescript-sdk 3.108.15 → 3.109.1

### Patch Changes

- [#382](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/382) [`16e4d6c`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/16e4d6cac06d1fdcf8dd4886c4be7d989a68cd7c) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification

## 4.1.0

### Minor Changes

- [#380](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/380) [`e25ce56`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/e25ce5617878b3cb0ed9d0f122882ca858f19481) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification
  
  - added: enum type ActorType member THIRD_PARTY_TOKEN

- [#381](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/381) [`5ca7327`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/5ca73271881a8d18b52cb4c70360f846e56589df) Thanks [@hl-dbohling](https://github.com/hl-dbohling)! - `HiddenLayerClient` fetches and refreshes its own access token from a client ID and secret, and `HiddenLayer` now uses it
  
  - added: `HiddenLayerClient` takes `clientId` and `clientSecret`, or reads `HIDDENLAYER_CLIENT_ID` and `HIDDENLAYER_CLIENT_SECRET`, and fetches and refreshes its own access token. A `HiddenLayerClient` with neither credentials nor a token now throws when it's constructed; pass `auth: false` for one that sends no `Authorization` header.
  - added: client.oauth2.token body field client_id
  - added: client.oauth2.token body field client_secret
  - changed: `HiddenLayer` now sends the client ID and secret to `/oauth2/token` as form fields rather than Basic auth, and fetches a new access token two minutes before the current one expires rather than 30 seconds. A token that lives two minutes or less is fetched again for every request.
  - changed: `HiddenLayer` reads credentials passed in an `auth` object too, after the top-level options. It trims the credentials it's given, and a blank token, client ID or secret counts as not passed, so the next source applies instead of a request that fails.
  - removed: the `OauthScope` type, an enum of permission names that no method took or returned

## 4.0.0

### Major Changes

- [#364](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/364) [`bcd5115`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/bcd5115c2f5bb5802ba307b03f7e58db8c0b45d3) Thanks [@hl-dbohling](https://github.com/hl-dbohling)! - Generate the SDK with Fern. The package name, the `HiddenLayer` client, its environment variables and the model and community scanners stay; Node.js 22 is now the minimum, the scanners' storage SDKs become optional peer dependencies, path parameters move into each method's request object, request and response types move to the `HiddenLayerApi` namespace, client options and errors are renamed, `scans.jobs.list` and `sensors.query` return pages, and every public API in the specification is now covered. [docs/BREAKING_CHANGES_v4.0.0.md](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/blob/main/docs/BREAKING_CHANGES_v4.0.0.md) lists every change.

- [#365](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/pull/365) [`64997ac`](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/64997ac167599f09dad9ecdcc6bc6b549cafe78a) Thanks [@hiddenlayer-opensource-exporter](https://github.com/apps/hiddenlayer-opensource-exporter)! - Generated from the API specification
  
  - added: client.evaluations.system_prompt_analysis.list (beta)
  - added: client.evaluations.system_prompt_analysis.create (beta)
  - added: client.evaluations.system_prompt_analysis.status (beta)
  - added: client.evaluations.system_prompt_analysis.get (beta)
  - added: client.evaluations.system_prompt_analysis.delete (beta)
  - added: client.evaluations.system_prompt_analysis.answers (beta)
  - added: client.evaluations.threat_modeling.list (beta)
  - added: client.evaluations.threat_modeling.create (beta)
  - added: client.evaluations.threat_modeling.status (beta)
  - added: client.evaluations.threat_modeling.get (beta)
  - added: client.evaluations.threat_modeling.delete (beta)
  - added: client.scans.results.list_files query parameter sort
  - added: enum type ActorType member CLIENT_CREDENTIAL
  - added: enum type ActorType member STATIC_API_KEY
  - added: enum type ActorType member SYSTEM
  - changed: SearchResult.match_confidence enum type unnamed → ImpactLevel
  - Fern CLI: 5.131.1 → 5.170.3

## 3.6.0 (2026-09-08)

[Full diff](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/compare/v3.5.0...v3.6.0)


### Features

* **scans:** add scan summary and paginated file results endpoints ([#351](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/issues/351)) ([5e5db0b](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/5e5db0bb20897ab4c12e1421a65dcc41747be99c))


### Bug Fixes

* **ci:** skip codegen PRs when no files actually changed ([#349](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/issues/349)) ([44f6e2c](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/44f6e2cb42c1b942adcd879035ba87895392d358))
* **ci:** use RELEASE_PLEASE_TOKEN for auto-approve ([#347](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/issues/347)) ([d336064](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/d33606452b27e668385d6003a7626f9bfd8ce20a))
* **scans:** fetch scan results via summary polling and paginated file reads ([#352](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/issues/352)) ([accaf5d](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/accaf5d0364d35e0d6d0e5ce62cf6ceeec3a3c84))
* update US region API base URL to https://api.us.hiddenlayer.ai ([#350](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/issues/350)) ([ed9baeb](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/ed9baeb173b2959d2c02402d6e3dcfd620d8cc6f))

## 3.5.0 (2026-08-10)

[Full diff](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/compare/v3.4.0...v3.5.0)


### Features

* **scans:** add MITRE Atlas tactic/technique pairs to scan summaries ([c9641d9](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/c9641d9127eb401b2fbea251bf7e0c70631f1c5d))
* **runtime:** qualify action concepts, deprecate unqualified names ([990c65a](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/990c65a3cc117c262fc87ea467bd8b5e55e0cd59))
* **runtime:** remove beta label from v2 endpoints ([9b01439](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/9b014391859bbd48c0bd4cfa1cee3280b2149584))
* **scans:** add file upload endpoints ([b50a155](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/b50a155633e6492d720614f08a644d651b6abd3b))


### Bug Fixes

* warn on beta endpoints with path parameters ([#312](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/issues/312)) ([6b5ff72](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/6b5ff727ea481b9a8455731ca79e6e2f2e31eb9f))


### Documentation

* define scope and length boundaries for endpoint descriptions ([15e876e](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/15e876e153267a5155dff34a5693f6d1409cca02))

## 3.4.0 (2026-06-24)

Full Changelog: [v3.3.0...v3.4.0](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/compare/v3.3.0...v3.4.0)

### Features

* **api:** api update ([d0832a3](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/d0832a39a64fcf9c483516b7fab7f032567bc22c))
* **api:** api update ([e6caf08](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/e6caf0845352500e8e1b25c610c7d54e6e3c2d02))
* **api:** api update ([140fbbc](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/140fbbc729cd9d391c90dfba678f59b2bcba3c62))
* **api:** api update ([d911325](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/d911325536526c2472994b441de0e9e90862c2dc))
* **api:** api update ([21bb3c1](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/21bb3c132b04c6727065dbd3c510f4886952aa5c))
* **api:** api update ([4f7b0ef](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/4f7b0efcd238ccdeb7bd854e298dd92b84ad65d4))


### Bug Fixes

* **client:** send content-type header for requests with an omitted optional body ([b7834a2](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/b7834a280b93e74170779f86fc67dd058ed4df12))
* **typescript:** upgrade tsc-multi so that it works with Node 26 ([6c4773e](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/6c4773e1c9acab17fbedd71be88b1e591217bc4f))


### Chores

* **internal:** codegen related update ([1d47ca4](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/1d47ca463335409158f8ffc352ee4418f0bc10e0))
* regenerate beta endpoint registry [skip ci] ([c7dd8e3](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/c7dd8e3348e468ff4f3b7a15edeab0b2ff8c8b4e))
* **tests:** remove redundant File import ([bb1e45c](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/bb1e45c52f5d9aaaf06c3e6ea50cedf419548453))

## 3.3.0 (2026-05-07)

Full Changelog: [v3.2.0...v3.3.0](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/compare/v3.2.0...v3.3.0)

### Features

* **api:** Add Runtime Security evaluation endpoints for real-time request and response analysis ([cd81405](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/cd8140592c50498d5016bc79333111e40fde25ec))
* **client:** Support setting custom request headers via environment variables ([571e3b3](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/571e3b33c513c879177c81b39a90e200b1f3598c))


### Security

* **client:** Redact API key headers in debug logs ([a9b6abb](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/a9b6abb3b0d528041edab30a982f226ed555ca38))

## 3.2.0 (2026-04-14)

Full Changelog: [v3.1.6...v3.2.0](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/compare/v3.1.6...v3.2.0)

### Features

* add runtime beta warnings for unstable SDK methods ([0bf9a15](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/0bf9a152e7038d72f45418a2175d9ff752bf1a60))
* **api:** add runtime security evaluations endpoints ([f91ea85](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/f91ea85a4132279d6e9e71d436f09497d8bf40b8))
* **api:** api update ([b629b2f](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/b629b2ffc8a6c1ab8c9c3909d7904f3625c49291))
* **api:** api update ([3cdc00b](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/3cdc00b8aeec2ba142bbcbb507492bb3a6ff53c8))
* **api:** api update ([790e8b9](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/790e8b92bff74ca75121a114a0dfec5e6107c6d3))
* **api:** api update ([9502be9](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/9502be9e395c8708c1366bd75fbca4223ff869e8))
* **api:** api update ([4df5af2](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/4df5af235eedc56254a59cf40457407d1f44ef22))
* **api:** api update ([78b0f23](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/78b0f232f0c2b8bd631d7c2e285bb549780d28e8))
* **api:** api update ([1e44f6b](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/1e44f6bb305dfa2f766e7e8e5941b2e8853eef5c))
* **api:** api update ([252d3a4](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/252d3a47521587185aa0ea17e7f43cea5ce6a548))
* **api:** api update ([2fab4a9](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/2fab4a9f39c6c9c1d03f79a6cf41a6a2971c5ebf))
* **api:** api update ([d96201e](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/d96201e927a5300889261a82b314bb841fc1ef60))
* **api:** api update ([6dd09b3](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/6dd09b3a4f4ec85182f4a2b38cc87c0a79a93528))
* **api:** api update ([48d340d](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/48d340de237172e1db984d85749e1e5ee65365a1))
* **api:** api update ([5ceaa97](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/5ceaa97b43b3f71657bcb8a025160d0ef2e1bb0b))
* **api:** api update ([1542b36](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/1542b364768e393e7aa4f20f43c5b02e50dc3369))
* **api:** api update ([5cb822d](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/5cb822db102ad8920f84b13c81bc386a303e56f1))
* **api:** api update ([bd9470e](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/bd9470e4164442a0cf23c67bd97ed69765e6f056))
* **api:** api update ([da0255d](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/da0255d5c73a81adf5aca6d021ab4bc2c88f43e8))
* **api:** api update ([dd75aff](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/dd75aff2b55b9d7a497a7f8df62def1abca80821))
* **api:** finalize runtime security endpoints ([50cb0bc](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/50cb0bcb9f34d0082af575d364addb96b44834e9))


### Bug Fixes

* **beta:** sync endpoint registry and harden CI tests against codegen churn ([#308](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/issues/308)) ([7c73c40](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/7c73c40a66155ba8e0ba43f2e55cdbf6e2e389f6))
* **client/oauth:** send grant_type in the right location ([0975034](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/09750343902154639901c242ae99979980ea700a))
* **client:** avoid memory leak with abort signals ([e23fc35](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/e23fc35d047035369bde9b6bc58eaee6a03b5597))
* **client:** avoid removing abort listener too early ([6c4dee4](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/6c4dee425a87fcf1b99ea0249117cf3f732b05f8))
* **client:** preserve URL params already embedded in path ([e0a8ea8](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/e0a8ea888875be1363f8c52bcfe87c550f38386a))
* **docs/contributing:** correct pnpm link command ([d08ed0d](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/d08ed0d3debd9362131830491095cb2b1693711d))
* fix request delays for retrying to be more respectful of high requested delays ([b671711](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/b671711365b94cd06904b075ce5ee1acedd1258e))
* prettier formatting in beta patcher script ([#306](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/issues/306)) ([94ef8c0](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/94ef8c0e548765e8e245840223686def5f28a073))
* **tests:** correct setup of OAuth 2 Client Credentials tests ([0823ddd](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/0823dddf45804cc36426c9d3e58eaebd722d098f))


### Chores

* break long lines in snippets into multiline ([49d55b5](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/49d55b521c7a7871d326ee2c33438388a019bfbf))
* **ci:** skip lint on metadata-only changes ([d3bd99e](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/d3bd99efeed15d86656eec9f0f580ab6c2d4f3a8))
* **ci:** skip uploading artifacts on stainless-internal branches ([d966275](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/d9662755a6d191f7f73406987533b652dd24a05d))
* **ci:** upgrade `actions/github-script` ([0d7002c](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/0d7002cb150b4125c92f73f5d9197ec0fd068bce))
* **client:** do not parse responses with empty content-length ([e184116](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/e1841169bb03c5e21cdd2b1061b36577d90049b2))
* **client:** restructure abort controller binding ([bd745d3](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/bd745d34977149065c21725a7e3ae12e6f02e6ff))
* fix typo in descriptions ([ce23387](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/ce23387f3a8f56f7a0ae43e55f9a0f9688e89e12))
* **internal/client:** fix form-urlencoded requests ([efc829c](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/efc829cb05755fec92a3aec9298eafd44e91c0e1))
* **internal:** avoid type checking errors with ts-reset ([185685e](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/185685e75e9a5e456dd0682da29b2a0e2c1f33b4))
* **internal:** codegen related update ([0d3f6b2](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/0d3f6b2b1d679c0070d6725033e073db2a39f3e6))
* **internal:** codegen related update ([a84518b](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/a84518be87b56c1585097be10e9d6faaf1765729))
* **internal:** codegen related update ([69f8672](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/69f86726d941a666da48a08d8220dfc4a135e133))
* **internal:** codegen related update ([9d4c10b](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/9d4c10b9402258057b6c600279a3df8509d5ff35))
* **internal:** codegen related update ([c594f90](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/c594f9032a4b1c4afd73c11f525b56ec1eff79d9))
* **internal:** fix pagination internals not accepting option promises ([aa435c6](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/aa435c66bd85a81d03605c261c9aeb95885636ce))
* **internal:** move stringifyQuery implementation to internal function ([ec25b3c](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/ec25b3cdb2dcf637d5b0f31718a3fa3d2cadf418))
* **internal:** remove mock server code ([13c9b69](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/13c9b697c69baa71ff0aca10ab21f8c7ddeb1712))
* **internal:** tweak CI branches ([ab32f16](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/ab32f168e1c7d1bef4565e3a2c13ec6e59672260))
* **internal:** update `actions/checkout` version ([3d0feda](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/3d0feda9227a33bfef9b78ff89db44e289781a88))
* **internal:** update dependencies to address dependabot vulnerabilities ([4197a3d](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/4197a3ddb580b8d1733d52c1a99d743901038407))
* **internal:** update gitignore ([8f0a7ba](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/8f0a7ba730fb53cf1ffe2fd3630029ff434c2a2c))
* **internal:** upgrade babel, qs, js-yaml ([b62dbb2](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/b62dbb215b7a33def35173c8c12797f748790252))
* patch beta warnings [skip ci] ([e142d12](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/e142d121dcaa0687a2233b999421e2cda5e9641f))
* regenerate beta endpoint registry [skip ci] ([e8dda88](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/e8dda88cb22de1db8bb9aeb179245a27aec0f3db))
* regenerate beta endpoint registry [skip ci] ([4f8b4de](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/4f8b4de157a84e439832e684f7e7005cce3f0c10))
* regenerate beta endpoint registry [skip ci] ([d0713d9](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/d0713d940e5d08372373e38084e42b1cf6529780))
* run formatter after beta warning patching ([7edd5c6](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/7edd5c62762e6bc400858008360670e8956f8d3b))
* update mock server docs ([ebcb1b9](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/ebcb1b9fac2030ae7b965fccb49b0623b9b85244))


### Documentation

* **readme:** add Beta APIs section ([0f4da4a](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/0f4da4a59d07f45f1c977b7b7729f085a8bcfe74))


### Refactors

* **client:** move beta warnings to prepareOptions interceptor ([#307](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/issues/307)) ([ee53c5f](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/ee53c5f58e5ca7d8a388560ad6b86e70ca0e88cc))

## 3.1.6 (2025-12-19)

Full Changelog: [v3.1.5...v3.1.6](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/compare/v3.1.5...v3.1.6)

### Bug Fixes

* use npm to publish for time being ([#302](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/issues/302)) ([2428c9a](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/2428c9a58d801cb6d33d47b4deafa9566d61c75b))

## 3.1.5 (2025-12-19)

Full Changelog: [v3.1.4...v3.1.5](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/compare/v3.1.4...v3.1.5)

### Bug Fixes

* fix publish pipeline ([#300](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/issues/300)) ([5e0c89d](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/5e0c89d098b1476eb1ec537c8341a015ebfd2b68))

## 3.1.4 (2025-12-19)

Full Changelog: [v3.1.3...v3.1.4](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/compare/v3.1.3...v3.1.4)

### Bug Fixes

* build pipeline ([#298](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/issues/298))g ([5a6724a](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/5a6724aad3e57cb37f08d459d0f12cb23c9e8725))

## 3.1.3 (2025-12-19)

Full Changelog: [v3.1.2...v3.1.3](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/compare/v3.1.2...v3.1.3)

## 3.1.2 (2025-12-19)

Full Changelog: [v3.1.1...v3.1.2](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/compare/v3.1.1...v3.1.2)

### Bug Fixes

* bump for release pipeline 3.1.2 ([#294](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/issues/294)) ([0651ca4](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/0651ca435177fa2670a0701618ea8a0dc7b464f5))

## 3.1.1 (2025-12-19)

Full Changelog: [v3.1.0...v3.1.1](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/compare/v3.1.0...v3.1.1)

### Bug Fixes

* DIS-556 reintroduce missing publish npm script ([#292](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/issues/292)) ([00383f3](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/00383f3c6f74e88754886596dc277b48f252afa1))

## 3.1.0 (2025-12-19)

Full Changelog: [v3.0.0...v3.1.0](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/compare/v3.0.0...v3.1.0)

### Features

* **api:** api update ([708046b](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/708046b1d00f288dc9c807d07806d15e8d282135))
* **api:** api update ([14a1c01](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/14a1c01d17a7b61c6aa98909b885a4cb10800a0d))
* **api:** api update ([fb4436a](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/fb4436a8e9984a2ee7451e782d67cb337d3b7088))
* fix linter ([e1cb522](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/e1cb522b9624c0d03a8ab00b6bbad109152b7d41))
* fix tests ([df28270](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/df28270711b42ca7b5c177d6a166537b57468c84))


### Documentation

* add more examples ([7e9a328](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/7e9a328573cab4fb44e7263ca3f4d01d36380839))

## 3.0.0 (2025-12-16)

Full Changelog: [v0.1.0-alpha.15...v3.0.0](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.15...v3.0.0)

### Features

* **api:** api update ([6a8e2ad](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/6a8e2ad93515f0ba0fac7e5d1b33ce179f3544f3))
* **api:** api update ([fb1ba37](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/fb1ba37c2e32b08f487e5b667f59d952316d20c4))
* **api:** api update ([263df70](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/263df70ff6a0e6e28f647d3e13afa1ff18cb604d))
* **api:** api update ([9858fc7](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/9858fc7a5f3f04d980ec2ae2c0ff34e7d814de2e))
* **api:** api update ([31929f3](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/31929f31eddd5316991b3a61bac33d61662732a5))
* **api:** api update ([64b2997](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/64b2997692e2b328911077d552a578aa1dd2bece))
* **api:** api update ([d436e80](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/d436e807344029a06174102d81d6014b6a11ee7f))
* **api:** api update ([a959a04](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/a959a042064d40105ae1bb801017ecec3e762f27))
* **api:** api update ([3a55764](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/3a557648323a108fb9d7a0b2ac0aae119e3b038e))
* **api:** api update ([42b8fd8](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/42b8fd82cd0d55b82f7e169691488921e4722310))
* **api:** api update ([6596660](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/6596660e1139aaaabe5ea7c03596469492cf6641))
* **api:** api update ([fa6ab89](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/fa6ab898c2daeafc7d053d41805e043e51fc0d08))
* **api:** api update ([bcb2db0](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/bcb2db067e0f45ff52e6843033cc0a455f5a529b))
* **api:** api update ([a9d8922](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/a9d89224fdfffa2aae7865a826ed439bd9d564b3))
* **api:** api update ([214f5e1](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/214f5e18601f590e82dbc8ce13710196b92a2b55))
* **api:** api update ([fadd9b8](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/fadd9b83d84b2504a4d9baf9ffbd327cb2ee35d3))
* **api:** api update ([48804d7](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/48804d7b5ddbd5c7e4125e635d0210d64b226492))
* **api:** api update ([233af90](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/233af90cf091dfe001c6565aa85e801edaea53d1))
* **api:** api update ([551d191](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/551d191a0263fda6172181f86c718525de4392cf))
* **api:** api update ([d06a107](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/d06a10714ebf79eef83a01f1f38c27a0c6a1c11b))
* **api:** api update ([57c81ac](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/57c81ac6cbd3cdb1bb5140500296d2eb38d11f63))
* **api:** api update ([1acdb4b](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/1acdb4b4369ab10f2fcef2561beebed1a56f54c3))
* **api:** manual updates ([9a312ad](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/9a312ade184121a68a6b0713f8313cf644cd1d32))
* **api:** manual updates ([5bc7510](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/5bc751015332471078df5237fd068564c918c09e))
* **api:** manual updates ([c8a749b](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/c8a749bc549371b34407fdd28bf57a1858d67cad))
* **api:** manual updates ([e30c8bc](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/e30c8bcbd25368aba6221271a575a7b977d351bc))
* **api:** publish npm ([ded5e76](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/ded5e76113e68cd0d07a1f5307e1d2bc86e78730))
* **api:** restore ScanReport ([64d62a4](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/64d62a46dc6825baecdbe5c5f45bfc8fad87bb9e))


### Bug Fixes

* **client:** incorrect offset pagination check ([915d1bf](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/915d1bf078af2e5591c691656c572e8a6c82cecd))
* **mcp:** correct code tool API endpoint ([9342683](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/9342683a7327994a0172bd6f6d5c477b4d5be75a))
* **mcp:** return correct lines on typescript errors ([9c9bebc](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/9c9bebc9a95715200efb5078f0580629b6c38163))


### Performance Improvements

* faster formatting ([1b4c915](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/1b4c9156d9f5a63ec6b2d28213ff6cd09e177543))


### Chores

* **client:** fix logger property type ([6d1658e](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/6d1658e7e03c5d6de16100662f5fc6cf5db6a2ce))
* **internal:** codegen related update ([d536974](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/d536974409f2425eac2f5c21fd7555cb8dfaaa47))
* **internal:** codegen related update ([fd30035](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/fd30035c69076d4c30c18a88f534ea5e03077569))
* **internal:** codegen related update ([64d556b](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/64d556b4b062d060cb54c95e45a16e02cd666cee))
* **internal:** fix incremental formatting in some cases ([6c0c872](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/6c0c8726eee895c1407635b19c30dd6a2d9c95ee))
* **internal:** ignore .eslintcache ([632f8aa](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/632f8aa6814f9af1f8f275d2a7520d6e82701175))
* **internal:** remove deprecated `compilerOptions.baseUrl` from tsconfig.json ([74984f2](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/74984f2bc8afddf723a952f2268da328d0777cf0))
* **internal:** upgrade eslint ([ae6a544](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/ae6a544da1965025dedf85ce2df2f7a545916f7f))
* **internal:** use npm pack for build uploads ([fb71413](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/fb714135b52cb8ab4cd6828ee9eb5517ece1684a))
* **jsdoc:** fix [@link](https://github.com/link) annotations to refer only to parts of the package‘s public interface ([914d276](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/914d276e94cb0c3f5cbbb6214e842eddcac8b5da))
* sync repo ([3c61fc9](https://github.com/hiddenlayerai/hiddenlayer-sdk-typescript/commit/3c61fc926dfc8e47aaaa331265cf7614b9d47e93))

## 0.1.0-alpha.15 (2025-09-17)

Full Changelog: [v0.1.0-alpha.14...v0.1.0-alpha.15](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.14...v0.1.0-alpha.15)

### Features

* **api:** add Interactions endpoint ([873a13d](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/873a13d88c48edafb1199997c2be1a7af3df8221))
* **api:** add models for Interactions ([691ea6a](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/691ea6ab98e40d4bd99d3ddfb56cb357f8056cb2))
* **api:** additional Interactions models ([3e2a67c](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/3e2a67ce581fea91615268c92e946de0d829acfb))
* **api:** api update ([d02b626](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/d02b6264aa33e02792aa6f832753cab23462a59b))


### Bug Fixes

* **api:** drop Interactions Project model ([fec78b6](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/fec78b61c0a867b8e3132d3bd72d08bb0faee9d6))
* **api:** ensure correct HiddenLayer branding ([772dd8f](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/772dd8f4528e20c6be9fe5f52de3d82495f42b4b))
* **api:** properly namespace Interactions models ([80ef55a](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/80ef55a804426cff3e58475287730c438df9fefe))
* **api:** remove all Interactions models ([1737b12](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/1737b1203af179e70b564160d955dd8af8086002))
* **api:** rename Interactions project model ([80d8891](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/80d8891db60ac7551054c62a3c1e5da3afb7007e))
* **api:** set `default_env_prefix` to `HIDDENLAYER` in `client_settings` ([89c8251](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/89c8251e4e41cbe0d25285e7b9ef0a5967f23790))
* **docs:** update docs url ([ff31bde](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/ff31bde5c2fb1ee92d0f93d66c58c439cb48e370))

## 0.1.0-alpha.14 (2025-09-15)

Full Changelog: [v0.1.0-alpha.13...v0.1.0-alpha.14](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.13...v0.1.0-alpha.14)

### Features

* **api:** add sarif route ([f4a259f](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/f4a259fd318864b17093ffb9f7e523cd7215f48c))

## 0.1.0-alpha.13 (2025-09-12)

Full Changelog: [v0.1.0-alpha.12...v0.1.0-alpha.13](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.12...v0.1.0-alpha.13)

### Features

* **api:** update tokenUrl ([62789aa](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/62789aa0cd6f6fdd9ea20b721f626f004dbf18f0))


### Bug Fixes

* coerce nullable values to undefined ([e71456f](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/e71456fc595c22f6feee6aff66f00b76ecfcebcc))


### Chores

* ci build action ([bfe35b4](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/bfe35b450eff5ed10fdc8ce6022e34e1a618ae8a))

## 0.1.0-alpha.12 (2025-09-02)

Full Changelog: [v0.1.0-alpha.11...v0.1.0-alpha.12](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.11...v0.1.0-alpha.12)

### Features

* **api:** api update ([098dda4](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/098dda49a13b4221b36975a350aa274d4e0a1cec))

## 0.1.0-alpha.11 (2025-08-28)

Full Changelog: [v0.1.0-alpha.10...v0.1.0-alpha.11](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.10...v0.1.0-alpha.11)

### Features

* **api:** api update ([6490175](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/649017549720549f70036ec4c412f68469b6e362))


### Chores

* **internal:** update global Error reference ([4a13ab7](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/4a13ab7b4a771d5d65419d7d26ef63037a1599b2))

## 0.1.0-alpha.10 (2025-08-26)

Full Changelog: [v0.1.0-alpha.9...v0.1.0-alpha.10](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.9...v0.1.0-alpha.10)

### Chores

* add package to package.json ([4cb15e9](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/4cb15e9021a28323b00466d1807468cd15dd4dd3))
* **client:** qualify global Blob ([834eb85](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/834eb85bc294aade59c6e47d97495f97ab9a4566))
* **internal:** version bump ([396924a](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/396924ad0b62540cf35b014cf14874035a45a779))
* update CI script ([fcf086a](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/fcf086a56e172124ad2a706b53f3649c4329efe9))

## 0.1.0-alpha.10 (2025-08-26)

Full Changelog: [v0.1.0-alpha.9...v0.1.0-alpha.10](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.9...v0.1.0-alpha.10)

### Chores

* add package to package.json ([4cb15e9](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/4cb15e9021a28323b00466d1807468cd15dd4dd3))
* **client:** qualify global Blob ([834eb85](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/834eb85bc294aade59c6e47d97495f97ab9a4566))
* **internal:** version bump ([396924a](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/396924ad0b62540cf35b014cf14874035a45a779))
* update CI script ([fcf086a](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/fcf086a56e172124ad2a706b53f3649c4329efe9))

## 0.1.0-alpha.9 (2025-08-26)

Full Changelog: [v0.1.0-alpha.8...v0.1.0-alpha.9](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.8...v0.1.0-alpha.9)

### Features

* **api:** remove ts mcp ([b741381](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/b7413813c81d7b57d92f46343f17de7d66d61e22))

## 0.1.0-alpha.8 (2025-08-23)

Full Changelog: [v0.1.0-alpha.7...v0.1.0-alpha.8](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.7...v0.1.0-alpha.8)

## 0.1.0-alpha.7 (2025-08-21)

Full Changelog: [v0.1.0-alpha.6...v0.1.0-alpha.7](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.6...v0.1.0-alpha.7)

## 0.1.0-alpha.6 (2025-08-21)

Full Changelog: [v0.1.0-alpha.5...v0.1.0-alpha.6](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.5...v0.1.0-alpha.6)

## 0.1.0-alpha.5 (2025-08-21)

Full Changelog: [v0.1.0-alpha.4...v0.1.0-alpha.5](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.4...v0.1.0-alpha.5)

## 0.1.0-alpha.4 (2025-08-20)

Full Changelog: [v0.1.0-alpha.3...v0.1.0-alpha.4](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.3...v0.1.0-alpha.4)

### Features

* **mcp:** add code execution tool ([3ca6a43](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/3ca6a43414517eb021ab6eb7b64c4bfbf20fcd2f))


### Chores

* **mcp:** add cors to oauth metadata route ([5a12c99](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/5a12c99c60b2cf4b200df28003eafd7f684f6a6f))

## 0.1.0-alpha.3 (2025-08-19)

Full Changelog: [v0.1.0-alpha.2...v0.1.0-alpha.3](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.2...v0.1.0-alpha.3)

### Features

* **mcp:** parse query string as mcp client options in mcp server ([d5c62dd](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/d5c62dd3eea6d05bd1c5ccff63673d03b1fb5e84))


### Chores

* **internal:** refactor array check ([197067f](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/197067f276e2281798dfadecb3dae77161146874))

## 0.1.0-alpha.2 (2025-08-16)

Full Changelog: [v0.1.0-alpha.1...v0.1.0-alpha.2](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.1.0-alpha.1...v0.1.0-alpha.2)

### Bug Fixes

* **mcp:** generate additionalProperties=true for map schemas to avoid validation issues ([7a78449](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/7a7844905639245556d6f554d5af33b09b9615c0))


### Chores

* **deps:** update dependency @types/node to v20.17.58 ([9c2c06b](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/9c2c06b96509625c5ac9b4fc55646b159edfd70b))
* **internal:** formatting change ([e2661b5](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/e2661b5b4ab27f85c5c5f96155cd7ce84740c966))
* **mcp:** document remote server in README.md ([d0e4af8](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/d0e4af8f45a76a510f3481aac30a92f4928f3fb9))
* **mcp:** update README ([e6101fd](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/e6101fd64d82f626cff7fcc56f210c65fabc565b))

## 0.1.0-alpha.1 (2025-08-14)

Full Changelog: [v0.0.1-alpha.0...v0.1.0-alpha.1](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/compare/v0.0.1-alpha.0...v0.1.0-alpha.1)

### Features

* **api:** added offset-page pagination scheme ([b851393](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/b85139342de42253bec4f67e430b82e568b8702d))
* **api:** added PUT /api/v2/models to config ([73160be](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/73160beddfff4684a443ce52fd630ae9c27f98b8))
* **api:** added sensor update ([f0e80b7](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/f0e80b77cbc834fdb1576286d66aff0d575b9d6a))
* **api:** api update ([f666bf1](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/f666bf1358bdbde25664380e27e0c97d17ee7565))
* **api:** api update ([35860ec](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/35860ec7eba52ab86a19c5027b607020ae34b979))
* **api:** api update ([646c94c](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/646c94ca1c066348f7a4dc38087b59fcd2096da7))
* **api:** api update ([eae8b13](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/eae8b13fb63c1c01206b177707ae22ee8a2b45a0))
* **api:** api update ([afd992f](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/afd992f7c93115c45135362d2e91606e5f49bee1))
* **api:** api update ([f3da015](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/f3da0150555cb19636d4973afabda116336f7fd6))
* **api:** api update ([c460f73](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/c460f735bf1413d35f41c386add610ad22dddd75))
* **api:** api update ([2fe64b7](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/2fe64b7f36ae2e2d0ab7725d37a3162062231313))
* **api:** api update ([c65b378](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/c65b3789b478ffc87f2b65d99d4b7cf06faa8e00))
* **api:** api update ([af738cf](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/af738cf912486b5e171a4c6d8d54e04a6851a6d3))
* **api:** api update ([dce1bf2](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/dce1bf27a34289673d58e7765f529ee0cf52907b))
* **api:** api update ([d92057a](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/d92057a69392f85ab06f97ee5a4a6847375671a7))
* **api:** api update ([446d220](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/446d220a468cfab212c54f0289521eea52be8085))
* **api:** manual updates ([6120394](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/6120394fea0a88b5434842c8a5c7e133e4b80ccd))
* **api:** manual updates ([3c22829](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/3c22829e46bf8035b860a133a929cfa9567dfe0e))
* **api:** manual updates ([208158b](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/208158b72767038a14f652697b6c06f836a2443a))
* **api:** manual updates ([fe1b8dd](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/fe1b8dd2b26eb76bb9b529f1e5a0ae9ac0a3c4a0))
* **api:** manual updates ([624031c](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/624031c6808669d6a9e1cae41232f4c78fa97b24))
* **api:** manual updates ([fddce11](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/fddce118ff82698bf1e983f333f691c2795876b9))
* **api:** manual updates ([3b5638f](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/3b5638ffb58c855dc29b7af6a1e735284574caec))
* **api:** manual updates ([b3f3eff](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/b3f3eff17696cafb2413edffa9ad126deefc855a))
* **api:** manual updates ([6ed43e5](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/6ed43e58b4fdb443001bb46b9bfacd819dc698d8))
* **api:** manual updates ([57b7319](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/57b73190a9a00c56ab5c2a105dff514dda7068a5))
* **api:** manual updates ([31315fd](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/31315fd1ce20cd6e2abb2b1628c0d48d975b53f2))
* **api:** remove create /api/v2/models ([218c4e2](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/218c4e26fc9cfc9a94d67b804712c3b2580b8dd8))
* **api:** remove model intel routes ([e066fb9](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/e066fb9eacfa0570c20f3dd4437e41cc481ed499))
* **api:** update security to override to Bearer ([a98ca6a](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/a98ca6aeb94783968ecb2d2bfaf701b19ba43234))
* **api:** update via SDK Studio ([e19b85a](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/e19b85a616d1e603e21c1e7ea37279abda99bf6a))
* **api:** update via SDK Studio ([b2b3459](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/b2b3459214da929274e573fa51b5bfe996cc252a))
* **api:** update via SDK Studio ([3d2bcbb](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/3d2bcbb593e544d4fd7eed8422292e5671631d8e))
* **api:** update via SDK Studio ([136c0eb](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/136c0eb52e1662fbb106c46068d0dbb934a5ca26))
* **api:** update via SDK Studio ([b7df69a](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/b7df69a83a2376a7551625d5f673d28d3b89f704))
* clean up environment call outs ([95f60b3](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/95f60b3dbba1f66678e015a30764d57be8bc2481))
* **client:** add withOptions helper ([041c8c0](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/041c8c06e9e4ab1e70d4f8d6559741768fe120ea))
* **mcp:** add logging when environment variable is set ([f565dc2](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/f565dc2c13f687cc39b6458bd7fd1af018cea6f2))
* **mcp:** add unix socket option for remote MCP ([34b34d2](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/34b34d24863290a3f7833a7262ca137991c8940b))
* **mcp:** remote server with passthru auth ([cfe273e](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/cfe273e0d18f7d0dc0d36c08291b6eecfacf84aa))
* **mcp:** support dynamically discovering and invoking tools for APIs with many endpoints ([54ffcf3](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/54ffcf35a299a1e939ac5c5d55263f1741efe5b4))
* **mcp:** support filtering tool results by a jq expression ([76c6f41](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/76c6f4130e7fccf4fe8ffc78c121f80e4b1fea19))


### Bug Fixes

* **client:** always overwrite when merging headers ([32a1e97](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/32a1e970f58944188340c7ebdbbee92c2c7c26f3))
* **mcp:** avoid sending `jq_filter` to base API ([b83a648](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/b83a6484f14964471b00e1534296322b90dd4440))
* **mcp:** explicitly include zod and zod-to-json-schema in package.json ([a708896](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/a708896d3d3b42f03ebd7210585bbb776c7b0731))
* **mcp:** fix bug in header handling ([6ff2677](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/6ff267783fc72860c5d9b0f10405687826c35851))
* **mcp:** fix tool description of jq_filter ([8d53e5c](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/8d53e5c321b04fde20e04e59ed28a01a2401869b))
* **mcp:** include required section for top-level properties and support naming transformations ([afab1fd](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/afab1fdbb26d4168d84e932729ca7c59c273b11e))
* **mcp:** relax input type for asTextContextResult ([ead6e7c](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/ead6e7ce3f2a37e807c9134fb012e76b27fdeaa0))
* **mcp:** remove ajv dependency so MCP servers are more compatible with Cloudflare Workers ([fdb91b2](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/fdb91b2670e4461b21ed3bc0e666fde7aceb3d0f))
* **mcp:** reverse validJson capability option and limit scope ([3eb3773](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/3eb3773e0cd413a1a78a7370ce6f963fde21079a))
* **mcp:** support jq filtering on cloudflare workers ([ded9032](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/ded9032a378897863b0dd79db8979912884dace3))


### Chores

* **build:** automatically build subpackages if present ([2fa9d3c](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/2fa9d3ccfc701d7e5747cd36e87352e619a47cb8))
* **ci:** add timeout thresholds for CI jobs ([6745119](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/67451190a74b31c0666c60422237cea3fa0f558c))
* **ci:** only use depot for staging repos ([dbe8341](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/dbe83419e7af9fed2009119c7667e6715cbbdb2f))
* **client:** drop support for EOL node versions ([a2cd0dd](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/a2cd0dda8d891a6a6674ab6f380c489d5d7b3af5))
* **client:** minor internal fixes ([97e44d2](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/97e44d268edd57efe7005d5950444994b2982e93))
* configure new SDK language ([a13e752](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/a13e7529ec219e25fb76cfd5c818684bed12cd62))
* **internal:** codegen related update ([38b04c3](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/38b04c38aee4b797def3b1325905620dbbc53fdb))
* **internal:** codegen related update ([1bf91dd](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/1bf91ddc1c5e99795c221ce84797dbb7fe9de7ce))
* **internal:** codegen related update ([6bc2822](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/6bc28222d7c713747debf27c292ee9d71b716755))
* **internal:** codegen related update ([b705f74](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/b705f74fb54bbb940c6fe70e2954928c4b8de5f0))
* **internal:** codegen related update ([c5d552c](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/c5d552cf27ff515844916aeaa0779d547b6bfd9c))
* **internal:** codegen related update ([e92fc27](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/e92fc275698b3e0efb885c324f9ba5ccaf0d5753))
* **internal:** move publish config ([5962ed6](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/5962ed60235748620bff7579762a2054d0cf9d9a))
* **internal:** refactor utils ([29048ee](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/29048eedd3d23077a6be6cf43212fe400ff6d6e8))
* **internal:** remove redundant imports config ([b0cabe6](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/b0cabe6cd4f273a696691dc86a7e7728bc1ebed9))
* **internal:** share typescript helpers ([77f3344](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/77f334434a103857812aaee1cc20e97adcb54cae))
* **internal:** update comment in script ([a2af6ae](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/a2af6aedf8e809bf529be98c875a769a11cc67a0))
* make some internal functions async ([ed6b93a](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/ed6b93afdd01a04cf9abd0ffa9210a806b9acf64))
* **mcp:** formatting ([e717801](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/e7178013c6150737411de275dd3540d968705f18))
* **mcp:** minor cleanup of types and package.json ([2fa1745](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/2fa1745d24047fb0f5df1d05cdc8d4af65b7c4c9))
* **mcp:** refactor streamable http transport ([88126be](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/88126be1a40637b08b360279ac2f754437760fce))
* **mcp:** rework imports in tools ([487a142](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/487a142c5ef84f3f4d63ca128e4a121731e9b42f))
* **package:** remove engines ([9a533ee](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/9a533ee149b1dbfaab07f5e428c2bb652e31a6b7))
* **perf:** faster base64 decoding ([b1be077](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/b1be077802b7cc824072decf5fbbb5eca88703d5))
* **tests:** use node 22 for CI tests ([89d603a](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/89d603a7ac9addab4d05c97ef5ca5e1af3c340ce))
* **ts:** reorder package.json imports ([688574d](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/688574d35f4207346db332c05d34ceefafb47173))
* update @stainless-api/prism-cli to v5.15.0 ([5ef0c3d](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/5ef0c3da4a9a62144399046727f71c09429d001e))
* update SDK settings ([b11140a](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/b11140afa99ec2bb932570925a9d998156f34d03))


### Documentation

* add examples to tsdocs ([f95ad7f](https://github.com/hiddenlayer-engineering/hiddenlayer-sdk-typescript/commit/f95ad7f9711f8c8ddaf925f0dbda234a7b7bd2ac))
