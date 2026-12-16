# Breaking API Changes: v5.x → v6.0.0

v6.0.0 follows a change to the API specification. The client, its options and the model and community scanners stay, and every method v5.0.0 had keeps its name and path. What changes is the type of the Runtime evaluation outcome's action and of its detections' risk level, the triage severity type, the requests and responses of the compliance project, rule set and rule set settings methods, and the settings on a governance policy pack. `BLOCK` handling changes too: see [Runtime evaluation](#runtime-evaluation). `interactions.analyze` and `promptAnalyzer.create` are deprecated.

## Contents

1. [Runtime evaluation](#runtime-evaluation)
2. [Triage (beta)](#triage-beta)
3. [Compliance projects](#compliance-projects)
4. [Compliance rule sets](#compliance-rule-sets)
5. [Rule set settings](#rule-set-settings)
6. [Governance policy packs](#governance-policy-packs)
7. [Deprecated methods](#deprecated-methods)
8. [Other changes](#other-changes)
9. [New APIs](#new-apis)
10. [Migration checklist](#migration-checklist)

## Runtime evaluation

`runtime.evaluateInteraction` returns `InteractionEvaluationResponse`, as in v5.x. Two of its fields change type:

| Field | v5.x | v6.0.0 |
|---|---|---|
| `outcome.action` | `HiddenLayerApi.InteractionEvaluationOutcome.Action` | `HiddenLayerApi.RuntimeAction` |
| `outcome.detections[].risk_level` | `HiddenLayerApi.TriageSeverity` | `HiddenLayerApi.ThreatLevel` |

The values and member names stay: `RuntimeAction` has `None`, `Detect`, `Redact` and `Block` (`"NONE"`, `"DETECT"`, `"REDACT"`, `"BLOCK"`), and `ThreatLevel` has `Low`, `Medium`, `High` and `Critical` (`"LOW"`, `"MEDIUM"`, `"HIGH"`, `"CRITICAL"`). Only the type names change. `InteractionEvaluationOutcome.Action` and `TriageSeverity` are removed, so code that names them no longer compiles:

```typescript
// v5.x
if (result.outcome.action === HiddenLayerApi.InteractionEvaluationOutcome.Action.Block) {
    throw new Error("Blocked by HiddenLayer");
}
const critical = result.outcome.detections.filter(
    (detection) => detection.risk_level === HiddenLayerApi.TriageSeverity.Critical,
);

// v6.0.0
if (result.outcome.action === HiddenLayerApi.RuntimeAction.Block) {
    throw new Error("Blocked by HiddenLayer");
}
const critical = result.outcome.detections.filter(
    (detection) => detection.risk_level === HiddenLayerApi.ThreatLevel.Critical,
);
```

Code that compares with the string values, such as `result.outcome.action === "BLOCK"`, compiles against both versions.

`metadata.project` has a new `policy_pack_id`, the policy pack the evaluation applied; `policy_id` and `configuration_id` are documented as deprecated in favor of it. The field is required, so an object literal typed as `InteractionEvaluationResponse`, as in a test, needs it.

The 6.0.0 documentation of `evaluateInteraction` says that for a `BLOCK` action the API leaves the payload unchanged, so `outcome.effective_interaction` is the interaction as sent, and the caller must stop the interaction. The 5.x documentation said `BLOCK` substituted a canned block response. Don't forward `effective_interaction` when `action` is `BLOCK`.

## Triage (beta)

`HiddenLayerApi.TriageSeverity` is removed. `HiddenLayerApi.ThreatLevel`, with the same values and member names, types `TriageIssue.severity`, `TriageSeverityCount.severity` (in the `escalations_by_severity` of `triage.reports.list`) and the `severity` filter of `triage.issues.list`:

```typescript
// v5.x
const issues = await client.triage.issues.list({
    severity: [HiddenLayerApi.TriageSeverity.Critical, HiddenLayerApi.TriageSeverity.High],
});

// v6.0.0
const issues = await client.triage.issues.list({
    severity: [HiddenLayerApi.ThreatLevel.Critical, HiddenLayerApi.ThreatLevel.High],
});
```

`triage.issues.update` types the body's `severity` as `unknown` in both versions, so its calls need no change.

## Compliance projects

- `compliance.projects.get` returns `HiddenLayerApi.GetProjectItem` (v5.x: `HiddenLayerApi.compliance.GetProjectsResponse`, which was `GetProjectItem` with `is_default`). `GetProjectItem` now has `is_default` itself, so it replaces `GetProjectsResponse`; its other field changes follow. `compliance.GetProjectsResponse` and `IsDefaultProject` are removed.
- `tags` and `assets` are removed from the `create` and `update` requests and from `GetProjectItem`, and `HiddenLayerApi.AssetId` with them. `tags` was deprecated: read `system_annotations`.
- `list` no longer takes `q`. Filter with `name` or the new `alias`, each `{ eq }` or `{ contains }` and matched without regard to case.
- `risk_level`, which is deprecated, is typed `HiddenLayerApi.ProjectRiskLevel`, `"low" | "medium" | "high"`, on `create`, `update` and `GetProjectItem`. v5.x's `ProjectDetails.RiskLevel` and `GetProjectItem.RiskLevel` also accepted any string; both are removed.
- On `GetProjectItem`, `project_alias` is a `string`, empty when the project has no alias (v5.x: optional), and `escalation_details` is always present. `created_by` and `modified_by` are `string | undefined` (v5.x: also `null`).
- `delete` returns `Record<string, unknown>` (v5.x: `void`), and takes a project alias as well as an ID.

```typescript
// v5.x
const project: HiddenLayerApi.compliance.GetProjectsResponse = await client.compliance.projects.get({ id: projectId });
const projects = await client.compliance.projects.list({ q: "payments" });

// v6.0.0
const project: HiddenLayerApi.GetProjectItem = await client.compliance.projects.get({ id: projectId });
const projects = await client.compliance.projects.list({ name: { contains: "payments" } });
```

The 6.0.0 documentation of `update` says that it replaces `project_alias`, `escalation_details` and `risk_level`, so an omitted one is cleared. Send their current values to keep them.

## Compliance rule sets

- `create` and `update` take `HiddenLayerApi.RuleSetRequest` (v5.x: `RuleSetDetails`): `name`, and optional `description`, `tags` and the new `establish_as_baseline`. They no longer accept the fields the server sets: `created_at`, `created_by`, `modified_at`, `modified_by`, `is_editable` and `is_established`. `description` is optional (v5.x: required).
- `create` returns `HiddenLayerApi.RuleSetId`, `{ rule_set_id }`, instead of the rule set (`GetRuleSetItem`); call `ruleSets.get` to read the rest. `update` returns `RuleSetId` (v5.x: `void`) and `delete` returns `Record<string, unknown>` (v5.x: `void`).
- `list` no longer takes `q`; filter with `name`.
- `create` no longer throws `HiddenLayerApi.UnprocessableEntityError`: a 422 is a `HiddenLayerError` with `statusCode` 422. `delete` no longer throws `HiddenLayerApi.NotFoundError`: the 6.0.0 documentation says an ID that does not exist returns 200. A 409 from `delete`, when a project uses the rule set, is a `HiddenLayerApi.ConflictError`.
- On responses, `RuleSetDetails.tags` and `GetRuleSetItem.settings` are always present (v5.x: optional), and `created_by` and `modified_by` are `string | undefined` (v5.x: also `null`).

```typescript
// v5.x
const ruleSet = await client.compliance.ruleSets.create({ name: "strict", description: "Strict ruleset" });
console.log(ruleSet.rule_set_id, ruleSet.name);

// v6.0.0
const { rule_set_id } = await client.compliance.ruleSets.create({ name: "strict", description: "Strict ruleset" });
console.log(rule_set_id);
```

The 6.0.0 documentation says that `update` replaces `name`, `description` and `tags`, so an omitted `description` or `tags` is cleared, and that `delete` also deletes each of the tenant's policy packs that contain the rule set.

## Rule set settings

- `compliance.ruleSets.settings.update` takes `"If-Unmodified-Since"`, an HTTP date such as `Sat, 29 Oct 1994 19:43:31 GMT`, instead of `"If-Match"`, an entity tag. It no longer throws `HiddenLayerApi.PreconditionFailedError`. The 6.0.0 documentation answers an `"If-Unmodified-Since"` that isn't the settings' last modification time with a 409, a `HiddenLayerApi.ConflictError`. `PreconditionFailedError` is still exported, because `projects.update` and `ruleSets.update` still throw it, so a check for it around `settings.update` compiles but never matches. `PreconditionFailedErrorBody` is removed.
- `settings.create` and `settings.update` return `HiddenLayerApi.UpsertRuleSetSettingsResult`, `{ rule_set_id, settings_id }`. In v5.x, `create` returned `SettingsId`, `{ settings_id }`, and `update` returned `void`. `settings.delete` returns `Record<string, unknown>` (v5.x: `void`).
- `overlay` on `settings.list` and `settings.get` is typed `HiddenLayerApi.SettingsOverlay`, `"defaults" | "constraints"` (v5.x: `string`).
- `settings.get` takes an optional `"If-None-Match"`. `settings.list` is no longer deprecated.

```typescript
// v5.x
await client.compliance.ruleSets.settings.update({
    id: ruleSetId,
    settings_id: settingsId,
    "If-Match": etag,
    body: settings,
});

// v6.0.0
await client.compliance.ruleSets.settings.update({
    id: ruleSetId,
    settings_id: settingsId,
    "If-Unmodified-Since": lastModified,
    body: settings,
});
```

## Governance policy packs

On the `PolicyPack` that `governance.policyPacks.create`, `get` and `update` return, `settings` is `HiddenLayerApi.SettingsDetails[]` (v5.x: `SettingsDetailsWithSchema[]`). Its entries no longer have `json_schema`.

The policy pack methods (`governance.policyPacks.list`, `create`, `recommendations`, `get`, `update` and `delete`) and `governance.rulePacks.list` are no longer beta, so they log no beta warning.

## Deprecated methods

`interactions.analyze` and `promptAnalyzer.create` are marked `@deprecated` in their JSDoc, so editors and linters that read the tag flag their calls. They log nothing at run time and work as in v5.x. The tag names no replacement; the Runtime Security v2 evaluation methods, `runtime.evaluateInteraction`, `runtime.evaluateRequest` and `runtime.evaluateResponse`, are not deprecated.

## Other changes

- `scans.upload.start` no longer requires `model_name` and `model_version`.
- `SsoIntegrationSamlV2`, which the `ssoIntegrations` methods return, has a new required `request_signing` (`HiddenLayerApi.SsoIntegrationRequestSigning`), so an object literal typed as `SsoIntegrationSamlV2`, as in a test, needs it.
- `HiddenLayerApi.ContentTooLargeError`'s `body` is typed `unknown` (v5.x: `HiddenLayerApi.ProblemDetailsV2`). The beta `evaluations.redTeamV2.create` and `evaluations.redTeamV2.simulated` throw it, as does the new `detection.interactions.create`.

## New APIs

v6.0.0 adds the `client.detection` and `client.reporting` resources, `compliance.projectSearches.create` and `governance.detectionRules`. [reference.md](../reference.md) lists each method.

## Migration checklist

- [ ] Replace `HiddenLayerApi.InteractionEvaluationOutcome.Action` with `HiddenLayerApi.RuntimeAction`, and `HiddenLayerApi.TriageSeverity` with `HiddenLayerApi.ThreatLevel`.
- [ ] Add `policy_pack_id` to `InteractionEvaluationResponse` objects, and `request_signing` to `SsoIntegrationSamlV2` objects, built in tests.
- [ ] Stop the interaction, rather than forwarding `outcome.effective_interaction`, when `outcome.action` is `BLOCK`.
- [ ] Type the result of `compliance.projects.get` as `HiddenLayerApi.GetProjectItem`.
- [ ] Remove `tags`, `assets` and `q` from compliance project calls, and `q` and the fields the server sets from compliance rule set calls.
- [ ] Pass a project's `risk_level` as `"low"`, `"medium"` or `"high"`.
- [ ] To keep them, send `project_alias`, `escalation_details` and `risk_level` when you update a compliance project, and `description` and `tags` when you update a rule set.
- [ ] Read only `rule_set_id` from `compliance.ruleSets.create`, and get the rule set for the rest.
- [ ] Send `"If-Unmodified-Since"` instead of `"If-Match"` to `compliance.ruleSets.settings.update`, and detect a conflicting edit as `HiddenLayerApi.ConflictError`: `instanceof PreconditionFailedError` still compiles but no longer matches.
- [ ] Detect a 422 from `compliance.ruleSets.create` by `statusCode`, and a rule set in use by `ConflictError` from `delete`, which no longer throws `NotFoundError`.
- [ ] Pass `overlay` as `"defaults"` or `"constraints"`.
- [ ] Stop reading `json_schema` from `PolicyPack.settings`.
