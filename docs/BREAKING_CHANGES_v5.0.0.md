# Breaking API Changes: v4.x → v5.0.0

v5.0.0 makes one breaking change: a scan's requested scan location is optional. The client, its options, the model and community scanners, every method and every other type stay as they are in 4.3.1. 4.3.0 changed the scan result types in a minor release, so code that moves to 5.0.0 from 4.2.x or earlier also needs the changes in [Also from 4.3.0](#also-from-430).

## Requested scan location is optional

`ScanModelInventoryDetailsV3.requested_scan_location` is `string | undefined` (v4.x: `string`). It is on the `inventory` of every scan report: the reports `scans.jobs.retrieve`, `scans.jobs.list` and `scans.results.retrieveSummary` return, and the `ScanReport` that `client.modelScanner` and `client.communityScanner` return. The API leaves it out when a scan has no files, as for a model hosted by a provider such as AWS Bedrock or Azure AI Foundry, which `inventory.provider_details` identifies instead.

```typescript
// v4.x
const location: string = report.inventory.requested_scan_location;

// v5.0.0
const location: string = report.inventory.requested_scan_location ?? "";
```

## Also from 4.3.0

4.3.0 changed the scan result types to match what the API returns. It was released as a minor version, so a `^4.2.0` range in `package.json` already installs it; code still on 4.2.x meets these changes on the way to 5.0.0. From 4.0.x or 4.1.x, also see the 4.1.0 and 4.2.0 entries in [CHANGELOG.md](../CHANGELOG.md): 4.1.0 removed the `OauthScope` type, and 4.2.0 replaced `RedTeamRunOutcome.RunStatus` with `RedTeamRunStatus`.

### SARIF export

`client.scans.results.sarif` returns `Record<string, unknown>` (4.2.x: `string`). 4.2.x returned the same parsed SARIF log and only typed it as a string, so the change is to the type alone: code that used the result as a string no longer compiles. Serialize it before you write it to a file:

```typescript
// v4.2.x
const sarif: string = await client.scans.results.sarif({ scan_id: scanId });

// v4.3.0 and later
const sarif = await client.scans.results.sarif({ scan_id: scanId });
await writeFile("scan.sarif", JSON.stringify(sarif, null, 2));
```

### Optional detection and file result fields

The API can leave out these fields of a file result and of its detections, so they can be `undefined`:

| Field | 4.2.x | 4.3.0 |
|---|---|---|
| `ScanDetectionV3.risk` | `ScanDetectionV3.Risk` | `ScanDetectionV3.Risk \| undefined` |
| `ScanDetectionV3.likelihood`, `impact`, `cwe`, `cwe_href` | `string` | `string \| undefined` |
| `ScanDetectionV3.owasp`, `cve` | `string[]` | `string[] \| undefined` |
| `ScanFileResultV3.end_time` | `string` | `string \| undefined`, absent while the file's scan is pending or running |

`risk` and `owasp` are legacy fields: `threat_type` and `owasp_issues` replace them.

### Model card severity

On the deprecated `models.cards.list`, `ModelCardV4.model_scan_severity` is renamed `model_scanner_severity`, the name the API returns, and its type `ModelCardV4.ModelScanSeverity` is renamed `ModelCardV4.ModelScannerSeverity`. The type drops `NotAvailable` (`"not available"`) and adds `NoSeverity` (`""`), the value when model scanning is off, the model has no scan, or the scan has no severity on this scale.

### Hugging Face token

`client.modelScanner.scanHuggingFaceModel` with `hfToken: true` sends the Hugging Face token configured on the machine: `HF_TOKEN`, then `HUGGING_FACE_HUB_TOKEN`, then the file `hf auth login` saves (`HF_TOKEN_PATH`, else `$HF_HOME/token`, where `HF_HOME` defaults to `$XDG_CACHE_HOME/huggingface` or `~/.cache/huggingface`). 4.2.x sent no token, so a private or gated repository failed as an anonymous request. With `hfToken: true` and no token configured, the scan now rejects before it downloads anything. Leave `hfToken` out to scan a public repository without a token.

## Migration checklist

- [ ] Handle an `undefined` `inventory.requested_scan_location`.
- [ ] From 4.2.x or earlier: serialize the result of `scans.results.sarif` before writing it to a file.
- [ ] From 4.2.x or earlier: handle `undefined` in the `ScanDetectionV3` fields `risk`, `likelihood`, `impact`, `owasp`, `cve`, `cwe` and `cwe_href`, and in `ScanFileResultV3.end_time`.
- [ ] From 4.2.x or earlier: read `model_scanner_severity` and `ModelCardV4.ModelScannerSeverity` on model cards.
- [ ] From 4.2.x or earlier: configure a Hugging Face token where a scan passes `hfToken: true`, or leave `hfToken` out for public repositories.
- [ ] From 4.0.x or 4.1.x: also apply the 4.1.0 and 4.2.0 changes in [CHANGELOG.md](../CHANGELOG.md).
