# MAX Unity Profile

The `max-unity` profile implements static MAX mediation checks. Default severities below are the rule defaults before policy overrides.

Use AppLovin's official [MAX Unity integration guide](https://developers.applovin.com/en/max/unity/overview/integration/) for SDK installation and runtime integration. See the [SDK compatibility catalog](https://github.com/techdigga/easy-ads-integration-validator/blob/main/docs/sdk-compatibility.md) for policy floors and reviewed evidence; the validator does not claim that every newer SDK/editor combination is compatible.

LevelPlay is a separate profile. See the [LevelPlay Unity profile](levelplay-unity-profile.md) for `LP001`-`LP040` and LevelPlay adapter-matrix behavior.

Static-analysis limits apply to all rules: the scanner reads supported files present under the supplied Unity project root, including untracked or uncommitted files, and parses C# syntax without semantic compilation. It does not run Unity, mobile builds, SDKs, ad platforms, or device flows. Scan an intended copy of the project and review redaction before sharing reports.

Indirect evidence is bounded and syntax-derived. The profile follows recognized helper methods, event/delegate invocation paths, `nameof(...)` scheduled method arguments, and API-aware readiness wrappers only when indexed facts establish the relationship. Build/post-process assignments count as app-ID presence even when their value is dynamic, but runtime values, reflection, remote configuration, and generated platform output remain outside static validation.

Many MAX rules use the shared MAX SDK API reference. The reference is extracted from `Assets/MaxSdk/Scripts` files present under the supplied root when available, falls back to an embedded MAX Unity reference, and can be extended with local `maxUnity.apiAliases` policy entries for project wrappers.

## SDK Import And Version

See the [reviewed SDK versions](#reviewed-sdk-versions) for discrete package
references and native dependency boundaries. Package review does not imply
runtime verification.

| Rule | Check | Default severity | Static-analysis limits | Remediation pattern |
| --- | --- | --- | --- | --- |
| `MAX001` | Detects one MAX install mode: direct Unity package import under known asset roots, or UPM package `com.applovin.mediation.ads`. | Critical | Cannot see files outside the supplied root or generated-only artifacts. Direct plus UPM evidence is a duplicate install failure. | Keep exactly one MAX install mode and retain package or asset evidence under the supplied root. |
| `MAX002` | Compares discovered MAX Unity plugin version with `minimumMaxPluginVersion` (`8.6.0` by default). | High | Returns `UNKNOWN` when version text is absent or unparsable. | Upgrade the MAX Unity plugin to the configured minimum or newer. |
| `MAX003` | Requires External Dependency Manager evidence and version `minimumExternalDependencyManagerVersion` (`1.2.185` by default) when MAX is imported. | Medium | Returns `UNKNOWN` when EDM exists but its version is absent or unparsable. | Install or upgrade External Dependency Manager for Unity and commit resolver evidence. |
| `MAX004` | Checks Android resolver settings from `ProjectSettings/GvhProjectSettings.xml` and resolved AppLovin output in `AndroidResolverDependencies.xml`. | Medium | Requires resolver settings/output under the supplied root; generated-only or manually resolved libraries that are absent cannot be proven. | Keep Android resolver settings aligned with policy and retain AppLovin resolver output under the supplied root when available. |
| `MAX005` | Reads Unity version and compares it with `minimumUnityVersion` (`2022.3.62f2` by default). | Medium | Cannot infer version when `ProjectVersion.txt` is missing or malformed. | Upgrade to the configured minimum or newer; Unity 6 is recommended for current ad network and Google Play policy support. |
| `MAX006` | Requires MAX SDK assembly definition files for direct imports and checks UPM package contents when available. | High | Manifest-only UPM installs may be `UNKNOWN` when package contents are absent from the supplied root. | Import the complete MAX package with expected asmdefs under the supplied root. |
| `MAX007` | Requires MAX `AppLovinSettings.asset` evidence. | High | Generated settings files do not satisfy the rule because existing projects should include the settings asset. | Open MAX settings or Integration Manager in Unity, configure the project, and retain `AppLovinSettings.asset` under the supplied root. |

## Reviewed SDK Versions

<!-- compatibility:profile-max:start -->
| Unity mediation SDK | Minimum SDK policy | Minimum Unity policy | Explicitly reviewed wrappers |
| --- | --- | --- | --- |
| MAX Unity | 8.6.0 | 2022.3.62f2 | 8.6.4, 8.6.5, 8.6.6, 8.6.7, 8.7.0 |

Reviewed wrappers are discrete evidence sets, not continuous ranges or upper bounds. Meeting a policy floor does not certify later SDK behavior. Unity wrapper and native dependency versions are separate; unreviewed evidence retains uncertainty.

Selection: `--mediation max --profile max-unity`.

Bundled native references are not resolved-library evidence or compatibility ranges. Android, CocoaPods and Swift declarations are distinct evidence sources.

| Unity wrapper | Android native reference | iOS native reference |
| --- | --- | --- |
| 8.6.4 | 13.6.3 | 13.6.3 |
| 8.6.5 | 13.6.4 | 13.6.4 |
| 8.6.6 | 13.6.4 | 13.6.4 |
| 8.6.7 | 13.7.0 | 13.7.0 |
| 8.7.0 | 13.7.0 | 13.7.0 |
<!-- compatibility:profile-max:end -->

Version detection retains direct-import and committed UPM source support.
Manifest-only UPM references do not establish the contents of a locally absent
package. Version-boundary fixtures and CLI/MCP report parity do not certify
runtime compatibility.

These are bundled native versions, not an inferred resolution state or a list
of all compatible native overrides. `MAX051` can warn when an exact observed
core pin differs from a uniquely identified reviewed package. Unknown,
conflicting, incomplete or unreviewed wrapper evidence does not select a pin.
For UPM, the committed SDK source version must agree with the manifest; a
manifest alone does not enable native-pin comparison. Uncertain native
versions are isolated by platform, declaration route and origin, so an iOS
range does not hide an exact Android observation. Unscoped discovery or parsing
gaps suppress comparisons conservatively.
Android declarations and committed resolver records remain distinct; iOS
CocoaPods and Swift declarations are not treated as proof of resolution or
double linking.

`SetUserData` is not consent or impression-revenue forwarding evidence.
`OnExpiredAdReloadedEvent` remains optional and does not replace close or failure
callbacks for recovery checks. The audited 8.7.0 release adds no new required
callback or ad format to the profile.

For Unity 6000.5+ iOS integrations, review the MAX 8.6.7 native source fix in the
[official release history](https://github.com/AppLovin/AppLovin-MAX-Unity-Plugin/releases/tag/release_8_6_7).
The validator does not predict a build failure from the Unity/plugin version pair:
projects can patch native source, and generated Xcode output is outside scope.

## Platform Settings

| Rule | Check | Default severity | Static-analysis limits | Remediation pattern |
| --- | --- | --- | --- | --- |
| `MAX010` | Checks Android min API and target API only; default target is API `36`. | High | Requires Unity Android settings or Gradle template API values under the supplied root. Jetifier belongs to `MAX004`. | Set Android min API to `24+` and target API to `36+`. |
| `MAX011` | Checks Unity custom Gradle template toggles against Gradle template files under the supplied root. | Medium | Does not execute Gradle or resolve dependency graphs; optional templates are only checked when their toggles are enabled. | Align custom Gradle template toggles with files under `Assets/Plugins/Android`. |
| `MAX012` | Checks iOS deployment target against hard minimum `13.0` and recommended target `15.0`. | Medium | Missing, conflicting, or unparsable iOS target evidence is `UNKNOWN`. | Use iOS deployment target `15.0+` when possible; below `13.0` fails. |
| `MAX013` | Checks ATT usage description source evidence, including MAX consent-flow privacy URL and base usage description. | High | Does not inspect generated Info.plist/Xcode output and does not prove runtime ATT behavior. | Configure MAX Terms and Privacy Policy Flow with a production HTTPS privacy URL and base tracking usage description, or provide project-owned source plist/postprocess evidence. |
| `MAX014` | Does not assess SKAdNetwork identifiers in this profile. | High | SKAdNetwork identifier presence and correctness are outside this static profile; missing evidence does not produce a pass or fail claim. | Validate SKAdNetwork configuration through the normal Unity, platform, and mediation release workflow. |
| `MAX015` | Checks custom Android manifest ownership and required permission declarations from the main manifest, committed Android library manifests, or recognized build-hook additions. | High | Conditional declarations, merge directives, and unresolved mutations require review; dependency archives and generated manifest output are not inspected. | Provide visible `INTERNET`, `ACCESS_NETWORK_STATE`, and conditional `AD_ID` evidence, or review dependency-provided permissions in your build output manually. Missing source evidence alone does not prove a runtime defect. |
| `MAX021` | Checks Google/AdMob app IDs from AppLovin settings or recognizable source-controlled Android/iOS build and post-process assignments when Google demand is required. | High | Does not query AdMob or inspect generated platform output; a recognizable dynamic assignment proves source presence, not its runtime value. | Configure valid Android and iOS Google app IDs in AppLovin settings or a deterministic build-time source, and avoid placeholder test IDs. |

For `MAX015`, library discovery is restricted to direct
`Assets/Plugins/Android/*.androidlib/AndroidManifest.xml` files, with scan scope,
file budgets, and symlink exclusion. Library metadata does not become app-level
settings. Available importer restrictions, merge directives, and API-limited
declarations require review. Build-hook proof is limited to exact permission
additions in recognized Unity callbacks and bounded same-type synchronous
helpers; XML mutations without a proven insertion remain advisory. This check
does not open archives or inspect loose SDK templates or generated manifests.

## SDK Keys, App IDs, And Ad Units

| Rule | Check | Default severity | Static-analysis limits | Remediation pattern |
| --- | --- | --- | --- | --- |
| `MAX020` | Requires valid SDK key evidence in `AppLovinSettings.asset`; deprecated `MaxSdk.SetSdkKey(...)` usage warns when settings are valid. | Critical | Does not validate the key against AppLovin and does not allow runtime calls to replace the settings asset. | Configure the SDK key in `AppLovinSettings.asset`, remove placeholder/conflicting values, and remove `SetSdkKey` calls. |
| `MAX022` | Checks each detected MAX ad format for non-placeholder local fallback ad unit IDs from SDK arguments, project settings, and bounded serialized asset/config evidence, and blocks obvious duplicate reuse. Unconsumed code fields are not ID evidence. | High | Cannot validate dashboard state or remote-only values; unresolved SDK arguments are reported for manual review. Literal-backed fields are resolved within their owning type, not by project-wide name alone. | Define real ad unit IDs by format/platform in config or code under the supplied root, keep local fallbacks when remote configuration is used, and avoid Google sample IDs or shared IDs across incompatible slots. |
| `MAX023` | Checks placement names on direct MAX show calls and banner/MREC placement setters. | Low | Missing or dynamic placement evidence warns; random unrelated placement strings no longer satisfy the rule. | Pass short placement/source names to show calls or placement setters; direct placement values over 24 characters fail. |

## Initialization

| Rule | Check | Default severity | Static-analysis limits | Remediation pattern |
| --- | --- | --- | --- | --- |
| `MAX030` | Detects `MaxSdk.InitializeSdk()` when MAX evidence exists. | Critical | Missing C# index produces `UNKNOWN`. | Initialize MAX from a central ad service before ad loading/showing. |
| `MAX031` | Fails when multiple direct `MaxSdk.InitializeSdk()` call sites are visible. | High | Compile-time platform exclusivity is only recognized when the source index exposes it; runtime call count is not proven. | Centralize initialization so each supported platform has one effective call site. |
| `MAX032` | Checks local initialization guards and visible pre-call initializing/requested state transitions. | Medium | Only simple syntax-level guards and assignments are recognized; failure and callback state paths may remain incomplete. | Check initialized/initializing state, set the in-progress flag before MAX init, clear it on failure, and mark completion from the initialized callback. |
| `MAX033` | Requires the public initialized callback before every initialization site. | High | Same-method and one-hop synchronous helper ordering within the same type/file are recognized. Extra unrelated listeners do not invalidate covered sites; visible late subscriptions fail. Deferred, conditional, ambiguous, or truncated paths cannot establish coverage and unresolved sites warn. This is static evidence, not runtime execution proof. | Subscribe to `MaxSdkCallbacks.OnSdkInitializedEvent` before calling `InitializeSdk()`. |
| `MAX034` | Fails same-method loads before initialization and otherwise checks initialized callbacks/guards. | High | Cross-method paths become `WARN`; runtime ordering is not proven. | Start ad loading from initialization completion or behind initialized guards. |
| `MAX035` | Warns on obvious background-thread MAX calls and Unity UI/scene mutation in revenue callback handlers. | Low | Heuristic token check only; cannot prove actual thread affinity or dispatcher correctness. | Marshal MAX SDK calls and callback UI changes to the Unity/main-thread path. |

## Consent And Privacy

| Rule | Check | Default severity | Static-analysis limits | Remediation pattern |
| --- | --- | --- | --- | --- |
| `MAX040` | Checks consent flow evidence; complete MAX-managed privacy flow additionally requires a full Privacy Policy URL and base tracking usage description. | Critical | Cannot judge whether consent UX or jurisdiction handling is legally sufficient. Standalone setters do not prove a flow. | Add a CMP/UMP/custom consent flow before initialization, or complete MAX-managed privacy-flow settings. |
| `MAX041` | Treats complete MAX-managed privacy flow as automatic consent handling; otherwise checks manual consent before initialization and warns on manual consent-state writes. | High | Cross-method ordering is a `WARN`; runtime execution order is not proven. | Keep MAX flow settings complete or apply manual CMP/consent results before `InitializeSdk()`. |
| `MAX042` | Checks for a full Privacy Policy URL when consent is required or MAX-managed flow is enabled; HTTPS passes and HTTP warns. | Medium | Does not fetch or inspect the policy page. | Configure a full production HTTPS Privacy Policy URL. |
| `MAX043` | Neutral compatibility rule; existing-user privacy settings paths are not checked in the current MAX Unity profile. | Low | This project-specific UX is intentionally out of scope. | No action required by this rule. |
| `MAX044` | Provides an advisory self-review for age-related or child-directed flags. | Low | The scanner cannot infer audience or legal obligations. | Review the app audience and configure age flags before initialization when required. |

## Mediated Networks And Native Dependencies

MAX reports include an `Ad Network Matrix` before individual findings when the `max-unity` profile is used. The matrix is a compact static view of policy-required and detected mediated networks. It checks whether adapter evidence, dependency XML, Android resolver evidence, and static Android/iOS adapter version strings are present under the supplied root for each network. Markdown reports show concise `Android`, `iOS`, and `Resolution` columns; JSON matrix rows preserve the detailed evidence fields and also expose nullable `androidAdapterVersion` and `iosAdapterVersion` fields for agent consumers.

Matrix statuses:

- `resolved`: AppLovin adapter evidence appears in resolver output under the supplied root.
- `needs-resolution-evidence`: adapter or dependency XML evidence exists, but Android resolver output was not found under the supplied root.
- `version-mismatch`: multiple Android or iOS adapter versions were found for the same network.
- `missing`: no AppLovin adapter evidence was found for the network.
- `needs-review`: static evidence was ambiguous.

The matrix does not run External Dependency Manager, Gradle, CocoaPods, Unity, or dashboard APIs. Dynamic version ranges such as `10.+` are displayed as static evidence, not resolved to concrete package versions. Singular adapter-version fields are populated only when exactly one static version was found for that platform; they are `null` in JSON and `unknown` in Markdown when evidence is missing or ambiguous.

| Rule | Check | Default severity | Static-analysis limits | Remediation pattern |
| --- | --- | --- | --- | --- |
| `MAX050` | Compares `requiredNetworks` with detected adapter/dependency evidence, including common MAX adapter aliases such as `google-adapter`, `facebook-adapter`, and `bytedance-adapter`; absent policy-listed networks warn for review. | High | Incomplete dependency evidence returns `UNKNOWN`; no dashboard/API confirmation. | Add the desired adapter/dependency evidence or adjust the policy network list. |
| `MAX051` | Checks native dependency evidence for required networks and warns on explicit core native pins differing from a reviewed MAX package. | High | Missing dependency files may produce `UNKNOWN` or `WARN`. Core comparisons require complete evidence and an unambiguous reviewed wrapper; pod/Swift declarations do not prove iOS resolution. | Retain committed dependency evidence and review intentional native overrides against the MAX package reference. A pin difference is not proof of incompatibility. |
| `MAX052` | Neutral compatibility rule; direct mediated SDK initialization is not checked in the current MAX Unity profile. | Low | No mediated SDK initialization claim is made because direct setup can be legitimate for another integration. | Review adapter documentation separately when an adapter requires additional setup. |

## Callback Wiring

| Rule | Check | Default severity | Static-analysis limits | Remediation pattern |
| --- | --- | --- | --- | --- |
| `MAX060` | Requires loaded, load-failed, display-failed, and hidden interstitial callbacks; display/click tracking is low priority. Recovery from each display-failed callback must reach a matching SDK load. | Medium | Bounded same-owner helpers, subscribed events (including null-safe invocation), and literal/`nameof` Unity Invoke scheduling are recognized. Flag/event signals without a resolved load path warn with focused evidence; a readiness check alone does not establish recovery. | Wire the core callbacks and verify that display failure reaches an interstitial load when needed. Review unresolved signal delivery or consumer scheduling. |
| `MAX061` | Requires loaded, load-failed, display-failed, and hidden rewarded callbacks; reward-grant, display, and click callbacks are not required. Recovery from each display-failed callback must reach a matching SDK load. | High | Uses the same bounded owner-scoped recovery analysis as MAX060. Deferred/ambiguous helpers, unrelated names, removed subscribers, and unscheduled flags cannot establish recovery. Runtime delivery remains unproven. | Wire the core callbacks and verify that display failure reaches a rewarded load when needed. Review unresolved signal delivery or consumer scheduling. |
| `MAX062` | Checks banner/MREC callbacks when banner or MREC use exists; missing click-only evidence is low severity. | Medium | Returns `UNKNOWN` when banner/MREC use is absent. | Wire relevant banner and MREC load/fail callbacks; add click callbacks when useful for analytics or debugging. |
| `MAX063` | Neutral compatibility rule; app-open callback validation is not checked by default. | Medium | App-open validation is outside the current profile. | No action required by this rule. |
| `MAX064` | Detects duplicate MAX callback subscriptions and repeatable lifecycle registrations without a visible guard or matching unsubscribe. | Medium | Lifecycle semantics are approximated from syntax. | Register callbacks once centrally, guard registration, or unsubscribe from `OnDisable`/teardown. |

## Loading, Showing, And Retry

| Rule | Check | Default severity | Static-analysis limits | Remediation pattern |
| --- | --- | --- | --- | --- |
| `MAX070` | Checks explicit interstitial/rewarded SDK show calls or configured qualified aliases for a matching positive readiness guard; app-open is ignored. | Medium | Matches the ad-unit expression and supports bounded, unambiguous same-type/file wrappers with simple predicate returns and parameter substitution. All visible wrapper callers must be guarded. Same-named non-SDK calls do not become separate show findings. Missing source, ambiguous identity, or unresolved dispatch remains advisory. | Guard fullscreen show calls with the matching MAX readiness check for the same ad unit. |
| `MAX071` | Checks fullscreen failure paths for reload/retry evidence; immediate reload warns, while banner auto-refresh is exempt. | Medium | Does not execute timers/coroutines or prove retry reachability. | Reload from failure callbacks and add a fixed delay or bounded backoff. |
| `MAX072` | Checks retry behavior for a delay, cap, clamp, or backoff; immediate reload warns and no retry remains unknown. | Medium | Pattern-based check cannot prove dynamic scheduler bounds. | Pair fixed delays with retry caps or use capped exponential backoff. |
| `MAX073` | Checks each used interstitial/rewarded format for terminal reload or signal evidence after hidden/load/display failure callbacks. | Medium | Bounded helper, scheduled, statically identifiable event, and literal recovery-flag paths are recognized; reflection, arbitrary event-bus delivery, and runtime dispatch remain advisory. | Reload or signal the next fullscreen load from every used format’s terminal paths. |
| `MAX074` | Advises staging initial interstitial/rewarded/banner/MREC loads; app-open is ignored and configured banner auto-refresh is exempt. | Low | Advisory syntax check; cannot prove startup performance. | Add a small delay, scheduler, priority path, or demand trigger between initial format loads. |

## Revenue And Analytics

| Rule | Check | Default severity | Static-analysis limits | Remediation pattern |
| --- | --- | --- | --- | --- |
| `MAX080` | Checks non-app-open MAX revenue callback coverage only when revenue tracking intent or policy requires it. | Medium | Does not verify server-side reporting or runtime callback delivery. | Subscribe to the relevant MAX ad revenue callbacks for used formats. |
| `MAX081` | Checks provider-specific revenue contracts for detected Firebase Analytics, AppsFlyer, and Adjust integrations; unsupported analytics SDKs remain inventory-only. | Medium | Cannot prove downstream analytics ingestion or runtime event delivery. | Forward MAX revenue through each detected provider's canonical API and payload structure, or manually verify indirect event pipelines. |
| `MAX082` | Advises on useful revenue payload fields and warns on direct Unity UI/scene mutation from revenue callback handlers. | Low | Does not validate runtime thread affinity or payload completeness. | Preserve useful MAX ad info fields and dispatch UI work to the Unity main thread. |

## Debugging And Production Safety

| Rule | Check | Default severity | Static-analysis limits | Remediation pattern |
| --- | --- | --- | --- | --- |
| `MAX090` | Recommends MAX Ad Review, MAX Ad Quality, or an equivalent creative quality workflow. | Low | Missing dashboard configuration cannot be verified statically. | Configure an ad quality/review workflow when useful for release support. |
| `MAX091` | Warns only when Creative Debugger is explicitly disabled; absence of a call is acceptable because MAX defaults remain active. | Low | Cannot prove runtime debugger access. | Avoid disabling Creative Debugger unless intentional because creative diagnosis access may be lost. |
| `MAX092` | Warns on unguarded or guarded MAX debug/test hooks; it never fails by default. | Medium | Static analysis cannot prove the final production build path. | Remove or guard verbose logging, debugger, test-device, and sample/test hooks for release. |
