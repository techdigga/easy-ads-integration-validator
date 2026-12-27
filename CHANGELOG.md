# Changelog

## 1.5.2

- MAX ad-unit findings now show relevant SDK calls and local configuration before unrelated dependency files. Compact reports prioritize distinct ad formats and platform settings.
- MAX, LevelPlay and CloudX resolver checks now retain separate settings and source locations when Unity EDM and Google EDM4U agree. Conflicting settings show the recognized values and their locations.
- CloudX reports Android and iOS resolver conflicts together and counts references omitted from compact reports. Use `--report-detail full` to inspect all recorded locations.
- SDK minimums, validation policies, CLI commands, the four read-only MCP tools and report schema 1.0 are unchanged.

## 1.5.1

- Added compatibility checks for MAX Unity 8.7.1 and 9.7.1. The validator distinguishes the paired CocoaPods and Swift declarations in 8.7.1 from the Swift-only iOS core in 9.7.1.
- Added LevelPlay Unity 9.7.0 and 9.7.1 checks for iOS Swift linker settings and Android dependency overrides when the relevant native SDK evidence is present.
- Added CloudX Unity 4.13.1, 4.14.0, 4.14.1 and 4.14.2 support, including the switch to Swift Package Manager on iOS and matching Android x86_64 add-ons to the native core.
- Added optional Helix adapter detection on MAX and LevelPlay (Android and iOS). LevelPlay's Voodoo adapter appears as Helix, not a second network.
- Restricted MAX Adjoe Ads detection to the Android adapter. Explicit iOS beta pods previously shown in the matrix now require manual review.
- Distinguish Unity EDM from Google EDM4U and flag conflicting resolver settings. Declared dependencies and committed resolution records remain separate.
- Updated NuGet installation and support guides. SDK minimums, ad formats, CLI commands, the four read-only MCP tools and report schema 1.0 are unchanged.

## 1.5.0

### More Accurate Unity Audits

- MAX checks distinguish SDK calls from similarly named game methods. Ad-unit checks follow supported local assignments, configuration values and helpers.
- Improved tracing of initialization, readiness, callbacks, retries and reloads through wrappers, event listeners and scheduled calls. Unresolved paths still need review.
- MAX recognizes versioned EDM installation manifests without mistaking resolved adapter versions for the resolver version.
- Consent and age checks use attributable calls. ATT and debug checks distinguish excluded branches from runtime gates and unresolved references.
- Revenue checks bind Firebase, AppsFlyer and Adjust fields to individual submissions. MAX revenue precision is optional and cannot replace the amount.
- Reduced misleading analytics SDK matches in MAX and LevelPlay. Compact reports deduplicate evidence and prioritize trace endpoints. MCP role queries flag evidence omitted from the saved report.

### Distribution

- Updated JSON dependencies for the MCP server. Use a serviced .NET 10 runtime (10.0.16 or later in the 10.0 line). NuGet tools remain compatible with .NET 8 and 9, but Microsoft no longer supports those runtimes.
- CLI commands, the four read-only MCP tools, report schema 1.0, mediation SDK baselines and supported ad formats are unchanged.

This release was checked against a representative MAX game and static fixtures.
LevelPlay and CloudX coverage is fixture-based. Static evidence does not verify
generated builds, runtime execution, analytics delivery or legal compliance.

## 1.4.0

### AI-Assisted Review

- Added bounded MCP summary pages: three finding references by default, optional `limit` (1-20), `offset`, and `includeNextActions`. Totals, trust, limitations, and partial-scan status remain visible; follow `page.nextOffset` to retrieve further references.
- Narrowed `get_rule_docs` to the selected rule and relevant context. Existing calls remain accepted, but consumers must no longer assume summary references contain every finding. Older servers retain their previous behavior; inspect the advertised tool schema.
- Improved finding recommendations and official documentation links across MAX, LevelPlay, and CloudX, with specific callback, readiness, retry, privacy, and revenue guidance. Action previews use redacted remediation text; redaction remains heuristic, so review reports before sharing them.

### Usability And Maintenance

- Added a runtime-owned SDK compatibility catalog and synchronized public compatibility tables. Policy floors and explicitly reviewed wrapper versions remain distinct; no additional SDK compatibility is claimed by this release.
- Simplified CLI/MCP installation and the install-to-rescan walkthrough, with balanced navigation for all three mediation profiles.
- Reduced CloudX source-read scratch-buffer allocations through pass-local reuse without skipping source evidence. Synthetic measurements showed lower allocation, not an established scan-speed improvement.
- Strengthened release metadata checks, release-note drafting, and provenance-checked documentation-only artifact refresh.

CLI commands, the four read-only MCP tools, report schema 1.0, .NET 8/9/10 targets,
and existing SDK minimums remain unchanged. No new ad formats or automatic fixes
are included. More specific guidance can increase saved report sizes; smaller
MCP previews are not a guarantee of billed-token savings. Validation remains
static and read-only, without runtime, dashboard, generated-build or legal
compliance certification. No representative LevelPlay or CloudX game acceptance
or live Codex/Claude client acceptance was available for this release cycle;
coverage uses existing static fixtures. Release availability is announced on
[GitHub Releases](https://github.com/techdigga/easy-ads-integration-validator/releases).

## 1.3.0

### SDK Compatibility

- Added reviewed MAX Unity 8.7.0 compatibility, including direct/committed UPM version evidence, platform-specific native declarations, and separate CocoaPods/Swift dependency evidence. MAX 8.6.0 remains the policy minimum.
- Added version-aware LevelPlay Unity 9.5.0/9.6.0 privacy and per-ad impression-revenue guidance while retaining 9.0.0+ support and legacy API paths. Native Android 9.8.0 and optional Ad Quality guidance apply only when their own evidence establishes applicability.
- Added reviewed CloudX Unity 4.12.0/4.13.0 compatibility alongside 4.10.0, including matching iOS build-hook evidence, adapter/native dependency requirements, and bounded initialization/readiness/recovery guidance. Expired-ad replacement is not treated as proof of failure recovery.
- Kept wrapper versions, declared native dependencies, and committed resolution evidence separate. Missing, conflicting or unreviewed versions do not inherit unproven newer SDK behavior.

### Reports And Maintenance

- Verified matching CLI/MCP findings and matrices across all three baseline profile fixtures and updated compatibility documentation.
- Clarified low-context agent usage: start with scan counts, request filtered summaries and selected findings, and distinguish report-size estimates from actual model token usage.
- Aligned runtime dependency selections with the advertised .NET 8, .NET 9 and .NET 10 tool targets. CLI/MCP commands, the four read-only tools and report schema 1.0 remain unchanged.

The SDK minimums remain MAX 8.6.0, LevelPlay 9.0.0 and CloudX 4.10.0. This refresh
does not add scene/prefab inspection, app-open ads or other ad formats. New-version
coverage uses static fixtures; no representative LevelPlay or CloudX game was
available, and the available MAX game used an older SDK. Static checks do not
certify generated builds, ad serving, analytics delivery or legal compliance.
Release availability is announced on [GitHub Releases](https://github.com/techdigga/easy-ads-integration-validator/releases).

## 1.2.0

- Added an opt-in CloudX Unity profile with 52 static checks for the reviewed 4.10.0 wrapper. Select it with `easy-ads-validator scan <PROJECT_ROOT> --mediation cloudx --profile cloudx-unity`. MAX remains the default and LevelPlay SDK 9+ remains available.
- Inspect SDK and platform setup, adapter declarations and resolution evidence, ad units, initialization, consent, callbacks, load recovery, revenue wiring and production diagnostics for standalone interstitial, rewarded, banner and MREC ads.
- The optional MCP server supports the same CloudX profile and per-rule documentation. The four read-only tools and report schema 1.0 are unchanged.
- CloudX acceptance used the official demo with the pinned package and synthetic fixtures, not a representative production game. Newer wrappers need compatibility review. Advanced loading modes have limited coverage; app-open lifecycle validation, dashboard settings and runtime delivery are outside scope.

## 1.1.0

Release notes for Easy Ads Integration Validator 1.1.0. Availability is announced
on [GitHub Releases](https://github.com/techdigga/easy-ads-integration-validator/releases).

### Validation Accuracy

- Improved Android permission provenance for MAX and LevelPlay with committed Android library manifests and bounded Unity build-hook/helper evidence. Merge directives, conditional import settings, and unresolved mutations remain review items; dependency archives and generated manifests are not treated as inspected evidence.
- Tightened MAX and LevelPlay recovery/readiness provenance: unrelated method names no longer establish SDK behavior, bounded helper/event/scheduled load paths carry relevant evidence, and unresolved state signals stay advisory. Readiness checks match the ad ID or typed ad object and simple wrapper return paths.
- Improved MAX and LevelPlay initialization callback ordering through bounded synchronous helpers, requiring coverage for each initialization site while preserving visible late-subscription failures and warnings for unresolved paths.
- Narrowed MAX code-based ad-unit evidence to consumed SDK arguments, preventing unrelated format labels from causing failures; unresolved arguments remain manual-review warnings.
- Corrected LevelPlay local-constant ad-unit detection so unrelated initialization calls and format labels do not create dynamic-value warnings. Consumed invalid IDs still fail; uncertain writes remain advisory.
- Improved LevelPlay SDK 9+ adapter compatibility evidence and added a code-managed regression fixture for app keys, manifest modifications, and local ad-unit fallbacks.

### Reports And AI Workflows

- Added structured, advisory next actions and explicit trust-boundary metadata for AI consumers. Project content remains untrusted and no fixes are executed.
- Added accepted-input byte counts to reports and bounded final performance summaries to MCP responses, with distinct partial-report completion messages.
- Added opt-in phase progress from the CLI to MCP, with sampled elapsed-time notifications and bounded counters. Older CLIs retain elapsed-only notifications.
- Added topic-specific official documentation links for all 40 LevelPlay rules.

### Maintenance

- Scoped routine CI to lightweight, change-aware checks; full verification remains a release-candidate gate.
- Updated CLI test parallelization configuration for the current xUnit dependency.

These changes do not imply that all existing project warnings disappear.
Complex control flow, dynamic configuration, and uninspected dependency archives
can still require manual review. Validation remains static and read-only; it does
not prove generated-build behavior, ad serving, analytics delivery, or legal compliance.

LevelPlay changes have sanitized fixture coverage; no representative real-game
LevelPlay acceptance scan was available for this release candidate.

## 1.0.0

Stable public release of Easy Ads Integration Validator.

- Validated CLI and MCP .NET tools for .NET 8, .NET 9, and .NET 10.
- Added self-contained macOS ARM64, macOS x64, and Windows x64 archives with SHA-256 checksums.
- Documented manual GitHub Releases, NuGet Trusted Publishing, and bounded artifact verification.

This release is static analysis only. It does not verify dashboard setup, runtime ad serving, device logs, build output, or legal compliance.

## 0.1.0-beta.11

Eleventh public beta for Easy Ads Integration Validator.

- Added bounded MCP report context metadata with report detail, byte size, approximate token count, visible evidence counts, and omitted evidence counts.
- Added semantic evidence-role filtering for targeted MCP finding retrieval across `entry`, `hop`, `terminal`, and `context` evidence.
- Updated agent contracts and MCP usage documentation for compact-first, token-aware Codex, Claude, and compatible workflows.

This beta is static analysis only. It does not verify dashboard setup, runtime ad serving, device logs, build output, or legal compliance.

## 0.1.0-beta.10

Tenth public beta for Easy Ads Integration Validator.

- Improved LevelPlay SDK 9+ direct-import recognition for current Unity package layouts, including `Unity.LevelPlay` assembly definitions and mediated-network settings assets.
- Added LevelPlay SDK version evidence from source constants such as `Constants.cs` when package metadata is unavailable.
- Reduced false installation failures for current LevelPlay projects while preserving static-only validation and the existing MAX profile.

This beta is static analysis only. It does not verify dashboard setup, runtime ad serving, device logs, build output, or legal compliance.

## 0.1.0-beta.9

Ninth public beta for Easy Ads Integration Validator.

- Added the Unity LevelPlay mediation profile for SDK `9.0.0+`, with LP001-LP040 coverage across installation, settings, platform configuration, credentials, ad units, initialization, consent, callbacks, loading, revenue, analytics, adapter dependencies, and production safety.
- Added LevelPlay API-aware static evidence and an adapter/network matrix that reports committed dependency and platform evidence without claiming Unity or native build resolution.
- Added profile-aware MCP rule documentation so Codex, Claude, and compatible clients can request the matching MAX or LevelPlay remediation guidance.
- Preserved MAX as the default profile and retained the deterministic, read-only, static-analysis boundary.

This beta does not verify dashboard setup, runtime ad serving, device logs, generated build output, or legal compliance.

## 0.1.0-beta.8

Eighth public beta for Easy Ads Integration Validator.

- Added minified compact JSON output for lower agent and CI context usage without changing the report schema.
- Added bounded MCP finding retrieval with entry/terminal evidence preservation and explicit full-evidence expansion.
- Documented the stable compact report and MCP retrieval contract for Codex, Claude, and compatible clients.
- Hardened release validation for compact JSON and retained reproducible multi-target package and artifact checks.

This beta is static analysis only. It does not verify dashboard setup, runtime ad serving, device logs, build output, or legal compliance.

## 0.1.0-beta.7

Seventh public beta for Easy Ads Integration Validator.

- Applied the finalized MAX rule hardening across SDK setup, platform settings, keys, ad units, initialization, consent, network dependencies, callbacks, loading, revenue, and production safety.
- Improved API-aware static evidence for Unity MAX integrations, including package references, mediated dependency resolution, and callback behavior.
- Kept critical findings prioritized and retained compact, agent-friendly reports for CLI and coding-agent workflows.

This beta is static analysis only. It does not verify dashboard setup, runtime ad serving, device logs, build output, or legal compliance.

## 0.1.0-beta.6

Sixth public beta for Easy Ads Integration Validator.

- Hardened public release artifact validation and release tag guidance.
- Improved MAX SDK package reference coverage.
- Added adapter version visibility to the ad network matrix.
- Polished Markdown reports for faster human triage.
- Updated Codex and Claude agent workflow guidance.

This beta is static analysis only. It does not verify dashboard setup, runtime ad serving, device logs, build output, or legal compliance.

## 0.1.0-beta.5

Fifth public beta for Easy Ads Integration Validator.

- Added interactive Markdown terminal progress for scan steps.
- Added an interactive destination prompt for terminal or file report output when running in a real terminal.
- Added generated report path output and OS-specific open hints for file reports.
- Kept JSON output, redirected output, and CI environments prompt-free for automation and agent usage.

This beta is static analysis only. It does not verify dashboard setup, runtime ad serving, device logs, build output, or legal compliance.

## 0.1.0-beta.4

Fourth public beta for Easy Ads Integration Validator.

- Added multi-target NuGet global tool support for `net8.0` and `net9.0`.
- Updated package validation to inspect both target-framework assets.
- Updated public install docs and examples for `0.1.0-beta.4`.

This beta is static analysis only. It does not verify dashboard setup, runtime ad serving, device logs, build output, or legal compliance.

## 0.1.0-beta.3

Third public beta for Easy Ads Integration Validator.

- Retargeted the CLI package to .NET 9 so it runs with the current installed maintainer SDK/runtime.
- Updated release workflow defaults, local release scripts, public install docs, and examples for `0.1.0-beta.3`.

This beta is static analysis only. It does not verify dashboard setup, runtime ad serving, device logs, build output, or legal compliance.

## 0.1.0-beta.2

Second public beta for Easy Ads Integration Validator.

- Added the MAX ad network matrix report for policy-required and detected mediated networks.
- Added AppLovin adapter-aware dependency evidence matching to reduce third-party SDK false positives.
- Added compact report and JSON evidence summaries for matrix rows.
- Added diagnostics for skipped matrix evidence inputs.
- Improved MAX SDK version, consent, iOS, Android, revenue, callback, and report-priority behavior during dogfood hardening.

This beta is static analysis only. It does not verify dashboard setup, runtime ad serving, device logs, build output, or legal compliance.

## 0.1.0-beta.1

Initial public beta release candidate for Easy Ads Integration Validator.

- Added Unity AppLovin MAX static audit profile.
- Added Markdown and JSON report output.
- Added compact, standard, full, and summary-only report modes.
- Added local JSON policy overrides.
- Added MAX SDK API-reference based checks for callbacks, loading, revenue, and production safety.
- Added NuGet tool packaging for `EasyAdsIntegrationValidator`.
- Added public command name `easy-ads-validator`.

This beta is static analysis only. It does not verify dashboard setup, runtime ad serving, device logs, build output, or legal compliance.
