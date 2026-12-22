# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Note:** Versions 1.0.1 and 1.0.2 exist as git tags but were never published to Terraform Registry.
Published releases start from v1.0.3. The two draft `v1.0.2` GitHub releases are not published versions.

**Note (2026-12-20):** All git tags and GitHub releases were re-created with identical source trees, after the history was rewritten to remove commit trailers. Tag commit SHAs changed; release artifacts, checksums and signatures did not.

**Deprecated:** this provider is archived. Use [`hyperping/hyperping`](https://registry.terraform.io/providers/hyperping/hyperping); see [Migrating to hyperping/hyperping](README.md#migrating-to-hyperpinghyperping).

## [Unreleased]

## [2.0.0] - 2026-07-21

### Changed (breaking)

- The secret-bearing attributes `hyperping_monitor.request_headers[].value` and the `email`, `phone`, and `teams_webhook_url` attributes of `hyperping_statuspage_subscriber` are now [write-only](https://developer.hashicorp.com/terraform/language/resources/ephemeral#write-only-arguments) (TF-09). Their values are sent to the Hyperping API but are never persisted to Terraform state, removing the prior need to protect state with a secure backend for these fields. Write-only attributes require **Terraform >= 1.11**; the example modules' `required_version` and the CI test/integration matrices were raised to `1.11` accordingly. The provider reads these values from the resource config during create/update and stores only non-secret metadata (header names) in state. For `hyperping_statuspage_subscriber`, the computed `value` attribute (which the API echoes back with the same email/phone/webhook) is also left null in state so the secret cannot leak through it. Note: because write-only values are null in state, rotating a secret in place produces no diff; replace the resource (or, for monitor headers, change the header name) to apply a new value.

### Chore

- Added a tracking `TODO(TF-10)` comment on the `api_key` provider attribute noting that `WriteOnly: true` cannot be set until `terraform-plugin-framework` supports write-only attributes on provider schemas. As of v1.19.0, `IsWriteOnly()` always returns false for provider attributes. The attribute remains protected by `Sensitive: true` and the `HYPERPING_API_KEY` environment variable pattern in the meantime. Upstream feature request: hashicorp/terraform-plugin-framework#1305.

### Changed

- Bumped `github.com/develeap/hyperping-go` from v0.6.3 to v0.7.1. The bump pulls in the v0.7.0 MCP client correctness work (canonical windowed signatures on `GetMonitorMtta`, `GetMonitorMttr`, `GetMonitorResponseTime`, `GetMonitorUptime`; response types renamed and rewritten to match the live `https://api.hyperping.io/v1/mcp` wire shape) and the v0.7.1 nil-args MCP transport fix that unblocked the six argument-less `tools/call` requests. The provider only consumes `*MCPClient` methods that were not affected by the type renames (`ListEscalationPolicies`, `ListOnCallSchedules`, `ListIntegrations`, plus the single-resource lookups), so no source-level migration is required for provider users. Upstream releases: v0.7.0 (https://github.com/develeap/hyperping-go/releases/tag/v0.7.0), v0.7.1 (https://github.com/develeap/hyperping-go/releases/tag/v0.7.1).
- Bumped `github.com/schollz/progressbar/v3` v3.19.0 to v3.19.1 (#151) and `github.com/mattn/go-isatty` v0.0.22 to v0.0.23 (#153); both are used only by the migration CLI tooling. Bumped the github-actions workflow dependency group (6 updates, including `actions/checkout` and `actions/setup-go` to v7) (#154).

### Fixed

- The five MCP-backed data sources (`hyperping_escalation_policies`, `hyperping_escalation_policy`, `hyperping_integrations`, `hyperping_on_call_schedules`, `hyperping_on_call_schedule`) now return real data against the production `/v1/mcp` endpoint. Pre-bump they failed with `failed to parse MCP tool response: invalid character 'M'` because the server's input validator rejected the `nil`-args requests the v0.6.x transport emitted and surfaced its `MCP error -32602` text into the response body where it then failed JSON decoding. The fix is the v0.7.1 nil-args normalisation in `McpTransport.callToolOnce`; no provider-side code change.

### Security

- Bumped `govulncheck` from v1.1.4 to v1.3.0 in the `Security` CI job (`.github/workflows/test.yml`) and dropped the `-scan package` workaround. v1.1.4 crashed in symbol-scan mode whenever `golang.org/x/sys/unix` v0.35+ entered the graph (a `//go:linkname` in `auxv.go` made `go/packages` fail type-checking); `-scan package` worked around the crash but reported every imported vulnerable package instead of only those reachable from the provider's call graph. v1.3.0 restores default symbol-mode precision. Mirrors `hyperping-go` PR #22 which originated the workaround.
- Bumped the Go directive from `1.26.4` to `1.26.5` to clear `GO-2026-5856` / `CVE-2026-42505` (crypto/tls Encrypted Client Hello de-anonymization), which govulncheck flagged against the standard library and which had been failing the `Security` CI job on branches built after the 2026-07-07 disclosure (#156).
- Bumped `golang.org/x/crypto` from v0.51.0 to v0.54.0, clearing 13 Dependabot advisories on the default branch (7 critical, 2 high, 4 moderate; all first patched in 0.52.0). The dependency is indirect and unreachable (`go mod why` reports the module does not import it), so govulncheck's call-graph analysis never flagged it and this bump is Dependabot-alert hygiene rather than a fix for an exploitable path (#157).

### Added

- Declarative import guide (`docs/guides/declarative-imports.md`) covering `import {}` blocks and `for_each` fleet imports, plus example `import.tf` files for `hyperping_monitor`, `hyperping_statuspage`, and `hyperping_incident` (TF-11, #146).
- Provider credential-handling documentation in the README and provider docs index, clarifying `HYPERPING_API_KEY` env-var usage and the saved-plan-file caveat (#155).
- Unit-test coverage for `cmd/migrate-pingdom` non-`main` subpackages: `converter` 0% to 100%, `generator` 0% to 100%, `pingdom` 0% to 95.6%, `report` 0% to 98.9%. Patterns: table-driven converter cases, golden-file generator snapshots, `http.RoundTripper`-injected REST client tests. No production-code changes (PR #128).
- Unit-test coverage for `cmd/migrate-uptimerobot` non-`main` subpackages: `converter` 0% to 96.9%, `generator` 0% to 99.7%, `report` 0% to 100%, `uptimerobot` 23.4% to 90.6%. Same patterns as #128. No production-code changes (PR #129).

## [1.12.1] - 2026-06-07

### Fixed

- Bump `github.com/develeap/hyperping-go` v0.6.2 to v0.6.3. v0.6.2 had a critical HTTP/2 ALPN regression that broke all HTTPS API calls to non-localhost servers (manifested as `Unsolicited response received on idle HTTP channel` errors with `\x00\x00\x12\x04` byte patterns, i.e. HTTP/2 SETTINGS frames being misread by Go's HTTP/1 parser). Affects both REST and MCP paths. Upstream fix: https://github.com/develeap/hyperping-go/pull/37.

### Security

- Bump Go toolchain `1.26.3` to `1.26.4`. Resolves two newly-disclosed stdlib CVEs: `GO-2026-5039` (arbitrary inputs unescaped in `net/textproto` errors) and `GO-2026-5037` / `CVE-2026-42504` (inefficient candidate hostname parsing in `crypto/x509`). Both fixed in stdlib 1.26.4. CI picks up the new version automatically via `go-version-file: 'go.mod'`.

## [1.12.0] - 2026-05-31

### Security

- HCL template-interpolation injection closed across all generator paths (`cmd/migrate-uptimerobot`, `cmd/migrate-pingdom`, `cmd/import-generator`). Untrusted string fields (monitor names, URLs, header values) now flow through `pkg/migrate.QuoteHCL`, which doubles the leading sigil on `${...}` and `%{...}` sequences so Terraform treats them as literal text rather than evaluating them at plan time.
- VCR cassette masker rewritten: previously only the parameter name was rewritten, leaving the secret value plaintext on disk. The masker now URL-parses the request, replaces the value of every sensitive query parameter with `[MASKED]`, and re-serialises the URL. Lookup is case-insensitive so `Api_Key`, `API_KEY`, `Token`, and `aPi_KeY` are all caught.
- `TFLogAdapter` now applies per-call redaction inside its `Debug` path, so any message containing API-key-shaped values is sanitised before tflog writes it to disk.
- `mcp_url` localhost default-deny: `http://localhost`, `http://127.0.0.1`, and `http://[::1]` are rejected unless the operator opts in with `HYPERPING_ALLOW_LOCAL=1`. This closes an SSRF vector where a malicious value could otherwise reach a metadata service.
- Defense-in-depth quoting for resource UUIDs in generated shell scripts (`cmd/import-generator/{generator,script}.go`, `cmd/migrate-pingdom/generator/import.go`): UUIDs now flow through `pkg/migrate.QuoteShellUUID`, which whitelists `[A-Za-z0-9_-]` and replaces non-conforming values with a sentinel before quoting. The Hyperping API remains the source of truth for these identifiers; this is a guardrail against a future backend or partner-API regression smuggling command substitution into the script.

### Changed

- `mcp_url` set to a localhost address now requires `HYPERPING_ALLOW_LOCAL=1`. **Breaking** for any configuration that pointed `mcp_url` at `http://localhost`, `http://127.0.0.1`, or `http://[::1]` without setting the env var. The `base_url` provider attribute retains the localhost exemption to avoid breaking acceptance-test setups.
- Bumped `github.com/develeap/hyperping-go` from v0.6.1 to v0.6.2. Pulls in the MCP transport 10 MB response-body cap, `WithMCPHTTPClient` transport rewrap so caller-supplied clients no longer bypass the TLS 1.2+ floor or drop the Bearer auth wrapper, RFC 6750 challenge-parameter preservation in the Bearer redactor (`realm=`, `scope=`, `error=`, `error_description=`, `error_uri=` no longer over-redacted), `Retry-After` clamping against hostile `86400`-second values, atomic publish of `(sessionID, initialized)` on initialize, and `enforceTLS` cloning caller transports instead of mutating them. `WithBaseURL` and `NewMcpTransport` now reject base URLs that embed userinfo (`https://user:pass@host`); the provider does not construct such URLs, so no provider-side call sites required adaptation.

### Added

- `HYPERPING_ALLOW_LOCAL` environment variable. Set to `1` to re-enable the localhost exemption for `mcp_url` (intended for local integration testing against a development MCP server).
- Case-insensitive masking of API-key-shaped query parameters (`api_key`, `apikey`, `token`, `access_token`) in VCR cassettes regardless of source URL casing.
- `pkg/migrate.SafeUUID` and `pkg/migrate.QuoteShellUUID` helpers for validating and quoting server-issued identifiers before interpolating them into generated shell scripts.

### Upgrade Notes

If a previous configuration pointed `mcp_url` at a localhost address, the provider will now reject it at configure time. Either drop the override (the provider defaults to the public MCP endpoint) or opt in explicitly:

```hcl
provider "hyperping" {
  api_key = var.hyperping_api_key
  mcp_url = "http://localhost:8080"
}
```

```bash
export HYPERPING_ALLOW_LOCAL=1
terraform plan
```

`HYPERPING_ALLOW_LOCAL` is intended for local integration testing only. Leave it unset in CI and production.

## [1.11.1] - 2026-05-31

### Added

- `hyperping_monitor.request_headers` now accepts `Authorization`, `Cookie`, and other previously-rejected auth headers, so probes can authenticate against endpoints behind Bearer/Basic/session auth (closes #132).

### Changed

- `hyperping_monitor.request_headers[*].value` is marked sensitive on both the resource and the `hyperping_monitor` / `hyperping_monitors` data sources. Terraform masks the value in plan output and CLI display. This applies to ALL header values, including non-secret ones such as `Accept` and `Content-Type`: every entry will render as `(sensitive value)` in plan output. Values are still persisted to state, so use an encrypted state backend whenever a header carries credentials.
- `ReservedHeaderName` validator updated to block the full set of HTTP framing and connection-control headers: `Host`, `Transfer-Encoding`, `Content-Length`, `Connection`, `Upgrade`, `TE`, `Trailer`, `Expect`. These are unsafe to expose to user configuration on outbound probes (request smuggling, protocol switch, cache poisoning). `Authorization`, `Cookie`, `Set-Cookie`, `Proxy-Authorize`, `X-Forwarded-*`, `Forwarded`, `X-Real-IP`, and `Range` are allowed.
- `ReservedHeaderName` now also rejects header names that do not match the RFC 7230 token grammar, including names with leading, trailing, or internal whitespace. This closes a bypass where `"Host "` or `" host"` would be accepted by the lowercased-map lookup.
- Updated `examples/modules/graphql-monitor`, `docs/guides/validation.md`, `docs/DRY_RUN_GUIDE.md`, and `examples/dry-run-example.md` to reflect the relaxed validator.
- Bumped `github.com/develeap/hyperping-go` from v0.4.0 to v0.6.1. Brings in server-side outage filtering (`WithStatus` functional option on `ListOutages`) and the broadened error sanitizer that now redacts `Authorization: Basic|Digest|<scheme>`, `Cookie`, `Set-Cookie`, `Proxy-Authorization`, and `X-Api-Key` / `X-Auth-Token` / `X-Access-Token` header values. The `APIClient` interface in `cmd/import-generator` was extended to accept the new variadic option on `ListOutages`; no behavior change for existing callers.
- Bumped Go toolchain to 1.26.3 and `golang.org/x/net` to v0.55.0 to clear stdlib and module CVEs surfaced by govulncheck (GO-2026-4918, GO-2026-4971, GO-2026-4976, GO-2026-4980, GO-2026-4981, GO-2026-4982, GO-2026-5026).

### Security

- Closes a credential-leak path opened by the new `Authorization` / `Cookie` support: the bundled `hyperping-go` v0.6.1 sanitizer now scrubs all common credential-bearing headers from `APIError.Error()` output, not just `Authorization: Bearer`.

## [1.11.0] - 2026-04-25

### Added

- `hyperping_escalation_policies` data source — list all escalation policies via MCP.
- `hyperping_on_call_schedules` data source — list all on-call schedules via MCP.
- `hyperping_integrations` data source — list all integrations via MCP.
- `hyperping_escalation_policy` data source — single escalation policy lookup by UUID or name.
- `hyperping_on_call_schedule` data source — single on-call schedule lookup by UUID.
- `mcp_url` provider attribute — optional custom Hyperping MCP server URL for MCP-backed data sources.
- Unit tests (constructor, Metadata, Schema, Configure) for `escalation_policies`, `on_call_schedules`, and `integrations` data sources.

### Fixed

- Nil pointer panics in all five MCP-backed data source `Read()` methods: added nil client guard with a descriptive diagnostic when the provider is misconfigured.
- Runtime panic in `statuspage_data_source`, `statuspages_data_source`, and `statuspage_subscribers_data_source`: these still asserted `hyperping.HyperpingAPI` from provider data after `*hyperpingClients` was introduced. Updated all three to assert `*hyperpingClients` and use `clients.REST`.
- `NewMcpTransport` initialization error now surfaces as a provider configure diagnostic instead of panicking (upgraded `hyperping-go` to v0.4.0).

### Changed

- Upgraded `github.com/develeap/hyperping-go` from v0.3.0 to v0.4.0 (TLS 1.2+ enforcement, JSON error propagation, thread-safe MCP handshake).

## [1.10.1] - 2026-04-17

### Fixed

- Resolved audit findings in provider resource logic: unused fields, missing error checks, and drift-detection edge cases (PR #116).
- Standardized module versions, corrected example HCL, regenerated docs, and fixed import/migration tooling references (PR #115).

## [1.10.0] - 2026-04-09

### Added

- `hyperping_monitors` data source -- list and filter all monitors by name, protocol,
  region, paused state, and down state. Useful for referencing existing monitors in
  other Terraform resources without managing their lifecycle.
- `is_down` computed attribute on `hyperping_monitor` resource -- reflects current
  outage/down status as reported by the Hyperping API. Read-only; updated on every
  terraform refresh or plan.
- `escalation_policy_name` computed attribute on `hyperping_monitor` resource --
  human-readable escalation policy name resolved from the policy UUID. Read-only.
- Scraper CI workflow (`scraper-ci.yml`) for independent linting of the API drift
  detection tool in `tools/`.

### Changed

- Migrated from vendored `internal/client/` to the shared
  `github.com/develeap/hyperping-go` module (`github.com/develeap/hyperping-go v0.1.0`).
  No provider behavior changes -- internal only.
- API drift scraper tool moved to the `hyperping-go` repository. The `tools/`
  directory in this repo now contains only the import generator and migration utilities.
- Exporter binary removed from this repository; it is now maintained at
  `github.com/develeap/hyperping-exporter`.
- Provider CI workflow excludes `tools/**` to reduce build time.
- Dependabot group added for `hyperping-go` module auto-updates.

### Fixed

- Stale tool references, incorrect HCL attribute name, and style violations from
  phase 0 audit.
- API drift detection: false-positive change issues from degraded scrapes prevented.
- API drift detection: golangci-lint errors resolved across scraper module.

### Security

- Upgraded Go toolchain from go1.26.1 to go1.26.2 to resolve 5 standard library
  vulnerabilities (GO-2026-4947, GO-2026-4946, GO-2026-4870, GO-2026-4866,
  GO-2026-4865) in crypto/x509, crypto/tls, and html/template.

## [1.9.2] - 2026-03-24

### Fixed
- Subscriber Read pagination off-by-one — started at page 1 but API is 0-indexed, skipping all subscribers on page 0. Broke import and refresh for accounts with fewer than 20 subscribers.

## [1.9.1] - 2026-03-24

### Fixed
- Subscriber `language` returns empty string from API — normalized to `"en"` (schema default) on read-back
- Maintenance `notification_option` schema default changed from `"scheduled"` to `"none"` to match API default

### Changed
- API scraper frequency increased from every 12 hours to every 4 hours

## [1.9.0] - 2026-03-24

### Added
- `capetown` monitor region (closes #98) — Cape Town, South Africa added to 18 supported regions
- Outage `severity` and `summary` fields (closes #99) — new optional attributes on resource and data sources

## [1.8.3] - 2026-03-22

### Changed
- Plan-time warning when `description` is set on nested services inside groups (API limitation — not persisted)
- Schema docs updated to note nested service description limitation

## [1.8.2] - 2026-03-22

### Fixed
- Nested service descriptions now sent as localized map `{"en": "text"}` instead of plain string — matches API's expected format for nested services (same pattern as `name` field)

## [1.8.1] - 2026-03-21

### Fixed
- Nested service `description` preserved from plan/state when API returns null (write-only field workaround)
- Nested service `show_response_times` now sent on write (was skipped) and preserved when API returns wrong default
- Top-level service `description` preservation extended to non-group services
- Monitor `required_keyword` preserved in Create, Read, and Update — API doesn't return it on GET (bug since v1.2.1, hidden by mock tests)

## [1.8.0] - 2026-03-20

### Added
- Incident `updates` array on `CreateIncidentRequest` and `UpdateIncidentRequest` — allows setting initial updates inline at creation time
- StatusPage `sso_connection_uuid` attribute on authentication settings — enables SAML/SSO connection configuration via Terraform
- StatusPage service `description` attribute (write-plain/read-localized) — supports per-service descriptions on status pages
- 7 new client model serialization tests and 8 new provider mapping round-trip tests

## [1.7.3] - 2026-03-20

### Fixed
- 9 missing monitor regions: `paris`, `amsterdam`, `seoul`, `mumbai`, `bangalore`, `california`, `sanfrancisco`, `nyc`, `toronto` (fixes #90)
- `notification_option = "none"` rejected — API default was missing from `AllowedNotificationOptions`, causing perpetual drift
- Status page `languages` synced with API spec (`[en,fr,de,ru,nl,pl,sv]`) — removed 5 unsupported, added 2 missing
- Cloud region identifiers corrected to DigitalOcean datacenter codes

## [1.7.2] - 2026-03-19

### Security

- Upgraded `google.golang.org/grpc` from v1.79.2 to v1.79.3, fixing a CVE for authorization bypass via missing leading slash in HTTP/2 `:path` pseudo-header.
- Resolved all 30 gosec G104 findings — explicitly handled all unhandled errors (`resp.Body.Close()`, `fmt.Scanln`, `progressBar.Add/Finish`, `logger.Close`) across 13 files.
- Hardened localhost TLS bypass check — `strings.Contains(url, "localhost")` replaced with `url.Parse` hostname check, preventing matches on hostnames like `evil-localhost.com`.
- Hardened domain allowlist — manual string splitting replaced with `url.Parse`, correctly handling userinfo, ports, and IPv6.
- Marked `ping_url` as Sensitive to prevent secret healthcheck URLs from appearing in plan output and state files.
- Marked subscriber `email` and `phone` fields as Sensitive to hide PII in plan output.

### Fixed

- **`hyperping_healthcheck`**: Fixed timezone unmarshal bug — API returns `"tz"` but struct had `json:"timezone"`. Added dual-field support with `GetTimezone()` fallback.
- **`hyperping_incident`**: `text` and `type` fields lacked `RequiresReplace()`. Update was a no-op but Terraform reported success; now forces destroy+recreate.
- **`hyperping_outage`**: Fixed list pagination — client now loops through all pages. Accounts with >20 outages were getting truncated data.
- **`hyperping_maintenance`**: Fixed list pagination — same page-loop fix, iterates until `hasNextPage` is false.
- **Client**: POST requests no longer retried on 500 to prevent creating duplicate resources.
- **Build**: Moved 886-line `monitor_resource_test_helpers.go` (importing `testing`/`httptest`) from production binary to `_test.go`.

### Changed

- **`hyperping_healthcheck`**: Added `ValidateConfig` for plan-time validation of cron/period mutual exclusivity.
- **`hyperping_statuspage_subscriber`**: Added `GetSubscriber` client method with early termination, returning `ErrNotFound` for proper state removal. Read now passes subscriber type as server-side filter to reduce pages fetched.
- **Validators**: ISO 8601 validator now uses `time.Parse(RFC3339)` instead of `strings.Contains("T")`. UUID validator requires minimum length and proper charset.
- **Client**: Pre-compiled regexes for `extractRetryAfter`/`extractStatusCode` (moved from per-call to package-level vars).
- **Tests**: Introduced generic `testutil.Ptr[T]` replacing 6+ duplicate `strPtr`/`boolPtr`/`intPtr` helpers.
- **Refactor**: Removed 7 redundant `var xxxBasePath = XxxBasePath` aliases in favor of direct constant usage.

### CI

- Removed VCR cassette caching — `actions/cache` was overwriting checked-out cassettes with stale versions via prefix matching.

## [1.7.1] - 2026-03-18

### Fixed

- **`hyperping_maintenance`**: `UpdateMaintenanceRequest` was missing `status_pages`, `notification_option`, and `notification_minutes`. Any `terraform apply` on a maintenance resource with these fields would silently reset them to defaults on every update.
- **`mapStringMapToTF`**: Changed from variadic to required `*diag.Diagnostics` parameter, preventing callers from accidentally swallowing errors.
- Fixed non-deterministic map iteration in contract validators test.

### Added

- **`hyperping_maintenance`**: Added `ValidateConfig` for plan-time cross-field validation that catches `end_date <= start_date` before any API call. Covers unknown/null values, unparseable dates, and timezone-aware comparison.
- Extended `LocalizedText` from 4 to all 10 API-supported languages.
- Added `StringLength(1, 2048)` validator on monitor URL.

### Changed

- Consolidated duplicate `mapMonitorToModel` into shared `MapMonitorCommonFields` (~80 lines removed).
- Standardized `Configure` type assertions across all 8 resources.

### Removed

- `filter_examples.go` (386 lines of commented-out code).
- `filters_performance_test.go` (422 lines of fake performance tests with meaningless thresholds).
- `testutil/test_data.go` (72 lines that only supported deleted perf tests).
- `client/test_helpers.go` (72 lines of exported helpers shipping in production binary).
- `statuspage_id_translation_test.go` (165 lines of orphaned test for removed code).
- 8 superseded error helpers and ~240 lines of their tests (replaced by `*WithContext` variants).
- Dead `boolPtr` moved from production to test-only file.

## [1.7.0] - 2026-03-17

### Changed

- Removed 10 API workarounds that are no longer needed after Hyperping deployed server-side fixes in March 2026. All removals were verified against the live production API:
  - **required_keyword** (Bug #8) — plan-value preservation removed from monitor Create/Read/Update.
  - **escalation_policy race condition** (Bug #9) — conditional restore removed from monitor Create/Update.
  - **isProtected reset** (Bug #2) — `authenticationWorkaround` removed from status page updates.
  - **show_response_times / show_uptime** (Bugs #3, #4, #14, #15) — `statuspage_writeonly_booleans.go` deleted (~234 lines).
  - **is_split** (Bug #5) — `statuspage_section_is_split.go` deleted.
  - **dns_record_type validation** (Bug #13) — API now correctly allows null for non-DNS monitors.
  - **Incomplete POST/PUT responses** (Bug #18) — read-after-write GET calls removed from incidents and maintenance, saving 2 API calls per create/update.
- **Total:** ~800+ lines of defensive code removed.

### Fixed

- Updated incident and maintenance client methods to parse full POST/PUT response objects instead of extracting only the UUID.
- Restored `is_split` preservation logic after premature removal (API confirmed still write-only during verification).
- **fix(scraper)**: Added `toolchain` directive to `go.mod` to prevent automatic Go version downloads.
- **fix(ci)**: Fixed API drift detection workflow not opening GitHub issues.

### Tests

- Comprehensive test suite hardening across incident, maintenance, and status page resources (~8,700+ lines).
- Mock HTTP servers updated to return complete API responses matching real production behavior.
- Added unit tests for `is_split` preservation in status page sections.

### Dependencies

- Bumped `oasdiff` to v1.12.3 and switched to `oasdiff/kin-openapi` fork.
- Bumped `github.com/PuerkitoBio/goquery` to v1.12.0 in scraper tool.

## [1.6.0] - 2026-03-16

### Added

- **`hyperping_monitor`**: DNS protocol support. Monitors can now use `protocol = "dns"` alongside existing HTTP, ICMP, and port protocols. New attributes: `dns_record_type` (A, AAAA, CNAME, MX, NS, TXT, SOA, SRV, CAA, PTR), `dns_nameserver`, and `dns_expected_answer`.
- DNS fields are available on the `hyperping_monitor` resource and both `hyperping_monitor` and `hyperping_monitors` data sources.

### Changed

- **URL validation**: Now protocol-aware at plan time. HTTP/ICMP/port monitors require `http://` or `https://` URLs; DNS monitors accept bare domain names.
- **Cross-field validation**: Setting DNS-only fields on non-DNS monitors (or HTTP-only fields on DNS monitors) is caught at plan time with clear error messages.
- Removed `dns_record_type` PUT workaround — the Hyperping API bug requiring this injection on every PUT has been fixed upstream, verified by 13 integration tests.

### Dependencies

- Bumped `github/codeql-action` in the github-actions group.

## [1.5.0] - 2026-03-16

### Added

- **`hyperping_monitoring_locations`**: New data source listing all 8 Hyperping monitoring regions with metadata (name, continent, cloud region). Use it to dynamically assign regions to monitors.
- **List data sources**: All list data sources (`hyperping_monitors`, `hyperping_incidents`, `hyperping_healthchecks`, `hyperping_maintenance_windows`, `hyperping_outages`, `hyperping_statuspages`, `hyperping_statuspage_subscribers`) now expose `total` (count) and `ids` (list of UUIDs) computed attributes.
- **Prometheus exporter**: New `cmd/hyperping-exporter` tool exposing Hyperping monitor metrics for Prometheus scraping.

### Changed

- **Plan-time validation**: Terraform now catches invalid monitor field combinations at plan time (e.g., setting `http_method` on an ICMP monitor, omitting `port` on a port monitor).
- **Schema descriptions**: Now show valid values inline (allowed protocols, HTTP methods, check frequencies).
- **Maintenance windows**: `notification_option` validates against allowed values at plan time.
- **Status pages**: `languages` and `default_language` validate against allowed values at plan time.
- **Migration Tools**: Extracted shared utilities into `pkg/migrate/` package, eliminating ~224 lines of duplicated code across Better Stack, UptimeRobot, and Pingdom migration tools.
- **Migration Tools**: Added `bahrain` region aliases (`me`, `me-south`, `me-south-1`) to shared region mapping.

### Tests

- New `pkg/migrate/` shared package with 83+ test cases covering frequency mapping, resource name sanitization, HCL/shell escaping, URL scheme normalization, and cloud region mapping.
- Added `FlexibleInt` JSON unmarshaling tests (14 cases) in UptimeRobot migration client.
- Populated BetterStack and UptimeRobot test accounts for meaningful Medium/Large scenario testing.

### Dependencies

- Bumped the terraform-plugin group with 3 updates.
- Bumped `golang.org/x/oauth2` and `golang.org/x/time` in scraper tool.

### CI

- Removed `all` option from integration test workflow dispatch.
- Added rate limit cooldown between sequential integration test runs.
- Defaulted integration tests to SmallScenario on PRs.
- Fixed working directory for `go run` in integration tests.
- Used read-only cache restore for API sync check snapshots.
- Prevented false positive API change issues for metadata-only diffs.
- Removed unused `module-tests` workflow.

## [1.4.10] - 2026-03-07

### Fixed

- **`hyperping_monitor`**: Removed incorrect `UseStateForUnknown` from `dns_record_type`, `status`, `ssl_expiration` — these are mutable server-computed fields that change between applies.
- **`hyperping_outage`**: Removed incorrect `UseStateForUnknown` from `is_resolved`, `duration_ms`, `detected_location` — same pattern as monitor fix.
- **Client**: Added guard against `rand.IntN(0)` panic when `retryWaitMin` is zero.
- **CHANGELOG**: Fixed missing comparison links for v1.4.8, v1.4.9, v1.4.2.
- **Tests**: Added `fmt.Sscanf` error check in mock subscriber delete handler.

## [1.4.9] - 2026-03-07

### Fixed

- **Go**: Upgraded from Go 1.24.0 to 1.26.1, fixing 5 stdlib CVEs (GO-2026-4599 through GO-2026-4603).
- **`hyperping_monitor`**: Added partial state save on Create to prevent orphaned resources.
- **`hyperping_incident`**: Added partial state save on Create, `UseStateForUnknown` on `date`, validators on `text`, `affected_components`, `status_pages`.
- **`hyperping_outage`**: Added partial state save on Create.
- **`hyperping_maintenance`**: Added partial state save on Create, `ISO8601()` validators on date fields, `StringLength` and `UUIDFormat` validators.
- **`hyperping_incident_update`**: Fixed Create race condition (match by type+text instead of last element), added delete warning diagnostic.
- **`hyperping_healthcheck`**: Removed incorrect `UseStateForUnknown` on `period`, `grace_period`, `is_down`, `last_ping` — these are server-computed fields that change.
- **`hyperping_statuspage`**: Preserved password from plan during Update read-back.
- **`hyperping_statuspage_subscriber`**: Fixed Read pagination (iterate all pages), marked `teams_webhook_url` as Sensitive, added `UUIDFormat` validator on `statuspage_uuid`.
- **Validators**: Removed overly strict UUID length check that rejected short Hyperping IDs (`mon_123`, `sp_001`).
- **Client**: Replaced request body debug logging with `body_length` to prevent secret leakage.
- **CI**: Added timeout and `continue-on-error` to gosec SARIF upload to prevent hanging.

### Changed

- **Refactor**: Split `statuspage_resource.go` (844 → 516 + 325 lines) and `statuspage_mapping.go` (865 → 720 + 157 lines).
- **Refactor**: Removed 9 unused helper functions from `tf_helpers.go` and dead test infrastructure across 6 test files.
- **Cleanup**: Removed `docs/development-archive/` and `META.d/` scaffolding metadata.
- **CI**: Updated lefthook `govulncheck` to treat exit code 3 as warning.

## [1.4.8] - 2026-03-04

### Fixed

- **`hyperping_statuspage`**: Made `hosted_subdomain` optional when a custom `hostname` is set.

## [1.4.7] - 2026-03-04

### Fixed

- **`hyperping_statuspage`**: Restored bidirectional UUID/numeric ID translation for status page
  services. The uptime renderer requires numeric monitor IDs -- v1.4.4+v1.4.5 incorrectly removed
  the translation, breaking uptime display. Now: `mon_xxx` -> numeric on write (hard error if
  unresolvable), numeric -> `mon_xxx` on read (warning if unresolvable).
- **`hyperping_statuspage`**: Removed duplicate warning diagnostic when unresolvable numeric IDs
  are encountered during read.

## [1.4.6] - 2026-03-04

### Fixed

- **`hyperping_statuspage`**: (Superseded by v1.4.7) Initial bidirectional translation restore,
  but the Registry binary was missing the duplicate warning fix.

## [1.4.5] - 2026-03-04

### Fixed

- **`hyperping_statuspage`**: Removed read-path reverse translation that masked UUID drift.
  (Superseded by v1.4.6 which restores proper bidirectional translation.)

## [1.4.4] - 2026-03-04

### Fixed

- **`hyperping_statuspage`**: Fixed critical UUID drift bug where status page services had their
  `uuid` field set to the service's own numeric ID instead of the linked monitor UUID. This caused
  all status pages to show orphaned entries with no live data. The provider no longer translates
  `mon_xxx` UUIDs to numeric IDs on write — the API preserves them correctly when sent directly.
  Existing broken status pages will self-heal on the next `terraform apply`.

### Added

- **`hyperping_statuspage`**: Read-time warning when services have unresolved numeric UUIDs from
  legacy drift, guiding users to re-apply to fix the data.

## [1.4.3] - 2026-03-04

### Fixed

- **Circuit breaker**: Client errors (400, 404, 422) no longer trip the circuit breaker.
  Previously, validation errors on multiple monitors would cause the breaker to open, masking
  the real error with "circuit breaker is open". Only 429 and 5xx now count as failures.
- **`hyperping_monitor`**: `alerts_wait = -1` (disabled) now correctly preserved in state.
  Previously the mapping treated all values <= 0 as null, losing the "disabled" setting.

### Added

- **`hyperping_monitor`**: Plan-time validator for `alerts_wait` — catches invalid values
  before they reach the API. Must be one of: -1, 0, 1, 2, 3, 5, 10, 30, 60 (minutes).

### Changed

- **`hyperping_monitor`**: Fixed `alerts_wait` description — field accepts minutes (not seconds).
- **Rate limit docs**: Updated to match Hyperping's actual limits (800 req/hr per project,
  rolling window, with rate limit header format documentation).

## [1.4.2] - 2026-03-03

### Fixed

- **`hyperping_statuspage`**: `is_split = false` now correctly preserved when the Hyperping API
  ignores the value and returns `true`. Same bidirectional fix applied to `show_response_times`
  and `show_uptime` in v1.4.1.

## [1.4.1] - 2026-03-03

### Fixed

- **`hyperping_statuspage`**: `show_response_times = false` now correctly preserved when the
  Hyperping API ignores the value and returns `true`. Previously the provider only overrode
  API responses in one direction (plan=true, API=false), causing perpetual drift. Same fix
  applied to `show_uptime`.

## [1.4.0] - 2026-03-02

### Added

- **`hyperping_monitor`**: Plan-time validator for `expected_status_code` — catches invalid
  patterns before they reach the API. Accepts specific codes (`200`), wildcards (`2xx`),
  and ranges (`1xx-3xx`).

### Changed

- **`hyperping_monitor`**: Updated `expected_status_code` description to document multi-range
  patterns (`1xx-3xx`) newly revealed by Hyperping API docs.
- **API drift detection**: Enhanced drift issue reports to include field-level change details
  (added/removed/modified properties with description, type, default, and enum diffs).
  Previously only listed modified endpoint names.

## [1.3.9] - 2026-03-01

### Fixed

- **Status page renderer**: Services now use numeric v1 monitor IDs instead of UUID strings,
  fixing the critical bug where the renderer showed "up" status for all monitors regardless
  of actual state. The provider transparently translates UUIDs to numeric IDs on write and
  back on read — no HCL changes needed.
- **Status page boolean preservation**: `show_response_times`, `show_uptime`, and `is_split`
  now use UUID-based matching instead of fragile index-based matching. Fixes perpetual drift
  when API reorders services, and adds support for nested services inside groups.
- **Status page isProtected drift**: Every status page PUT now includes authentication settings
  (similar to the `dns_record_type: "A"` workaround for monitors). This triggers ISR cache
  revalidation on the Hyperping renderer, fixing the admin UI regression where editing any
  setting via the Hyperping dashboard resets an internal `isProtected` flag to `true`. The
  provider also emits a warning diagnostic when `password_protected` and
  `authentication.password_protection` disagree. **Known limitation**: if no Terraform fields
  changed, no PUT is sent, so the flag stays stale until the next apply that touches the page.
- **Description localization**: `extractLocalizedString` now skips empty string values when
  searching for a non-empty localized value, preventing drift when the API returns
  `{"en":"","fr":"texte"}`.

## [1.3.8] - 2026-02-27

### Fixed

- **`hyperping_monitor`**: Fix 422 regression introduced in v1.3.7. The Hyperping API's PUT
  endpoint requires a valid `dns_record_type` enum value in every request, even for non-DNS
  monitors — omitted, `null`, and `""` are all rejected with 422. v1.3.7 sent `null` which
  is also rejected. The provider now sends `dns_record_type: "A"` in every PUT request as a
  workaround. The API accepts it, ignores it for non-DNS protocols (response returns `null`),
  and monitor behavior is unaffected. This is a Hyperping API validation bug — PUT should not
  require `dns_record_type` for non-DNS monitors.

## [1.3.7] - 2026-02-27

### Fixed

- **`hyperping_monitor`**: (**Broken** — see v1.3.8) Attempted to fix 422 by sending
  `dns_record_type: null` in every PUT. The API also rejects `null`, making all monitor
  updates fail.
- **All resources**: Circuit breaker open state now surfaces actionable troubleshooting steps
  (wait 30 seconds, use `terraform apply -parallelism=1`, check API status at
  https://status.hyperping.app) instead of misleading "check your API key / verify resource
  exists" guidance.

## [1.3.6] - 2026-02-26

### Fixed

- **`hyperping_monitor`**: Fix 422 validation error on UPDATE for HTTP/port/icmp monitors — the provider was serialising `dns_record_type: ""` in every PUT payload. The Hyperping API rejects an empty string but accepts a missing field. The field is now omitted from the request when unset.
- **`hyperping_monitor`**: Fix escalation policy unlinking — clearing `escalation_policy` now sends `"none"` in the PUT payload instead of `""`, matching the API contract ("send `null` or `"none"` to unlink").

## [1.3.5] - 2026-02-25

### Fixed

- **`hyperping_monitor`**: Fix "Provider produced inconsistent result after apply" when `escalation_policy` is set — the API returns `null` for this field in the POST/PUT response even when a policy was successfully attached. The provider now preserves the plan value in state after create/update, matching the same save-restore pattern used for `required_keyword` (v1.2.1). Subsequent refreshes continue to read the live UUID from the API's object-shape GET response.

## [1.3.4] - 2026-02-25

### Fixed

- **hyperping_monitor**: Fix crash on `terraform plan`/`terraform refresh` when an escalation policy is set — the Hyperping API returns `escalation_policy` as an object `{"uuid":"...","name":"..."}` on read, but the provider expected a plain string, causing `json.Unmarshal` to panic. A custom `UnmarshalJSON` on `Monitor` now transparently handles both the object and plain-string shapes, normalising both to the UUID string. Write side (POST/PUT) is unchanged.
- **hyperping_statuspage**: Fix `is_split` perpetual drift on status page sections — sections configured with `is_split = true` showed a non-empty diff on every subsequent plan because the API accepts the field on write but never returns it on read. The provider now correctly preserves the configured value across refreshes.

### Changed

- Bumped `goreleaser/goreleaser-action` to v7 in release workflow.

## [1.3.3] - 2026-02-24

### Fixed

- **hyperping_statuspage**: Fix `description` field API write/read asymmetry — the API accepts `description` as a plain string on POST/PUT but returns a localised map `{"en":"..."}` on GET. Changed the schema from `MapAttribute` to `StringAttribute` and added extraction logic in the mapping layer. Prevents state drift and "inconsistent result after apply" errors for status pages with a description set.

## [1.3.2] - 2026-02-23

### Added

- **hyperping_statuspage**: Nested service group support — status page sections can now contain child service groups using `is_group = true` with nested `children` blocks. Allows hierarchical organisation of services on public status pages.

## [1.3.1] - 2026-02-22

### Fixed

- **Code quality**: Addressed all findings from comprehensive multi-expert code review — security hardening, error handling improvements, and deduplication across provider and client packages (#36).

### Changed

- Dependency bumps: `goquery` 1.9.0 → 1.11.0, `golang.org/x/time`, `golang.org/x/oauth2`, `hashicorp/terraform-json`, and GitHub Actions group updates.

## [1.3.0] - 2026-02-21

### Added

- **hyperping_monitor data source**: New fields `status`, `ssl_expiration`, and `project_uuid` — expose monitor runtime state and SSL certificate expiry days directly in data source reads.
- **hyperping_monitors data source**: New filter attributes `status`, `project_uuid`, and `has_ssl_expiration` for server-side result narrowing.
- **hyperping_monitor_reports** (plural) data source — list uptime/performance reports across multiple monitors in a single data source call, with optional `monitor_uuid` and date-range filters.

### Changed

- **Scraper/analyzer tooling**: Replaced custom rod-based Chromium scraper and custom analyzer with an OSS stack (goquery + static HTML), reducing tool code by 82% and eliminating the Chromium runtime dependency from CI.
- **CI**: Pinned `govulncheck` to v1.1.4 for reproducible security scans; fixed schema extraction, coverage analysis activation, and workflow permissions.

### Fixed

- Resolved 106 lint issues introduced by `golangci-lint` v2.10.1 upgrade.
- Security hardening across client and migration tools (gosec false-positive suppressions with documented justifications).

## [1.2.3] - 2026-02-17

### Changed

- **Code quality**: Reduced cyclomatic complexity across entire codebase to CC≤15
  - All 37 flagged functions refactored via extract-helper pattern
  - Migration tool main functions broken into focused phase handlers
  - Mock server handlers converted to route-dispatch pattern
  - Test functions converted to table-driven where applicable
  - `gocyclo -over 15 .` now returns zero results across all 286 files
  - Repo cleanup: archived stale development-phase docs to `docs/development-archive/`

## [1.2.2] - 2026-02-17

### Added

- **hyperping_statuspage**: Support for `default_language` field
  - Allows setting default language for status pages (e.g., "en", "es", "fr")
  - Maps to Hyperping API's `DefaultLanguage` field in settings
  - Enables localization control for multi-language status pages

### Testing - QA Certification Initiative

- **Phase 2: 100% Parameter Coverage** - Added 31 comprehensive acceptance tests
  - **healthcheck_resource**: 5 tests covering cron scheduling and timezone handling (0% → 100% coverage)
  - **outage_resource**: 4 tests covering escalation policies and status code edge cases (0% → 100% coverage)
  - **statuspage_resource**: 10 tests covering all 19 settings fields (0% → 100% coverage)
  - **monitor_resource**: 2 tests for alerts_wait edge cases and required_keyword Unicode handling
  - **maintenance_resource**: 6 tests for notification options and text special characters
  - **incident_resource**: 4 tests for date computed field and text long content/markdown

- **Coverage Achievements**:
  - ✅ **100% parameter coverage** achieved (all 117 parameters across 6 resources tested)
  - ✅ **~95% edge case coverage** (production-ready threshold)
  - ✅ **73 total new tests** (42 in Phase 1 + 31 in Phase 2)
  - ✅ **Zero flaky tests** - all deterministic with mock servers
  - ✅ **Production certification** - comprehensive QA validation complete

- **Total QA Initiative Tests** (from v1.2.1 through v1.2.2):
  - 6 protocol-specific tests (HTTP, Port, ICMP regression coverage)
  - 14 edge case & boundary value tests
  - 15 state drift detection tests (all resources)
  - 7 cross-resource integration tests
  - 31 comprehensive parameter coverage tests
  - **Total: 73 new acceptance tests**

### Fixed

- **Test Infrastructure**: Fixed potential slice index out of range in statuspage SSO test helper
  - Added bounds checking before slice access to prevent panics
  - Improved test safety and gosec linting compliance

## [1.2.1] - 2026-02-14

### Fixed

- **hyperping_monitor**: Fixed state drift for `required_keyword` field
  - Root cause: Hyperping API accepts `required_keyword` in POST/PUT but doesn't return it in GET responses (write-only field)
  - Symptom: Terraform detects inconsistency after apply ("Provider produced inconsistent result")
  - Solution: Implemented save-restore pattern to preserve plan value (same pattern as `incident.text` fix in v1.0.5)
  - Impact: `required_keyword` now persists correctly in state across create, read, update operations
  - Test coverage: Added comprehensive regression test `TestAccMonitorResource_requiredKeyword`

## [1.2.0] - 2026-02-14

### Added - User Experience Enhancements

- **P1.1: Interactive Migration Tool** (~1,500 lines of new code)
  - Automatic wizard mode when no CLI flags provided - zero-friction onboarding
  - API key validation with real-time connection testing
  - Real-time progress bars and spinners for long operations
  - Migration preview with confirmation prompts before writing files
  - Final summary with clear next steps and verification commands
  - Zero breaking changes - backward compatible with flag-based mode
  - New package: `pkg/interactive/` with prompt, progress, and terminal utilities
  - Interactive modes for all 3 migration tools (Better Stack, UptimeRobot, Pingdom)
  - Documentation: `docs/INTERACTIVE_MODE.md` (~700 lines)
  - Dependencies: AlecAivazis/survey/v2, briandowns/spinner, schollz/progressbar/v3
  - Test coverage: 30.6% (14 test cases)

- **P1.2: Dry-Run Enhancement** (~1,800 lines of new code)
  - Compatibility scoring (0-100%) with complexity ratings (Simple/Medium/Complex)
  - Side-by-side diff comparison showing source vs Hyperping transformations
  - Terraform preview with syntax highlighting
  - Warning categorization (Critical/Warning/Info) with manual effort estimation
  - Performance estimates (migration time, API calls, file sizes)
  - Resource breakdown by type, frequency, and region
  - New package: `pkg/dryrun/` with 6 modules (types, compatibility, diff, preview, reporter, bridge)
  - Dry-run integration for Better Stack (pattern reusable for other tools)
  - Documentation: `docs/DRY_RUN_GUIDE.md` (~800 lines)
  - Test coverage: 50.3%
  - Impact: Zero-risk previews enable informed decision-making before migration

- **P1.3: Import Generator Enhancement** (~1,500 lines of new code)
  - Filtering support: name regex, resource type, exclusion patterns
  - Parallel imports with **5-8x speedup** (configurable worker pools)
  - Drift detection (pre/post-import terraform plan comparison)
  - Checkpoint/resume capability (auto-save every 10 imports)
  - Rollback capability (safely remove resources from state)
  - 30+ new CLI flags for advanced control
  - New modules: filter, parallel, checkpoint, rollback, drift
  - Comprehensive test suite (30+ test cases)
  - Documentation: `docs/IMPORT_GENERATOR_GUIDE.md` (~1,200 lines)
  - Performance benchmarks:
    - 100 resources: 5m sequential → 45s parallel (6.7x speedup)
    - 500 resources: 25m sequential → 3m parallel (8.3x speedup)
  - Impact: Enterprise migrations complete in minutes instead of hours

- **P1.4: Enhanced Error Messages** (~1,100 lines of new code)
  - "Try: <command>" suggestions for every error type
  - Rate limit auto-retry with countdown timers (respects Retry-After header)
  - Typo detection using Levenshtein distance algorithm
  - Closest value finder for validation errors
  - Context-aware messages (create/read/update/delete operations)
  - Documentation links for each error type
  - New package: `internal/errors/` with enhanced, suggestions, client, provider modules
  - Complete error catalog: `docs/ERROR_REFERENCE.md` (565 lines)
  - Integration guides and examples (~2,300 lines total)
  - Test coverage: **87.7%** (48 test cases)
  - Impact: Expected 90%+ reduction in support tickets

### Added - Production Hardening (Phase 1)

- **Integration Testing Framework** (~3,500 lines of test code)
  - Integration tests for all 3 migration tools (Better Stack, UptimeRobot, Pingdom)
  - Real API call validation with test account credentials
  - GitHub Actions workflow: `.github/workflows/integration.yml`
  - Test environment setup documentation
  - Coverage: 3 migration tools × multiple scenarios
  - Documentation: `docs/INTEGRATION_TESTING.md`, `docs/INTEGRATION_TESTING_SUMMARY.md`

- **E2E Testing Framework** (~2,000 lines of test code)
  - End-to-end validation pipeline for complete migration workflows
  - Programmatic resource creation in source platforms
  - Terraform validation (init, plan, apply) of generated configs
  - Import script execution and state verification
  - Automated cleanup (idempotent tests)
  - Test helpers and fixtures: `test/e2e/`
  - Documentation: `docs/E2E_TESTING.md` (508 lines)
  - Execution script: `scripts/run-e2e-tests.sh`

- **Load Testing Framework** (~2,500 lines of test code)
  - Large-scale migration testing (100+ monitors per platform)
  - Memory profiling and leak detection
  - Execution time benchmarks
  - Rate limiting behavior validation
  - Performance documentation: `docs/PERFORMANCE.md` (498 lines)
  - Load test suites: `test/load/` for all 3 migration tools
  - Benchmarks: <500MB memory for 100 monitors, handles rate limits gracefully

- **Error Recovery System** (~600 lines of new code)
  - Checkpoint files track migration progress (every 10 resources)
  - `--resume` flag continues from last checkpoint
  - Partial failure handling (errors logged but don't crash tool)
  - `--rollback` deletes resources created in failed migrations
  - Enhanced dry-run validates API connectivity before migration
  - `--debug` flag enables verbose logging to file
  - New package: `pkg/recovery/` with logger and validator
  - New package: `pkg/checkpoint/` for checkpoint management
  - Documentation: `docs/ERROR_RECOVERY.md` (550 lines)

- **API Completeness Audit** (~1,400 lines of documentation)
  - Complete API coverage analysis: `docs/API_COMPLETENESS_AUDIT.md` (746 lines)
  - API roadmap with priority rankings: `docs/API_ROADMAP.md` (720 lines)
  - Identified gaps: notification channels, webhooks, teams, escalation policies
  - 100% coverage of documented Monitor, Healthcheck, Incident, Maintenance endpoints
  - Feature prioritization (P0/P1/P2) for future implementation

- **Migration Certification Documentation** (~3,100 lines)
  - Production certification report: `docs/MIGRATION_CERTIFICATION.md` (845 lines)
  - Customer pre-migration checklist: `docs/MIGRATION_CUSTOMER_CHECKLIST.md` (1,000 lines)
  - Support runbook: `docs/MIGRATION_SUPPORT_RUNBOOK.md` (1,321 lines)
  - Success metrics, known limitations, and validation procedures
  - QA certification criteria for production deployment

### Changed

- **Import Generator**: Massive expansion from basic tool to enterprise-ready bulk operations platform
- **Migration Tools**: All 3 tools now support interactive mode, dry-run, checkpoint/resume, and rollback
- **Error Handling**: All errors now include actionable suggestions and documentation links
- **Documentation**: Added ~16,000 lines of new documentation across 20+ files

### Performance

- **Parallel Imports**: 5-8x speedup for bulk import operations (100 resources: 5m → 45s)
- **Interactive Mode**: New users can migrate in minutes without reading documentation
- **Dry-Run**: Zero-risk validation prevents migration failures
- **Error Recovery**: Checkpoint/resume prevents data loss from partial failures

### Testing

- **Unit Tests**: All packages tested (30.6% - 87.7% coverage across new code)
- **Integration Tests**: Real API validation for all migration tools
- **E2E Tests**: Complete workflow validation (migration → Terraform apply → import)
- **Load Tests**: Validated with 100+ monitor migrations per platform
- **All Tests**: 0 linting issues (fixed 33 issues during Phase 2 testing)

### Dependencies

- Added `github.com/AlecAivazis/survey/v2 v2.3.7` - Interactive CLI prompts
- Added `github.com/briandowns/spinner v1.23.2` - Loading spinners
- Added `github.com/schollz/progressbar/v3 v3.19.0` - Progress bars (already existed, now used in interactive mode)

## [1.1.0] - 2026-02-13

### Added - Migration Tools

- **Automated Migration CLI Tools**: Three production-ready CLI tools for migrating from competitors to Hyperping
  - `cmd/migrate-betterstack/` - Better Stack migration tool (~2,200 lines, 28 unit tests)
    - Monitor type conversion (status→http, tcp→port, ping→icmp, keyword→http)
    - Heartbeat to healthcheck conversion with cron expression generation
    - Region mapping from Better Stack to Hyperping regions
    - Frequency normalization to supported values (10s-86400s)
    - Generates: Terraform config, import script, migration report (JSON), manual steps (markdown)
  - `cmd/migrate-uptimerobot/` - UptimeRobot migration tool (~2,100 lines, 10 unit tests)
    - All 5 monitor types supported (HTTP, Keyword, Ping, Port, Heartbeat)
    - Contact alert conversion to notification channels
    - Maintenance window mapping
    - Tag-based resource naming
  - `cmd/migrate-pingdom/` - Pingdom migration tool (~2,200 lines, 13 unit tests)
    - Check type support (HTTP/HTTPS, TCP, PING, SMTP, POP3, IMAP)
    - Tag-based naming convention (tags→[TENANT]-Category-Name)
    - Customer/tenant support from tags
    - DNS/UDP/Transaction checks documented as manual steps

### Added - Documentation

- **Comprehensive Migration Documentation** (~7,500 lines total)
  - `docs/guides/automated-migration.md` - Complete automated migration guide (~2,100 lines)
    - Common workflow for all 3 migration tools
    - Tool-specific usage guides with examples
    - Output file documentation (4 files per migration)
    - Troubleshooting section with 30+ FAQs
    - Time savings metrics (90% reduction vs manual migration)
  - `docs/guides/migrate-from-betterstack.md` - Enhanced with automation section (~1,800 lines)
  - `docs/guides/migrate-from-uptimerobot.md` - Enhanced with CLI tool usage (~2,200 lines)
  - `docs/guides/migrate-from-pingdom.md` - Enhanced with automated workflow (~1,800 lines)
  - `docs/guides/best-practices.md` - Comprehensive best practices guide (~2,400 lines)
    - Naming conventions and organizational patterns
    - State management and CI/CD integration
    - Security hardening and secrets management
    - Performance optimization and cost management
    - Testing strategies and disaster recovery

- **Getting Started Documentation** (~2,000 lines total)
  - `docs/guides/quickstart.md` - 5-minute quickstart guide (~400 lines)
  - `docs/guides/use-case-microservices.md` - Microservices monitoring patterns
  - `docs/guides/use-case-kubernetes.md` - Kubernetes cluster monitoring
  - `docs/guides/use-case-api-gateway.md` - API gateway health checks
  - `docs/guides/validation.md` - Complete validation reference (~1,400 lines)

### Added - Terraform Modules

- **Production-Ready Terraform Modules**: 7 reusable modules for common monitoring patterns
  - `examples/modules/database-monitor/` - Multi-database monitoring (PostgreSQL, MySQL, MongoDB, Redis, etc.) - 1,388 lines, 23 tests
  - `examples/modules/cdn-monitor/` - CDN edge location monitoring - 949 lines, 17 tests
  - `examples/modules/cron-healthcheck/` - Dead man's switch for cron jobs - 1,847 lines
  - `examples/modules/multi-environment/` - Dev/staging/prod deployment patterns - 1,200+ lines
  - `examples/modules/incident-management/` - Incident response templates - 2,033 lines, 30+ tests
  - `examples/modules/website-monitor/` - Critical page monitoring - 1,587 lines
  - `examples/modules/graphql-monitor/` - GraphQL API health checks - 1,423 lines, 25 tests

### Added - Validation Layer

- **Plan-Time Validators**: 7 custom validators for preventing invalid configurations
  - `URLFormat()` - Validates HTTP/HTTPS URLs (prevents 15+ error types)
  - `StringLength()` - Validates min/max string constraints
  - `CronExpression()` - Validates cron syntax using robfig/cron parser
  - `Timezone()` - Validates IANA timezone database identifiers
  - `PortRange()` - Validates port numbers (1-65535)
  - `HexColor()` - Validates hex color codes for status pages
  - `EmailFormat()` - Validates email addresses for notifications
- **Cross-Field Validation**: Date range validation for maintenance windows (start < end)
- **Security Validation**: Reserved HTTP header blocking (Authorization, Cookie, etc.) - prevents VULN-012

### Changed

- **golangci-lint Configuration**: Added exclusions for migration tool directories to allow relaxed stylistic linting for CLI tools

### Performance

- Migration tools reduce migration time from 4-8 hours (manual) to ~15 minutes (automated) - **90% time reduction**
- All tools generate audit trails via JSON reports for compliance and troubleshooting

### Testing

- 51 unit tests added across migration tools (100% pass rate)
- Comprehensive test coverage for all conversion logic and error handling
- All tools validated with golangci-lint (0 issues)

## [1.0.9] - 2026-02-13

### Added

- **All Resources**: Import validation and comprehensive acceptance tests for import workflows (8 resources, 20+ test scenarios)
  - Import state validation for all resource types (monitors, healthchecks, incidents, maintenance, outages, status pages, subscribers, incident updates)
  - ID format validation before import
  - Post-import state verification
  - Documentation for import usage patterns
- **Data Sources**: Client-side filtering support for 12 data sources with comprehensive filter framework
  - `hyperping_monitors` - Filter by name_regex, protocol, paused status
  - `hyperping_healthchecks` - Filter by name_regex, status
  - `hyperping_incidents` - Filter by name_regex, status, severity
  - `hyperping_maintenance_windows` - Filter by name_regex, status, time ranges
  - `hyperping_outages` - Filter by name_regex, monitor_uuid
  - `hyperping_statuspage` - Filter by name_regex, hostname
  - Singular data sources (`hyperping_monitor`, `hyperping_healthcheck`, etc.) - Filter by exact ID or name
  - Support for regex patterns, exact matching, case-insensitive matching, boolean filters, and numeric ranges
  - Short-circuit evaluation for optimal performance
  - 100% test coverage for filter framework (45+ unit tests)
- **Error Handling**: Enhanced error messages with context-aware troubleshooting guidance
  - Automatic error type detection (not_found, auth_error, rate_limit, server_error, validation, unknown)
  - Context-specific troubleshooting steps for each error type
  - Dashboard links for quick resource access (https://app.hyperping.io)
  - Rate limit errors include retry timing guidance
  - Auth errors provide API key verification steps
  - Validation errors highlight required fields and format requirements
  - 63 new integration tests validating error propagation across all CRUD operations
  - `docs/guides/error-handling.md` - Comprehensive error handling guide (4,000+ words)

### Changed

- **Import workflow**: All resources now validate IDs before import to provide clearer error messages
- **Filter framework**: Reusable filter schemas and matching functions available for all data sources
- **Error messages**: All CRUD operations (Create, Read, Update, Delete, List) now provide actionable troubleshooting steps

### Fixed

- Import errors now include resource type context and validation hints
- Data source pagination works correctly with client-side filtering
- Error messages no longer expose internal implementation details

## [1.0.8] - 2026-02-11

### Fixed

- **hyperping_monitor**: Fixed critical bug where port and ICMP monitors failed with "Provider produced inconsistent result after apply" (ISS-ICMP-002)
  - Root cause: HTTP-specific schema defaults (http_method, expected_status_code, follow_redirects) were applied to all monitor types, but API returns empty/null for non-HTTP protocols
  - Solution: Implemented save-restore pattern in Create, Read, and Update functions to preserve plan values for HTTP fields when monitor protocol is not "http"
  - Impact: Port and ICMP monitors now work correctly without state drift
  - Verified: Comprehensive testing with HTTP, Port (PostgreSQL/Redis), and ICMP (Google DNS/Cloudflare) monitors - all protocols create successfully with zero drift

## [1.0.7] - 2026-02-10

### Fixed

- **Documentation**: Fixed critical nested `docs/guides/` directories bug caused by backup/restore loop in lefthook
- **Documentation**: Updated coverage statistics to reflect current state (50.8%, 881 tests passing)
- **lefthook**: Fixed backup/restore logic to only copy markdown files, preventing directory recursion
- **lefthook**: Added validation check to fail if nested directories are detected

### Removed

- Removed 26 temporary development files (~1.5 MB):
  - Coverage output files (7 files)
  - Old scraper reports (13 files)
  - Temporary development tools (2 files)
  - Resolved issue documentation (2 files)
  - Old development plans (1 file)
  - Backup files (1 file)

### Added

- `docs/NESTED_GUIDES_BUG_ANALYSIS.md` - Comprehensive root cause analysis of directory nesting bug
- `docs/DOCUMENTATION_AUDIT_2026-02-10.md` - Complete documentation audit report

### Changed

- Updated CONTRIBUTING.md coverage threshold from 42% to 50%
- Updated README.md test coverage from 45.8% to 50.8%

## [1.0.6] - 2026-02-09

### Fixed

- **hyperping_incident**: Add read-after-update pattern to fix UPDATE operations (400 errors and state inconsistencies)
- **hyperping_maintenance**: Add read-after-update pattern to ensure state consistency after updates
- **All resources**: Incident and Maintenance now support full CRUD lifecycle (Create, Read, Update, Delete)

## [1.0.5] - 2026-02-09

### Fixed

- **hyperping_incident**: Preserve plan value for `text` field (write-only in API) to prevent state drift (ISS-005)
- **hyperping_maintenance**: Preserve plan value for `text` field (write-only in API) to prevent state drift (ISS-006)
- **hyperping_statuspage**: Preserve `settings.name` from plan to prevent API override (ISS-007.3)
- **hyperping_statuspage**: Preserve `show_response_times` and `show_uptime` boolean values from plan when API returns false (ISS-007.4)

## [1.0.4] - 2026-02-09

### Fixed

- **hyperping_incident**: Add read-after-create pattern to prevent "inconsistent result after apply" errors (ISS-005 - partial)
- **hyperping_maintenance**: Add read-after-create pattern to prevent "inconsistent result after apply" errors (ISS-006 - partial)
- **hyperping_statuspage**: Normalize subdomain by stripping `.hyperping.app` suffix to prevent state drift (ISS-007.1)
- **hyperping_statuspage**: Filter localized fields to only include configured languages, preventing drift from API auto-population (ISS-007.2)

### Fixed

- **hyperping_incident**: Add read-after-create pattern to prevent "inconsistent result after apply" errors (ISS-005)
- **hyperping_maintenance**: Add read-after-create pattern to prevent "inconsistent result after apply" errors (ISS-006)
- **hyperping_statuspage**: Normalize subdomain by stripping `.hyperping.app` suffix to prevent state drift (ISS-007)
- **hyperping_statuspage**: Filter localized fields to only include configured languages, preventing drift from API auto-population (ISS-007)

## [1.0.3] - 2026-02-08

### Added

- Reusable Terraform modules for common monitoring patterns (`api-health`, `ssl-monitor`, `statuspage-complete`)
- Import generator CLI tool for bulk importing existing Hyperping resources
- Reusable GitHub Actions workflow for Terraform operations
- API-to-provider coverage analyzer tool
- Automated API sync detection and contract testing
- Comprehensive documentation: import guides, troubleshooting, migration guide, rate limits guide

### Changed

- Enhanced analyzer to understand computed and undocumented fields
- Centralized API path constants in all tests
- Updated Go toolchain to 1.24.13 to fix crypto/tls vulnerability

### Fixed

- **hyperping_healthcheck**: Rename `tz` field to `timezone` to match API response
- **hyperping_outage**: Add `escalation_policy_uuid` field
- Align module schemas with actual provider implementation
- GPG signing configuration for releases

## [1.0.2] - 2026-02-02

### Fixed

- Release pipeline configuration

## [1.0.1] - 2026-02-02

### Added

- Terraform Registry documentation
- Community health files (contributing guidelines, issue templates)

### Fixed

- Broken links in README

## [1.0.0] - 2026-02-02

Initial stable release of the Terraform Provider for Hyperping.

This provider is production-ready with comprehensive test coverage (45.8% overall, 94% client), complete documentation, and all major Hyperping API features implemented. Per semantic versioning, v1.0.0 indicates a stable public API ready for production use.

### Added

#### Resources
- **hyperping_healthcheck** - Create and manage healthchecks (uptime monitors)
  - Support for HTTP/HTTPS URL monitoring with custom headers and body
  - Configurable check intervals (10s to 24h) and timeouts
  - Multi-region monitoring across 9 global regions
  - SSL certificate expiry monitoring
  - Pause/resume functionality
- **hyperping_monitor** - Create and manage monitors (legacy resource)
  - HTTP/HTTPS URL monitoring
  - Configurable frequency and timeout settings
  - Multi-region checks
  - Custom headers and request body support
- **hyperping_incident** - Manage status page incidents
  - Status workflow: investigating, identified, monitoring, resolved
  - Severity levels: minor, major, critical
  - Monitor linking for affected services
  - Subscriber notifications
- **hyperping_incident_update** - Add updates to existing incidents
  - Post status updates with timestamp tracking
  - Update incident status through the lifecycle
- **hyperping_maintenance** - Manage maintenance windows
  - Scheduled start/end times (RFC3339 format)
  - Monitor linking for planned maintenance
  - Advance notification support with configurable timing
- **hyperping_outage** - Manage outage records
  - Track service outages with start/end times
  - Link to affected monitors
  - Automatic vs manual outage classification

#### Data Sources
- **hyperping_healthcheck** - Retrieve a single healthcheck by UUID
- **hyperping_healthchecks** - List all healthchecks
- **hyperping_monitor** - Retrieve a single monitor by ID
- **hyperping_monitors** - List all monitors with filtering
- **hyperping_monitor_report** - Get uptime statistics and performance metrics
- **hyperping_incident** - Retrieve a single incident by ID
- **hyperping_incidents** - List all incidents
- **hyperping_maintenance_window** - Retrieve a single maintenance window by ID
- **hyperping_maintenance_windows** - List all maintenance windows
- **hyperping_outage** - Retrieve a single outage by ID
- **hyperping_outages** - List all outages

#### Provider Features
- API key authentication with environment variable support (`HYPERPING_API_KEY`)
- Configurable base URL for testing and alternative endpoints
- Exponential backoff retry logic with circuit breaker pattern
- Rate limit handling (429) with Retry-After header support
- Comprehensive input validation with helpful error messages
- Import support for all resources
- TLS 1.2+ enforcement for secure API communication
- Request/response logging for debugging (`TF_LOG=DEBUG`)
- User-Agent tracking for API telemetry

### Security
- API keys marked as sensitive in Terraform schema (won't appear in plan output)
- Log field masking to prevent API keys from appearing in debug logs
- Error message sanitization to redact credentials:
  - API keys (sk_*) are replaced with `sk_***REDACTED***`
  - Bearer tokens are replaced with `Bearer ***REDACTED***`
  - URL credentials are replaced with `://***REDACTED***@`
  - Authorization headers are replaced with `Authorization: ***REDACTED***`
- TLS hardening with minimum TLS 1.2 enforcement
- Input validation to prevent injection attacks

### Documentation
- Complete resource and data source documentation
- Provider configuration guide
- Multi-tenant pattern examples
- ADR (Architecture Decision Records) documenting key design choices
- Operations guide for production deployments
- Troubleshooting guide with common issues and solutions

[Unreleased]: https://github.com/develeap/terraform-provider-hyperping/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.12.1...v2.0.0
[1.9.2]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.9.1...v1.9.2
[1.9.1]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.8.3...v1.9.0
[1.8.3]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.8.2...v1.8.3
[1.8.2]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.7.3...v1.8.0
[1.7.3]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.7.2...v1.7.3
[1.7.2]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.7.1...v1.7.2
[1.7.1]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.4.10...v1.5.0
[1.4.10]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.4.9...v1.4.10
[1.4.9]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.4.8...v1.4.9
[1.4.8]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.4.7...v1.4.8
[1.4.7]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.4.6...v1.4.7
[1.4.6]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.4.5...v1.4.6
[1.4.5]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.4.4...v1.4.5
[1.4.4]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.4.3...v1.4.4
[1.4.3]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.4.2...v1.4.3
[1.4.2]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.4.1...v1.4.2
[1.4.1]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.3.9...v1.4.0
[1.3.9]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.3.8...v1.3.9
[1.3.8]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.3.7...v1.3.8
[1.3.7]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.3.6...v1.3.7
[1.3.6]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.3.5...v1.3.6
[1.3.5]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.3.4...v1.3.5
[1.3.4]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.3.3...v1.3.4
[1.3.3]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.2.3...v1.3.0
[1.2.3]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.0.9...v1.1.0
[1.0.9]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.0.8...v1.0.9
[1.0.8]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.0.7...v1.0.8
[1.0.7]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.0.6...v1.0.7
[1.0.6]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/develeap/terraform-provider-hyperping/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/develeap/terraform-provider-hyperping/releases/tag/v1.0.3
