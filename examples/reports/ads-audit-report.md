# Easy Ads Integration Validator Report

Profile: `max-unity`
Project: `valid-max-basic`

## Readiness

Failure threshold (--fail-on `fail`): `PASS`
Score: `96/100` Grade: `A`
Strong shape. Keep an eye on manual-review and unknown items before release.
Focus first on Critical and High Fail findings. Warn and Unknown items are static-analysis review prompts, not runtime proof.

- Pass: 34
- Fail: 0
- Warn: 9
- Unknown: 4
- Internal warnings: 0
- Partial: False
- 🔴 Critical issues: 0
- 🟠 High issues: 2
- Needs Review: 1
- ❔ Unknown / static limits: 4

Category progress:
- Sdk Import: 4/5 pass (80%)
- Platform Settings: 4/6 pass (66%)
- Initialization: 7/8 pass (87%)
- Consent: 5/6 pass (83%)
- Dependencies: 4/5 pass (80%)
- Callbacks: 4/5 pass (80%)
- Loading: 2/5 pass (40%)
- Revenue: 2/4 pass (50%)
- Production Safety: 2/3 pass (66%)

## Performance

- Total duration: `274 ms`
- Claimed files: `8`
- Claimed file bytes: `4209`
- Skipped paths: `0`
- Diagnostics: `0`
- Partial: `False`
- Phase durations:
  - project: `0 ms`
  - profile: `0 ms`
  - policy: `9 ms`
  - unity: `35 ms`
  - index: `91 ms`
  - evidence: `27 ms`
  - rules: `109 ms`
  - report: `0 ms`

## Ad Network Matrix

Mediation: `max-unity`

| Network | Installed | Android | iOS | Resolution |
| --- | --- | --- | --- | --- |
| Google AdMob | yes | 23.6.0.0 | unknown | needs iOS evidence |
| Meta | yes | 6.18.0.1 | unknown | needs iOS evidence |
| Mintegral | yes | 16.8.71.0 | unknown | needs iOS evidence |
| Pangle | yes | 6.1.0.0 | unknown | needs iOS evidence |
| Unity Ads | yes | 4.13.0.0 | unknown | needs iOS evidence |
| ironSource | yes | 8.4.0.0 | unknown | needs iOS evidence |

## Scan Metadata

- Tool: `easy-ads-validator`
- Version: `1.5.0`
- Schema: `1.0`
- Started at: `2026-12-18T11:20:22.9428270+00:00`
- Project root: `sample-unity-project`
- Unity project: `True`
- Include passes: `False`
- Fail on: `fail`

## Displayed Counts By Severity

- Info: 0
- Low: 5
- Medium: 6
- High: 2
- Critical: 0

## Displayed Counts By Status

- Pass: 0
- Fail: 0
- Warn: 9
- Unknown: 4
- InternalWarn: 0

## Manual Review 🟠 - Needs Review

### MAX051: Native dependencies are present for required networks

Status: ⚠️ `Warn` Severity: 🟠 `High` Confidence: `Medium`

Category: `Dependencies`

Native dependency evidence needs review; resolution evidence needs review for: Google AdMob, Meta, Mintegral, Pangle, Unity Ads, ironSource.

Evidence:
- `Packages/com.applovin.mediation.ads/Mediation/Google/Editor/GoogleDependencies.xml:3`
- `ProjectSettings/AndroidResolverDependencies.xml:3`
- `Packages/com.applovin.mediation.ads/Mediation/Facebook/Editor/FacebookDependencies.xml:3`
- 9 more evidence item(s) omitted. Use `--report-detail full` for complete evidence.

Next actions:
- `check_dependency_resolution` (medium): Run the resolver when appropriate and review adapter versions. Missing committed resolver output is allowed when libraries were resolved manually before build.
- `review_official_docs` (medium): Read the linked official mediation documentation and compare the project configuration with the supported setup.

Remediation: Run the resolver when appropriate and review adapter versions. Missing committed resolver output is allowed when libraries were resolved manually before build.

Official documentation: [https://developers.applovin.com/en/max/unity/preparing-mediated-networks/](https://developers.applovin.com/en/max/unity/preparing-mediated-networks/)

## Warnings 🟡 - Worth Re-checking

### MAX032: MAX initialization is guarded

Status: ⚠️ `Warn` Severity: 🟡 `Medium` Confidence: `Medium`

Category: `Initialization`

MAX request guards or state transitions are not fully proven.

Evidence:
- `Assets/Scripts/AdsManager.cs:10`

Next actions:
- `review_code_path` (medium): Set request state before InitializeSdk. Keep a latch, or guard request/completed states and update them in the SDK callback.
- `review_official_docs` (medium): Read the linked official mediation documentation and compare the project configuration with the supported setup.

Remediation: Set request state before InitializeSdk. Keep a latch, or guard request/completed states and update them in the SDK callback.

Official documentation: [https://developers.applovin.com/en/max/unity/overview/integration/](https://developers.applovin.com/en/max/unity/overview/integration/)

### MAX071: Retry system exists for failed loads

Status: ⚠️ `Warn` Severity: 🟡 `Medium` Confidence: `Medium`

Category: `Loading`

Some fullscreen failure paths reload immediately or have unresolved scheduling/recovery.

Evidence:
- `entry` `Assets/Scripts/AdsManager.cs:16`
- `entry` `Assets/Scripts/AdsManager.cs:17`
- `terminal` `Assets/Scripts/AdsManager.cs:46`
- 3 more evidence item(s) omitted. Use `--report-detail full` for complete evidence.

Next actions:
- `review_code_path` (medium): Review each interstitial/rewarded failure path and schedule its matching load with a fixed delay or bounded backoff.
- `review_official_docs` (medium): Read the linked official mediation documentation and compare the project configuration with the supported setup.

Remediation: Review each interstitial/rewarded failure path and schedule its matching load with a fixed delay or bounded backoff.

Official documentation: [https://developers.applovin.com/en/max/unity/overview/error-handling/](https://developers.applovin.com/en/max/unity/overview/error-handling/)

### MAX072: Retry delay appears exponential or bounded

Status: ⚠️ `Warn` Severity: 🟡 `Medium` Confidence: `Medium`

Category: `Loading`

Some retry paths have immediate, unbounded, or unresolved delay values.

Evidence:
- `entry` `Assets/Scripts/AdsManager.cs:16`
- `entry` `Assets/Scripts/AdsManager.cs:17`
- `terminal` `Assets/Scripts/AdsManager.cs:46`
- 3 more evidence item(s) omitted. Use `--report-detail full` for complete evidence.

Next actions:
- `review_code_path` (medium): Apply a positive fixed delay or a finite cap to the value actually passed to the retry scheduler; unrelated caps do not establish this.
- `review_official_docs` (medium): Read the linked official mediation documentation and compare the project configuration with the supported setup.

Remediation: Apply a positive fixed delay or a finite cap to the value actually passed to the retry scheduler; unrelated caps do not establish this.

Official documentation: [https://developers.applovin.com/en/max/unity/overview/error-handling/](https://developers.applovin.com/en/max/unity/overview/error-handling/)

### MAX023: Placement names are tracked

Status: ⚠️ `Warn` Severity: 🔵 `Low` Confidence: `Medium`

Category: `Revenue`

MAX show or placement calls do not consistently include meaningful placement names.

Evidence:
- `Assets/Scripts/AdsManager.cs:38`

Next actions:
- `review_code_path` (medium): Pass placement/source names to MAX show calls, banner/MREC placement setters, or a connected show abstraction.
- `review_official_docs` (medium): Read the linked official mediation documentation and compare the project configuration with the supported setup.

Remediation: Pass placement/source names to MAX show calls, banner/MREC placement setters, or a connected show abstraction.

Official documentation: [https://developers.applovin.com/en/max/unity/overview/advanced-settings/](https://developers.applovin.com/en/max/unity/overview/advanced-settings/)

### MAX044: Child-directed and age-related flags are considered

Status: ⚠️ `Warn` Severity: 🔵 `Low` Confidence: `Medium`

Category: `Consent`

No age-related or child-directed flag evidence was found; review whether the app audience requires it.

Next actions:
- `inspect_settings` (medium): Review the app audience and configure the appropriate MAX/AppLovin or consent-provider age flags before initialization when required.
- `review_official_docs` (medium): Read the linked official mediation documentation and compare the project configuration with the supported setup.

Remediation: Review the app audience and configure the appropriate MAX/AppLovin or consent-provider age flags before initialization when required.

Official documentation: [https://developers.applovin.com/en/max/unity/overview/terms-and-privacy-policy-flow/](https://developers.applovin.com/en/max/unity/overview/terms-and-privacy-policy-flow/)

### MAX074: Ad type loading is staged after initialization

Status: ⚠️ `Warn` Severity: 🔵 `Low` Confidence: `Medium`

Category: `Loading`

Initial ad-load timing is immediate, overlapping, or unresolved on the visible initialization paths.

Evidence:
- `entry` `Assets/Scripts/AdsManager.cs:9`
- `terminal` `Assets/Scripts/AdsManager.cs:30`
- `terminal` `Assets/Scripts/AdsManager.cs:31`

Next actions:
- `review_code_path` (medium): Consider distinct fixed delays between initial ad types; keep failure recovery separate from startup staging.
- `review_official_docs` (medium): Read the linked official mediation documentation and compare the project configuration with the supported setup.

Remediation: Consider distinct fixed delays between initial ad types; keep failure recovery separate from startup staging.

Official documentation: [https://developers.applovin.com/en/max/unity/overview/error-handling/](https://developers.applovin.com/en/max/unity/overview/error-handling/)

### MAX082: Revenue payload includes important fields

Status: ⚠️ `Warn` Severity: 🔵 `Low` Confidence: `Medium`

Category: `Revenue`

Unverified payload fields: revenue amount and network or ad unit.

Evidence:
- `Assets/Scripts/AdsManager.cs:21`
- `Assets/Scripts/AdsManager.cs:29`

Next actions:
- `review_code_path` (medium): Send Revenue with network or unit ID. Precision is optional.
- `review_official_docs` (medium): Read the linked official mediation documentation and compare the project configuration with the supported setup.

Remediation: Send Revenue with network or unit ID. Precision is optional.

Official documentation: [https://developers.applovin.com/en/max/unity/overview/advanced-settings/](https://developers.applovin.com/en/max/unity/overview/advanced-settings/)

### MAX090: MAX Ad Review or quality service is configured

Status: ⚠️ `Warn` Severity: 🔵 `Low` Confidence: `Medium`

Category: `Production Safety`

No MAX ad quality or creative review evidence was found; this is a best-practice recommendation.

Next actions:
- `review_code_path` (medium): Consider configuring MAX Ad Review, MAX Ad Quality, or an equivalent creative quality workflow.
- `review_official_docs` (medium): Read the linked official mediation documentation and compare the project configuration with the supported setup.

Remediation: Consider configuring MAX Ad Review, MAX Ad Quality, or an equivalent creative quality workflow.

Official documentation: [https://developers.applovin.com/en/max/unity/overview/integration/](https://developers.applovin.com/en/max/unity/overview/integration/)

## Unknown / Static Limits ❔ - Static-analysis Limit

### MAX006: MAX SDK assembly definitions exist

Status: ❔ `Unknown` Severity: 🟠 `High` Confidence: `Low`

Category: `Sdk Import`

UPM MAX package metadata exists, but package contents are not committed, so assembly definitions could not be inspected.

Evidence:
- `Packages/manifest.json`
  - `com.applovin.mediation.ads`

Next actions:
- `inspect_settings` (medium): Verify the MAX Unity plugin is installed through exactly one supported path and commit the relevant package or Assets evidence. This audit does not run Unity or a generated build.
- `review_official_docs` (medium): Read the linked official mediation documentation and compare the project configuration with the supported setup.

Remediation: Verify the MAX Unity plugin is installed through exactly one supported path and commit the relevant package or Assets evidence. This audit does not run Unity or a generated build.

Official documentation: [https://developers.applovin.com/en/max/unity/overview/integration/](https://developers.applovin.com/en/max/unity/overview/integration/)

### MAX011: Android Gradle settings are compatible

Status: ❔ `Unknown` Severity: 🟡 `Medium` Confidence: `Low`

Category: `Platform Settings`

Unity custom Gradle template toggle evidence is missing.

Next actions:
- `inspect_settings` (medium): Review the Unity Player Settings and committed platform or resolver evidence for the target platform. Generated build output is outside this audit.
- `review_official_docs` (medium): Read the linked official mediation documentation and compare the project configuration with the supported setup.

Remediation: Review the Unity Player Settings and committed platform or resolver evidence for the target platform. Generated build output is outside this audit.

Official documentation: [https://developers.applovin.com/en/max/unity/overview/integration/](https://developers.applovin.com/en/max/unity/overview/integration/)

### MAX012: iOS deployment target meets policy

Status: ❔ `Unknown` Severity: 🟡 `Medium` Confidence: `Low`

Category: `Platform Settings`

iOS deployment target setting was not found after checking Unity ProjectSettings, committed plist, and xcconfig evidence.

Next actions:
- `inspect_settings` (medium): Review the Unity Player Settings and committed platform or resolver evidence for the target platform. Generated build output is outside this audit.
- `review_official_docs` (medium): Read the linked official mediation documentation and compare the project configuration with the supported setup.

Remediation: Review the Unity Player Settings and committed platform or resolver evidence for the target platform. Generated build output is outside this audit.

Official documentation: [https://developers.applovin.com/en/max/unity/overview/integration/](https://developers.applovin.com/en/max/unity/overview/integration/)

### MAX062: Banner and MREC callbacks are wired when used

Status: ❔ `Unknown` Severity: 🟡 `Medium` Confidence: `Low`

Category: `Callbacks`

Banner/MREC use evidence is absent.

Next actions:
- `review_code_path` (medium): Review Banner and MREC loaded and load-failure callback subscriptions in the format setup path, using the installed plugin's respective format APIs. Do not infer fullscreen readiness or reload requ...
- `review_official_docs` (medium): Read the linked official mediation documentation and compare the project configuration with the supported setup.

Remediation: Review Banner and MREC loaded and load-failure callback subscriptions in the format setup path, using the installed plugin's respective format APIs. Do not infer fullscreen readiness or reload requirements for these formats; source evidence does not prove delivery.

Official documentation: [https://developers.applovin.com/en/max/unity/overview/error-handling/](https://developers.applovin.com/en/max/unity/overview/error-handling/)

## Limitations

- Static analysis only. Runtime behavior, dashboard setup, and legal compliance are not verified.
