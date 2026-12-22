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
| `MAX003` | Checks resolver installation and compares Google EDM4U with `minimumExternalDependencyManagerVersion` (`1.2.185` by default). | Medium | Missing installation evidence fails after MAX import is proven. Unity EDM uses an independent version line and returns `UNKNOWN`, as do missing or conflicting versions. | Verify the active provider and reconcile stale package or installation markers before upgrading. |
| `MAX004` | Checks Android settings in `ProjectSettings/GvhProjectSettings.xml` or `ProjectSettings/ExternalDependencyManagerResolverSettings.asset` and committed AppLovin resolver output. | Medium | Conflicting settings return `UNKNOWN`. When settings checks pass, missing output or output without MAX evidence fails even if the build resolves dependencies later. | Check Jetifier against policy, resolve dependencies and commit `ProjectSettings/AndroidResolverDependencies.xml`. |
| `MAX005` | Reads Unity version and compares it with `minimumUnityVersion` (`2022.3.62f2` by default). | Medium | Cannot infer version when `ProjectVersion.txt` is missing or malformed. | Upgrade to the configured minimum or newer; Unity 6 is recommended for current ad network and Google Play policy support. |
| `MAX006` | Requires MAX SDK assembly definition files for direct imports and checks UPM package contents when available. | High | Manifest-only UPM installs may be `UNKNOWN` when package contents are absent from the supplied root. | Import the complete MAX package with expected asmdefs under the supplied root. |
| `MAX007` | Requires MAX `AppLovinSettings.asset` evidence. | High | Generated settings files do not satisfy the rule because existing projects should include the settings asset. | Open MAX settings or Integration Manager in Unity, configure the project, and retain `AppLovinSettings.asset` under the supplied root. |

## Reviewed SDK Versions

<!-- compatibility:profile-max:start -->
| Unity mediation SDK | Minimum SDK policy | Minimum Unity policy | Explicitly reviewed wrappers |
| --- | --- | --- | --- |
| MAX Unity | 8.6.0 | 2022.3.62f2 | 8.6.4, 8.6.5, 8.6.6, 8.6.7, 8.7.0, 8.7.1, 9.7.1 |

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
| 8.7.1 | 13.7.1 | 13.7.1 |
| 9.7.1 | 13.7.1 | 13.7.1 |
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

MAX 8.7.1 ships both iOS core declarations. MAX 9.7.1 ships only the Swift
core declaration. For 9.7.1, `MAX051` advises review if the core is declared
only through Swift and the resolver explicitly disables Swift Package Manager.
Missing or conflicting resolver settings do not establish that it is disabled.
The bundled EDM4U 1.2.190 in the 9.7.1 direct import is not a new minimum.
A UPM dependency request does not prove which resolver is installed.

The 9.7.1 iOS preprocessor manages Google User Messaging Platform through
Swift instead of CocoaPods. A generated UMP dependency is not required in
source, and a declaration alone proves neither consent flow nor AdMob use.

`SetUserData` is not consent or impression-revenue forwarding evidence.
`OnExpiredAdReloadedEvent` remains optional and does not replace close or failure
callbacks for recovery checks. These updates add no required callback or ad format.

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
| `MAX013` | Checks ATT usage description and ownership. With MAX consent flow enabled, missing privacy URL or base description and direct unguarded ATT requests fail. | High | Supported constant-excluded calls are ignored. Conditional or unresolved requests need review. No generated plist, serialized callback or runtime inspection. | Configure the production HTTPS privacy URL and base description in MAX and avoid a second ATT request. Without MAX flow, review committed plist or postprocess evidence. |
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
| `MAX022` | Checks each detected MAX ad format for non-placeholder local fallback ad unit IDs from SDK arguments, project settings, and bounded serialized asset/config evidence, and blocks obvious duplicate reuse. Tracks ordered local/field assignments, same-file literal constants, matching branch joins and simple same-owner helpers. Unconsumed code fields are not ID evidence. | High | Cannot validate dashboard state or remote-only values. Mixed branches, dynamic values, unsupported control flow and ambiguous bindings need manual review; an empty initializer alone does not prove a later call receives an empty ID. Source tracing is fingerprint-checked and bounded, not whole-program execution. | Define real ad unit IDs by format/platform in config or code under the supplied root, keep local fallbacks when remote configuration is used, and avoid Google sample IDs or shared IDs across incompatible slots. |
| `MAX023` | Checks placement names on direct MAX show calls and banner/MREC placement setters. | Low | Missing or dynamic placement evidence warns; random unrelated placement strings no longer satisfy the rule. | Pass short placement/source names to show calls or placement setters; direct placement values over 24 characters fail. |

## Initialization

| Rule | Check | Default severity | Static-analysis limits | Remediation pattern |
| --- | --- | --- | --- | --- |
| `MAX030` | Detects `MaxSdk.InitializeSdk()` when MAX evidence exists. | Critical | Missing C# index produces `UNKNOWN`. | Initialize MAX from a central ad service before ad loading/showing. |
| `MAX031` | Fails when multiple direct `MaxSdk.InitializeSdk()` call sites are visible. | High | Compile-time platform exclusivity is only recognized when the source index exposes it; runtime call count is not proven. | Centralize initialization so each supported platform has one effective call site. |
| `MAX032` | Requires a source-backed request guard and owned state transitions at every init call. | Medium | Supports private booleans and unambiguous same-file enum states, pure private guard methods/get-only properties, and bounded same-owner init/staging helpers with every caller covered. Enums require distinct initial/requested/completed values and SDK-success ownership; names alone are not proof. A permanent boolean request latch is also accepted. Ambiguous types, side effects, delayed resets and dynamic dispatch remain advisory. MAX's reviewed API has no initialization-failure event; none is required. | Guard each request and stage state before `InitializeSdk`. Keep a latch, or update completion from the SDK callback. Review unresolved writers and helper paths. |
| `MAX033` | Requires the public initialized callback before every initialization site. | High | Same-method and bounded multi-hop synchronous helper ordering retain qualified type/file identity. Each visible initialization caller needs coverage; repeated wrapper executions are not mixed. Extra unrelated listeners do not invalidate covered sites; visible late subscriptions fail. Deferred, conditional, ambiguous, or truncated paths remain unresolved and warn. This is static evidence, not runtime execution proof. | Subscribe to `MaxSdkCallbacks.OnSdkInitializedEvent` before calling `InitializeSdk()`. |
| `MAX034` | Requires completion provenance for every observed supported load; fails proven early loads and warns on unresolved paths. | High | Bounded source proof recognizes registered SDK success callbacks, private synchronous helpers, later callback registrations and positive `MaxSdk.IsInitialized()` guards. Pure private methods/get-only properties may wrap the query or completion-backed private boolean/enum conditions. All writes that admit the guarded load must originate in completion; enum guards cannot admit the initial or unproven request state. Returning from init, names and one safe load cannot certify others. Early-load failure retains file/owner/order constraints; ambiguous dispatch/writers remain advisory. Runtime delivery is not verified. | Start every load from initialization completion or behind an attributable completion guard; review unresolved callers and state writers. |
| `MAX035` | Warns on obvious background-thread MAX calls and Unity UI/scene mutation in revenue callback handlers. | Low | Heuristic token check only; cannot prove actual thread affinity or dispatcher correctness. | Marshal MAX SDK calls and callback UI changes to the Unity/main-thread path. |

## Consent And Privacy

| Rule | Check | Default severity | Static-analysis limits | Remediation pattern |
| --- | --- | --- | --- | --- |
| `MAX040` | Checks recognized MAX CMP/Google UMP operations; complete MAX-managed privacy flow additionally requires a full Privacy Policy URL and base tracking usage description. | Critical | Getters, standalone setters, declarations, subscriptions and custom-wrapper names alone do not prove a flow. Visible underlying API calls are needed; consent UX and legal sufficiency are not verified. | Add a CMP/UMP/custom consent flow before initialization, or complete MAX-managed privacy-flow settings. |
| `MAX041` | Treats complete MAX-managed privacy flow as automatic consent handling; otherwise checks attributable consent operations before initialization and warns on supported manual setters or consent-storage writes. | High | Cross-method, conditional and deferred ordering require review. Only literal `IABTCF_TCString`/`IABTCF_gdprApplies` keys written through supported Unity preference APIs are currently recognized as raw writes; unrelated assignments and reads are excluded. Runtime completion is not proven. | Keep MAX flow settings complete or apply manual CMP/consent results before `InitializeSdk()`. |
| `MAX042` | Checks for a full Privacy Policy URL when consent is required or MAX-managed flow is enabled; HTTPS passes and HTTP warns. | Medium | Does not fetch or inspect the policy page. | Configure a full production HTTPS Privacy Policy URL. |
| `MAX043` | Neutral compatibility rule; existing-user privacy settings paths are not checked in the current MAX Unity profile. | Low | This project-specific UX is intentionally out of scope. | No action required by this rule. |
| `MAX044` | Provides an advisory self-review based on recognized MAX age-setter calls and their visible initialization order. | Low | SDK implementation calls, method declarations and general age/COPPA text are not game configuration. Conditional or unresolved ordering needs review; the scanner cannot infer audience or legal obligations. | Review the app audience and configure age flags before initialization when required. |

## Mediated Networks And Native Dependencies

The `Ad Network Matrix` lists required and detected networks before findings.
Markdown shows `Android`, `iOS` and `Resolution`. JSON includes the evidence
and nullable `androidAdapterVersion` and `iosAdapterVersion` fields.

On iOS, the matrix reads active adapter pods or matching AppLovin Swift
repositories, products and replacement targets. It uses Swift `adapterVersion`,
not the encoded package version. Without that field the Swift adapter has
no known native version. Pod entries nested under `versionInfo` are metadata,
not independent dependencies.

Adjoe Ads (`adjoe-ads`) detection is Android-only and optional. It requires
`com.applovin.mediation:adjoeads-adapter`, not the Adjoe SDK alone. The matrix
omits even explicit `AppLovinMediationAdjoeAdsAdapter` iOS beta pods. Check
those declarations manually; a blank iOS version does not mean the pod is absent.

Helix (`helix`) is optional on both platforms. Look for
`com.applovin.mediation:helix-adapter`
and the `AppLovinMediationHelixAdapter` pod or Swift product. The exact UPM IDs
`com.applovin.mediation.adapters.helix.android` and
`com.applovin.mediation.adapters.helix.ios` identify the adapter, but their
encoded package versions do not establish native pins.

Literal MAX adapter dependencies in committed main or launcher Gradle templates
can supply Android versions unless the corresponding template is explicitly
disabled. A declaration is not resolver output. Repository URLs, comments
and partner SDKs alone are not adapter evidence.

Matrix statuses:

- `resolved`: AppLovin adapter evidence appears in resolver output under the supplied root.
- `needs-resolution-evidence`: adapter or dependency XML evidence exists, but Android resolver output was not found under the supplied root.
- `version-mismatch`: multiple Android or iOS adapter versions were found for the same network.
- `missing`: no AppLovin adapter evidence was found for the network.
- `needs-review`: static evidence was ambiguous.

The matrix reads files only. It displays ranges like `10.+` without resolving
them. Each platform needs a single observed adapter version; missing or
ambiguous values appear as `null` in JSON and `unknown` in Markdown.

| Rule | Check | Default severity | Static-analysis limits | Remediation pattern |
| --- | --- | --- | --- | --- |
| `MAX050` | Compares `requiredNetworks` with detected adapter/dependency evidence, including common MAX adapter aliases such as `google-adapter`, `facebook-adapter`, and `bytedance-adapter`; absent policy-listed networks warn for review. | High | Incomplete dependency evidence returns `UNKNOWN`; no dashboard/API confirmation. | Add the desired adapter/dependency evidence or adjust the policy network list. |
| `MAX051` | Checks native dependency evidence for required networks and warns on explicit core native pins differing from a reviewed MAX package. | High | Missing dependency files may produce `UNKNOWN` or `WARN`. Core comparisons require complete evidence and an unambiguous reviewed wrapper; pod/Swift declarations do not prove iOS resolution. | Retain committed dependency evidence and review intentional native overrides against the MAX package reference. A pin difference is not proof of incompatibility. |
| `MAX052` | Neutral compatibility rule; direct mediated SDK initialization is not checked in the current MAX Unity profile. | Low | No mediated SDK initialization claim is made because direct setup can be legitimate for another integration. | Review adapter documentation separately when an adapter requires additional setup. |

## Callback Wiring

| Rule | Check | Default severity | Static-analysis limits | Remediation pattern |
| --- | --- | --- | --- | --- |
| `MAX060` | Requires loaded, load-failed, display-failed, and hidden interstitial callbacks; display/click tracking is low priority. Recovery from each display-failed callback must reach a matching SDK load. | Medium | Bounded same-owner helpers/events and literal/`nameof` Unity Invoke are recognized. Forwarded literals and simple same-file enum values select matching switch/if branches; wrong, dynamic or mutated discriminators do not prove recovery. Runtime-conditional parameter routing remains unresolved. | Wire the core callbacks and verify that display failure reaches an interstitial load when needed. Review unresolved signal delivery or consumer scheduling. |
| `MAX061` | Requires loaded, load-failed, display-failed, and hidden rewarded callbacks; reward-grant, display, and click callbacks are not required. Recovery from each display-failed callback must reach a matching SDK load. | High | Uses the same bounded owner-scoped recovery analysis as MAX060. Deferred/ambiguous helpers, unrelated names, removed subscribers, and unscheduled flags cannot establish recovery. Runtime delivery remains unproven. | Wire the core callbacks and verify that display failure reaches a rewarded load when needed. Review unresolved signal delivery or consumer scheduling. |
| `MAX062` | Checks banner/MREC callbacks when banner or MREC use exists; missing click-only evidence is low severity. | Medium | Returns `UNKNOWN` when banner/MREC use is absent. | Wire relevant banner and MREC load/fail callbacks; add click callbacks when useful for analytics or debugging. |
| `MAX063` | Neutral compatibility rule; app-open callback validation is not checked by default. | Medium | App-open validation is outside the current profile. | No action required by this rule. |
| `MAX064` | Detects duplicate MAX callback subscriptions and repeatable lifecycle registrations without a visible guard or matching unsubscribe. | Medium | Lifecycle semantics are approximated from syntax. | Register callbacks once centrally, guard registration, or unsubscribe from `OnDisable`/teardown. |

## Loading, Showing, And Retry

| Rule | Check | Default severity | Static-analysis limits | Remediation pattern |
| --- | --- | --- | --- | --- |
| `MAX070` | Checks explicit interstitial/rewarded SDK show calls or configured qualified aliases for a matching positive readiness guard; app-open is ignored. | Medium | Matches the ad-unit expression through bounded same-owner non-overridable predicate methods and read-only property chains, retaining indexed SDK identity and lexical argument bindings. The guard must immediately lead to the show or transparent private show helpers with every caller covered. Intervening work, additional shows, effectful arguments, compound predicates, escaped entries and cached getters remain advisory. Work before the guard or after the show does not invalidate independent proof. Source must match its indexed fingerprint. This is static ordering evidence, not a runtime/thread-safety guarantee. | Check the matching MAX readiness API immediately before showing the same unit; review intervening work and unresolved wrappers. |
| `MAX071` | Traces subscribed fullscreen load/display-failure callbacks through bounded helpers/events and recognized schedules to the matching format's load. Immediate or unresolved recovery warns. | Medium | Constant forwarded discriminators can establish matching branches and literal timer delays. Stable private fields can select an exact constructed receiver or sealed listener, including a directly implemented source-declared interface. Supported constructor and startup bindings retain per-instance context. Mutation, conversion/dispatch ambiguity, mutable branch-local delay flow and runtime routing stay unresolved. Matching banner/MREC auto-refresh settings are exempt. | Schedule each matching reload with a fixed delay or bounded backoff. |
| `MAX072` | Checks the delay consumed on those retry paths: positive fixed values or visible finite caps pass; unused caps and unrelated text cannot certify bounds. | Medium | Supported straight-line numeric values, Unity Invoke and yielded waits only; dynamic bounds remain uncertain. No load path is unknown. | Bound the value actually passed to the scheduler; fixed positive delays are sufficient. |
| `MAX073` | Checks each used interstitial/rewarded format for at least one proven matching SDK load path from a subscribed hidden/load/display failure callback. | Medium | Uses the shared bounded helper/event/immutable-receiver/Unity-scheduler tracer, including synchronous anonymous callbacks and selected constant branches. Source-bound callback owners, incomplete paths, recovery-looking names and standalone state/event signals do not prove reload. This format-level result does not certify every listener or runtime delivery. | Connect terminal callbacks to the matching SDK load through a supported helper, subscriber, or schedule; manually review unresolved routing. |
| `MAX074` | Traces initial interstitial/rewarded/banner/MREC loads from SDK-initialized subscriptions and compares attributable delays between formats. Failure-only timers do not prove startup staging. | Low | Advisory straight-line timing, not startup performance or arbitrary demand dispatch. App-open is ignored; matching auto-refresh settings are exempt. | Consider distinct initial format delays; the first format may load immediately. |

The shared recovery tracer also accepts direct synchronous SDK callback lambdas
and anonymous delegates, with calls restricted to the subscribed body. Constructor
injection can retain a sealed `this` or a proven stable private existing field.
MAX060/MAX061 recovery terminals use the API reference and indexed lexical
bindings, including SDK aliases and static imports. An unrelated local, field,
property or alias named `MaxSdk` cannot supply a load. Only a complete matching
format path proves recovery; platform-conditional or runtime-uncertain paths stay
advisory unless an independent complete path exists. Direct negative-readiness
guards must check the same stable unit passed to the load. Configured operation
aliases remain explicit policy assumptions, not inferred SDK ownership.
Private field-like custom events can route through a single synchronous anonymous
subscriber registered before the SDK callback in the same proven startup block.
Direct event calls and `Invoke`/null-conditional `Invoke` preserve the forwarded
arguments. Replaced, removed or reference-escaped storage, custom accessors,
multiple subscribers and unrelated registration methods remain unresolved.
Startup construction may precede several inert subscriptions before the selected
callback or wiring call; intervening work, conditional setup and source-owned
accessor chains do not establish that order.
An interface-typed receiver may select a unique explicit interface implementation
when its source-declared contract, signature and concrete mapping match. Concrete
field calls cannot borrow an explicit implementation; different contracts,
aliases, ambiguous same-name implementations and inherited maps remain unresolved.
`readonly` is optional when an explicit initializer or supported single constructor
assignment establishes the binding and owner source has no other writes or
reference/address escapes. A constructor may also store parameters in other
same-typed fields or primitive literals in primitive fields, within the statement
budget; attributed multi-field storage, calls, setters, conversions, repeated stores and conditional bodies remain
unresolved. Non-readonly fields with field/owner attributes remain
unresolved because serialization or injection may replace them. Other lifecycle writes,
ambiguous receivers and runtime replacement are not proven. MAX071's delay proof can follow
helpers reached from those callbacks and literal delays in proven synchronous
callback bodies; mutable delay flow inside anonymous bodies remains unresolved.
MAX073 uses the same tracer but checks load reachability,
not retry-delay policy. An unresolved sibling path does not invalidate a separate
proven path for that format; a signal without proven delivery remains advisory.
A direct `if (!IsReady(unit)) Load(unit)` branch is recognized when the format
and stable ad-unit expression match and the branch contains only that load.
Wrong-format/unit checks, intervening assignments, arbitrary runtime conditions
and unsupported control flow do not establish this proof.

Recovery branch discriminators also accept same-file `const` fields and bounded
chains of initialized local aliases with supported primitive/enum types. Local
aliases must stay within the same method or callback body and have no writes or
reference escapes. Runtime getters, captured locals, shadowed names, conditional
compilation and exceeded source/depth budgets remain unresolved. Constants are
resolved in their declaration scope, not from caller parameters.

Startup receiver binding also supports a narrow `Awake`/`Start` pattern: a private
field's explicit `new` assignment is the first statement, immediately followed by
the subscription or a direct call to its registration method. The latter must have
one visible call site and contain only direct subscription statements. Lifecycle
methods must be private/default-private, parameterless, synchronous `void`, with
no visible repeated calls or escaping method references in their source. `OnEnable`,
conditional/factory construction and later reassignment remain unresolved.
Constructor-injected `this` listeners must be sealed; exact `new` receivers need
not be. This is source-path evidence, not proof of Unity runtime delivery.

## Revenue And Analytics

SDK inventory uses package, dependency and code evidence. A file path or a
method named `Branch` alone does not establish an SDK integration. For ambiguous
`Branch` receivers the scanner looks for known attribution calls such as
`Branch.initSession()`. Unknown wrappers may require manual verification.

Analytics method evidence retains the source file and namespace-qualified owner;
same-named unrelated methods cannot supply each other's payload facts. This
scope isolation is not complete payload dataflow; indirect payload builders may
still need manual review.

For detected Firebase Analytics, MAX081/MAX082 check each recognized `LogEvent`
submission separately. The first argument must resolve to `ad_impression`, and
that submission must supply `Parameter` entries for `value` and `currency`.
Inline or initialized one-dimensional local arrays, local parameter/string aliases,
unshadowed same-owner string constant chains and canonical Firebase event/parameter
constants are supported. Array aliases retain object identity; reassignment of one
alias does not change the others. See the [Firebase Unity API reference](https://firebase.google.com/docs/reference/unity/class/firebase/analytics/firebase-analytics).
A known
non-revenue event is ignored when revenue submissions exist; an unresolved event
or incomplete revenue submission retains a warning even beside a complete one.
Null/default parameter values do not prove a required field. Unrelated methods,
other provider calls and unused constants cannot supply missing fields.

One same-file wrapper pattern is supported: a caller initializes a local
`Dictionary<string, object>` and immediately passes it with a literal event name
or a sibling class's literal string constant to a private, directly initialized
receiver field. The wrapper must use a fresh list and convert each entry through
both `double` and `string` type checks, preserving key and value in each Firebase
`Parameter`, then send that list's `ToArray()` with the original event name.
The map must provide a double literal or a `MaxSdkBase.AdInfo` parameter's
`Revenue` for `value`, and a nonblank string literal for `currency`.
Each visible caller is evaluated separately. Discovery is limited to 32 callers
and 16,384 syntax nodes per file. Inherited, nested, partial or generic owners,
overloads, receiver reassignment and unsupported conversions need review.

Array element writes, mutable-object escapes, other dictionary/facade flows, helper-built
arrays, ambiguous control flow, named argument routing and
ambiguous source/import names still need review. Required keys must be unambiguous;
duplicate or opaque parameter entries cannot supply proof. Qualified SDK calls
are not rejected merely because unrelated types have the same short name.
Checks establish visible field structure, not runtime value types, delivery or
callback-to-provider dataflow.

AppsFlyer/Adjust checks also anchor fields to individual submissions. AppsFlyer
supports inline or straight-line local `AFAdRevenueData` objects and the legacy
five-argument connector call. Adjust requires a recognized `AdjustAdRevenue`
object and a matching `SetRevenue`/`setRevenue` call before submission. Local aliases
share object identity; reassignment changes that identity. Recognized optional
Adjust metadata updates do not erase required-field evidence. Unknown mutation,
escape, ambiguous control flow, missing/changed source and disconnected factories
remain warnings. Another complete submission cannot repair an incomplete one.

Same-owner private factory methods can supply the submitted object.
Expression-bodied returns and straight-line local object construction, aliases,
recognized Adjust setters/metadata updates and a final return are supported.
Bounded helper chains are followed without sharing object identity between
independent factory calls. The actual returned object supplies the evidence,
not an unused object created in the helper. Qualified calls must resolve to the
same owner without lexical/type shadowing. Overloads, public/virtual helpers,
generic/partial/interface owners, preprocessor-ambiguous owners, branches, unknown
effects and recursion/budget exhaustion need review.

Factories may take positional string/numeric or recognized mediation-enum
parameters. Arguments are bound to the constructor/setter expressions that use
them, including nested helper forwarding. Literal null/default/empty values stay
missing when consumed; an unused argument cannot supply another field. Bare or
unshadowed same-owner qualified literal constants are supported. External scalar
parameters/member reads establish source structure only, not runtime non-nullness.
Caller writes/captures and helper-side parameter mutation require review, including
hidden assignments and ref/out effects in metadata expressions. Optional, named,
ref/out and mutable-object arguments are unsupported.

Caller-local scalar arguments support straight-line declarations, assignments and
copied aliases. Explicit supported scalar types can be assigned a known value
after an unknown initializer; inferred `var` locals require scalar-type evidence
from a string/numeric literal, an eligible scalar local/parameter or a same-owner
scalar constant. Unknown object/getter/member types cannot become scalar proof
through later assignment. Values already copied into another local or a returned
payload retain their snapshot when the original variable changes. Ref/out writes
invalidate the affected value; a visible later assignment can restore it, except
when a ref alias or closure has escaped. Captures/aliases remain untrusted for the
rest of that flow. Branches, computed values and exhausted local/effect budgets
still need review.

The same scalar declarations, assignments and copied aliases are supported inside
payload factories. Constructors and Adjust revenue setters consume their current
local snapshots, including missing/unknown values; a later assignment cannot
repair fields already stored in the returned object. Nested helpers can receive
these locals. Helper parameter mutation remains unsupported. Local mutation hidden
in metadata expressions invalidates the affected scalar, and closures/ref aliases
prevent later reassignment from restoring proof. Unknown scalar values cannot
donate required fields through their variable names.

Private same-owner `void` wrappers may forward one typed AppsFlyer/Adjust payload
unchanged through multiple methods. Each object relay must contain only the next
call, apart from supported AppsFlyer metadata setup at the SDK call.
Scalar wrappers can instead bind positional arguments, copy local values,
construct a payload or call a supported factory, then submit it directly or via
an object relay. Each visible
caller is evaluated independently. A missing currency in one caller cannot be
repaired by another. A standalone scalar SDK entry point without visible callers
retains the structural check; this does not prove its input values.

Discovery is limited to eight wrappers, 32 total caller visits and 16,384 owner
syntax nodes per SDK submission. Ambiguous receivers, overloads, indirect
references such as method groups or matching literal names, captured payloads,
parameter mutations, cycles, changed source and exhausted limits need review.
Nested-type, partial and generic owners and public wrappers are not traced.
Dynamically constructed reflection targets are not exhaustively found.

These are bounded source-structure checks, not proof of scalar values or runtime
delivery. Cross-owner factories, broader forwarding facades, named argument
routing and general cross-method payload flow still need review.

The [AppsFlyer Unity revenue API](https://dev.appsflyer.com/hc/docs/ad-revenue-unity)
accepts an additional-parameter map alongside the revenue object. Wrappers can
omit metadata, pass null or use a fresh inline or local `Dictionary<string, string>`
with simple initializers, `Add` calls or indexer writes. Unknown builders, escapes
and effectful entries in wrappers require review. Metadata cannot replace missing
object fields. Custom `sendEvent` calls, including `af_ad_revenue`, neither satisfy
the dedicated API check nor invalidate a complete `logAdRevenue` submission.
Raw dictionaries also do not replace [Firebase Unity parameters](https://firebase.google.com/docs/analytics/measure-ad-revenue)
or an [Adjust revenue object](https://dev.adjust.com/en/sdk/unity/features/ad-revenue/).
Existing callback tracking optionality and provider requirements are unchanged.

When no supported analytics provider is detected, MAX082 checks each resolved
non-app-open revenue handler independently. A single forwarded payload should
contain the callback's `Revenue` and either `NetworkName`, `DspName`,
`AdUnitIdentifier` or the callback's ad unit argument. `RevenuePrecision` is
optional metadata, not the revenue amount. Strings, registration code, unused
functions and unrelated receivers cannot supply these fields. The check supports
same-owner methods, inline two-parameter handlers, simple local copies, anonymous
objects and single-call guards or dispatcher lambdas. It does not generally
follow custom code across methods. Changed or unresolved handler source alone
cannot establish a pass.

Detected provider contracts take precedence over this generic field check.
Firebase's `value` cannot be supplied by a direct `RevenuePrecision` read or a
tracked copy. A provider payload does not waive the separate advisory about
direct UI or scene calls in revenue handlers. This is not a runtime thread check.
API shapes follow the [AppsFlyer Unity revenue guide](https://dev.appsflyer.com/hc/docs/ad-revenue-unity),
[Adjust current guide](https://dev.adjust.com/en/sdk/unity/features/ad-revenue/), and
[Adjust v4 guide](https://dev.adjust.com/en/sdk/unity/v4/features/ad-revenue/).

### Revenue Rule Summary

Revenue tracking is optional unless requested by policy or detected in code.
Fields must belong to the same submission. For generic MAX payloads, look for
`Revenue` with network or ad-unit context. `RevenuePrecision` is optional and
cannot replace the amount. Static evidence does not establish delivery.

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
| `MAX092` | Warns on MAX debug/test hooks, distinguishing unguarded calls, development checks and conditional or unresolved paths. | Medium | Locally proven dead calls are excluded. Device/menu gates and absence of visible callers do not prove release safety. | Remove test hooks or restrict them to development builds. |
