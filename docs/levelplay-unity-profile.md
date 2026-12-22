# LevelPlay Unity Profile

The `levelplay-unity` profile provides static Unity LevelPlay mediation checks. Known SDK versions below the policy floor fail `LP002`; meeting that floor does not certify all newer releases. See the [SDK compatibility catalog](https://github.com/techdigga/easy-ads-integration-validator/blob/main/docs/sdk-compatibility.md).

The profile recognizes the official LevelPlay Unity SDK in two installation forms:

- Direct import under a recognized Unity asset/package root.
- Unity Package Manager (UPM) metadata and manifest evidence.

The scanner reads supported files present under the supplied Unity project root, including untracked or uncommitted files. It uses authoritative UPM metadata and manifest evidence before direct-import metadata when selecting a version. A valid installation without authoritative version evidence produces `UNKNOWN` for `LP002`. Direct and UPM evidence together are treated as a duplicate installation and fail `LP003`, even when both versions are individually valid. Scan an intended copy of the project and review redaction before sharing reports.

Official integration reference: [Unity LevelPlay package integration](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/package-integration).

Indirect evidence is bounded and syntax-derived. The profile follows recognized helper methods, event/delegate invocation paths, scheduled `nameof(...)` references, and API-aware readiness method wrappers only when indexed facts establish the relationship. App-key sources may be code/config driven and can pass static presence when their target and platform are visible, but runtime values, remote configuration execution, reflection, generated platform output, and runtime callback delivery remain outside the proof boundary.

Direct imports are recognized under `Assets/LevelPlay` and the legacy-compatible `Assets/IronSource` root. UPM uses `com.unity.services.levelplay`; legacy `com.ironsource.mediation` metadata remains recognized for compatibility.

## Reviewed SDK Versions

<!-- compatibility:profile-levelplay:start -->
| Unity mediation SDK | Minimum SDK policy | Minimum Unity policy | Explicitly reviewed wrappers |
| --- | --- | --- | --- |
| Unity LevelPlay | 9.0.0 | 2022.3.62f2 | 9.4.1, 9.5.0, 9.6.0, 9.7.0, 9.7.1 |

Reviewed wrappers are discrete evidence sets, not continuous ranges or upper bounds. Meeting a policy floor does not certify later SDK behavior. Unity wrapper and native dependency versions are separate; unreviewed evidence retains uncertainty.

Selection: `--mediation levelplay --profile levelplay-unity`.

Unity wrappers, native declarations and resolver records are selected independently. A Network Manager catalog is not a dependency lock; no native version is inferred from the wrapper alone.
<!-- compatibility:profile-levelplay:end -->

Missing, conflicting, duplicate-install or unreviewed wrapper evidence
does not establish newer API semantics; version-independent checks still run.

Version-boundary fixtures and CLI/MCP report parity were checked;
no representative LevelPlay game was available. This is static compatibility
coverage, not runtime certification or scene/prefab component support.

- 9.4.1 uses the dictionary `SetGDPRConsents` API and global
  `LevelPlay.OnImpressionDataReady` event.
- 9.5.0, 9.6.0, 9.7.0 and 9.7.1 support singular `SetGDPRConsent` and per-ad
  `OnAdImpressionDataReady`. The older plural setter and global event remain
  callable but receive deprecation guidance. Explicit project aliases remain
  available without certifying official SDK behavior.
- Per-ad revenue subscriptions belong to each ad instance after construction
  and before load/show. Legacy global subscriptions belong before SDK
  initialization. Unproven ordering or partial instance coverage is advisory.
- Revenue forwarding remains optional. Nullable revenue and metadata fields
  are not universally required to be populated. Direct Unity UI mutations in
  revenue handlers need a main-thread boundary; an unrelated dispatcher call
  elsewhere does not establish one.

Unity wrapper versions, native declarations and committed resolver records are
separate evidence. The Network Manager catalog is not a dependency
lock, and a dependency XML `unityversion` is not the Unity wrapper version.
Four-part iOS pod versions are retained; CocoaPods and Swift alternatives do not
prove installed packages or double linking.

For [LevelPlay Unity 9.7.0 and 9.7.1](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/changelog),
the installer can request Unity EDM. Neither the installer script, a scripting
define nor a catalog entry proves installation. The existing EDM4U minimum
does not apply to Unity EDM's independent version line.

On iOS, `LP006` checks the committed LevelPlay postprocessor when either of
these two wrappers has unambiguous Unity EDM evidence, explicitly enabled
Swift integration and a matching `UnityMediationSDK` 9.8.0 declaration.
The `IronSourceSDK` 9.8.0.0 pod is an alternative, not a version conflict.
The main target's `-ObjC` flag alone does not cover UnityFramework. Upgrade
9.7.0 to 9.7.1 or verify an equivalent hook if the framework flag cannot
be confirmed. A modified or missing SDK hook can still warrant review on
9.7.1. No generated Xcode project is required or inspected.

For explicit Android native SDK 9.8.0 evidence, `LP009` can advise reviewing
copied blanket ProGuard keep rules and incompatible explicit Ad Quality pins
outside `[9.12.0,10.0.0)`. Native 9.7.0 already included consumer rules; this is
not a new universal keep-file requirement. Missing or unknown Ad Quality
evidence does not require a separate installation or initialization, and the
Android condition does not impose an iOS minimum. Generated builds and actual
dependency resolution remain outside scope.

See Unity's official [privacy guidance](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/regulation-advanced-settings)
and [impression-level revenue guidance](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/impression-level-revenue-integration).
Scene/prefab components and app-open ads remain excluded.

## Rules

Default severities and confidence behavior below are the profile defaults before policy overrides.

| Rule | Check | Default severity | Status and confidence | Remediation |
| --- | --- | --- | --- | --- |
| `LP001` | Recognized LevelPlay SDK installation evidence exists through direct import or UPM. | Critical | `PASS`/`FAIL`, high confidence. Missing recognized evidence is `FAIL`. | Install the official Unity LevelPlay SDK through one recognized form and retain its evidence under the supplied root. |
| `LP002` | The authoritative LevelPlay SDK version is `9.0.0` or newer. | High | Known below-floor or conflicting versions are high-confidence `FAIL`; missing or malformed authoritative version evidence is low-confidence `UNKNOWN`. | Install or retain LevelPlay SDK `9.0.0+`; keep authoritative package metadata consistent. |
| `LP003` | Direct and UPM LevelPlay installations are not both present. | High | `PASS`/`FAIL`, high confidence. Both forms are `FAIL`. | Remove one installation form and keep a single source of truth. |
| `LP004` | Optional recognized LevelPlay developer-settings assets are parseable when present. | High | Missing settings assets are `PASS` because code-managed configuration is supported; malformed or conflicting recognized assets are high-confidence `FAIL`. | Keep any present LevelPlay settings assets valid and avoid conflicting configuration sources. |
| `LP005` | Required LevelPlay assembly-definition evidence exists and is valid. | High | `PASS`/`FAIL`, high confidence. Missing or malformed assembly definitions are `FAIL`. | Restore the required assembly definition from the official Unity package or direct import. |
| `LP006` | LevelPlay adapter and dependency evidence under the supplied root satisfies the configured network policy. | Medium | Missing policy-required networks, unresolved output, dependency/resolver version conflicts, SDK 9+ with an adapter major below 5, and platform gaps are `WARN`; optional networks that are not installed do not fail the rule; unavailable matrix evidence is low-confidence `UNKNOWN`. | Review adapter metadata and resolver output; manual resolution is allowed, but align concrete versions, adapter compatibility, and platform coverage when evidence is present. |
| `LP007` | Unity editor version is at least `2022.3.62f2`. | High | A parsed version below the protected minimum is high-confidence `FAIL`; missing or malformed project-version evidence is low-confidence `UNKNOWN`. | Upgrade to Unity `2022.3.62f2` or newer. Unity 6 is recommended when practical for current mobile-ad-network support. |
| `LP008` | Android minimum API is at least `24` and target API is at least `36`. | High | A parsed value below policy is high-confidence `FAIL`; missing or automatic target settings are low-confidence `UNKNOWN`. | Set the project Android minimum and target API levels to the configured policy values. |
| `LP009` | Android resolver installation, settings, Jetifier, resolver output and custom Gradle templates. | Medium | Missing resolver or legacy EDM below `1.2.185` is `FAIL`. Missing or conflicting settings and mixed providers are `UNKNOWN`. Incomplete resolver output is `WARN` because manual resolution can be valid. | Verify the active provider and its Jetifier settings. Keep enabled custom Gradle templates present and resolve dependencies when appropriate. |
| `LP010` | iOS deployment target is at least `13.0`; `15.0` or newer is recommended. | Medium | Below `13.0` is high-confidence `FAIL`; `13.0` through `14.x` is high-confidence `WARN`; missing or malformed evidence is low-confidence `UNKNOWN`. | Raise the iOS deployment target to `15.0` or newer when possible. |
| `LP011` | Custom Android manifest ownership and required permission source evidence are compatible. | High | Missing required source evidence remains `FAIL`; committed library declarations or recognized build-hook additions can satisfy permissions. Conditional declarations, merge directives, and unresolved mutations are `WARN`. Existing child-directed applicability is unchanged. | Keep the custom manifest when enabled and provide visible `INTERNET`, `ACCESS_NETWORK_STATE`, and conditional `AD_ID` evidence. If dependency archives supply permissions, review the merged build manually; missing source evidence does not prove a runtime defect. |
| `LP012` | An iOS `NSUserTrackingUsageDescription` value is available under the supplied root when policy requires it. | Medium | iOS settings, source literals, or recognized iOS build/post-process assignments and calls are high-confidence `PASS`; missing source evidence is low-confidence `UNKNOWN`; generated `Info.plist` and Xcode output are not inferred. | Add or review the ATT usage-description value used by the iOS build. |
| `LP013` | One non-placeholder LevelPlay app key is present for Android and iOS, and visible initialization values do not conflict with settings. | Critical | Missing platform keys or visible settings/code conflicts are high-confidence `FAIL`; fields, assignments, and initialization arguments under the supplied root are accepted code/config sources; a recognizable dynamic source proves presence but not its runtime value; unavailable evidence remains low-confidence `UNKNOWN`. | Configure non-placeholder Android and iOS app keys in recognized settings or code/config sources under the supplied root and keep initialization aligned. |
| `LP014` | Every detected LevelPlay ad format has a non-placeholder local fallback ad-unit ID; duplicate IDs across formats or platform slots fail. | High | Missing or invalid local fallback evidence, or duplicate IDs, are high-confidence `FAIL`; Unity settings/assets under the supplied root can provide the fallback; dynamic values alongside a local fallback are high-confidence `WARN`; no detectable format usage is low-confidence `UNKNOWN`. | Keep a local fallback ID for each used format and platform in code or Unity asset/settings evidence under the supplied root. Remote configuration may override it but must not be the only source. |
| `LP015` | Recognized `ShowAd` calls expose meaningful placement arguments when placements are used. | Low | Missing, placeholder, or statically unresolved placement arguments are high-confidence `WARN`; meaningful literal or field-backed arguments are `PASS`; no recognized show usage is low-confidence `UNKNOWN`. | Pass short, stable placement names to `ShowAd` calls and review dynamic placement values manually. |
| `LP016` | LevelPlay initialization exists and has one effective direct call site per platform. | Critical | Missing initialization with recognized SDK evidence is high-confidence `FAIL`; duplicate shared/platform call sites are high-confidence `FAIL`; one shared call or one Android and one iOS call is `PASS`. Missing source/API evidence is low-confidence `UNKNOWN`. | Centralize `LevelPlay.Init` so each supported platform has one effective call site. |
| `LP017` | Requires source-backed guards and owned request/success/failure transitions at every init call. | High | Supports private booleans or unambiguous same-file enum states, pure private guard methods/get-only properties, and same-owner synchronous init/staging helpers with every caller covered. Success establishes completed state; failure restores eligibility. Enum roles require distinct values, not suggestive names. Dynamic state, aliased/ambiguous enum types, side effects and delayed resets warn; absent index/API evidence is `UNKNOWN`. | Guard requests, stage in-progress state before `Init`, then update the same state from SDK success/failure callbacks. |
| `LP018` | Initialization success and failure callbacks are subscribed before every initialization site. | High | Missing callback groups or visible late subscriptions fail. Same-method and bounded multi-hop synchronous helper ordering retain qualified type/file identity. Each visible initialization caller needs coverage; repeated wrapper executions are not mixed. Extra unrelated listeners do not invalidate covered sites; deferred, conditional, ambiguous, or truncated paths remain unresolved and warn. | Subscribe to both initialization callbacks before calling `LevelPlay.Init`. |
| `LP019` | Requires initialization-completion provenance for every observed supported load and ad-object creation. | High | Bounded source proof recognizes registered SDK success callbacks, private synchronous helpers and later callback registrations. Pure private methods/get-only properties may wrap completion-backed private boolean/enum conditions. All writes that admit the operation must originate in completion; enum guards cannot admit the initial or unproven request state. Typed instance `LoadAd()` calls are recognized. Returning from `Init`, names and one safe operation do not certify others. Proven early or unresolved paths warn; missing evidence is `UNKNOWN`. Runtime callback delivery is not verified. | Create ad objects and start loads from initialization success or behind a completion-backed guard; review unresolved callers and state writers. |
| `LP020` | LevelPlay calls avoid obvious background-thread paths and unsafe Unity UI/scene mutation from callbacks. | Low | Normal documented ad lifecycle callbacks are treated as main-thread callbacks; revenue/impression callbacks are treated as background-thread paths, and UI work there without dispatch is high-confidence `WARN`. | Keep LevelPlay calls on Unity's main thread and dispatch UI or scene work from impression-revenue callbacks. |
| `LP021` | A CMP, UMP, custom consent flow, or supported LevelPlay-managed privacy configuration is visible. | High | Visible flow, managed settings, or supported API evidence is high-confidence `PASS`; missing evidence is low-confidence `UNKNOWN`. This does not judge legal sufficiency. | Use one consent owner and apply its result through the supported LevelPlay privacy APIs or documented automatic CMP propagation. |
| `LP022` | Visible consent configuration occurs before `LevelPlay.Init` when source order is applicable. | High | Same-method consent after initialization is high-confidence `FAIL`; same-method consent before initialization is `PASS`; managed LevelPlay/CMP settings are `PASS` without a source call-order claim; cross-method ordering is `WARN`. | Complete custom consent handling before `LevelPlay.Init`; automatic managed consent does not require a user-written ordering path. |
| `LP023` | Deprecated/direct consent mutation, raw consent-string mutation, and multiple consent-flow families are reviewed. | Medium | Supported modern privacy APIs are not treated as unsafe mutation; deprecated setters, raw writes, or conflicting flow families are high-confidence `WARN`. | Prefer the version-supported `LevelPlayPrivacySettings` APIs, keep one consent owner, and avoid raw consent-string mutation. |
| `LP024` | Optional source-controlled privacy URL evidence is reviewed. | Low | Missing URL evidence is `PASS` because the reviewed LevelPlay documentation does not make it a required static setting; explicit non-HTTPS URLs are `WARN`. ATT ownership is reported by `LP012`. | Review any optional privacy URL and keep it HTTPS when the project uses one. |
| `LP025` | Visible COPPA, child-directed, under-age, or age-restricted signals are configured before initialization. | Low | Same-method pre-init audience signals are `PASS`; post-init or cross-method signals are high-confidence `WARN`; missing signals are low-confidence `UNKNOWN` because applicability is project-specific. | If applicable, configure audience signals before `LevelPlay.Init` and keep one source of truth. |
| `LP026` | Used interstitials have the required loaded, load-failed, display-failed, and closed callback subscriptions; displayed and clicked callbacks remain optional. | Medium | Missing required callbacks are high-confidence `FAIL`; missing displayed/clicked callbacks are low-severity `WARN`; no visible interstitial use is low-confidence `UNKNOWN`. | Wire the required interstitial lifecycle callbacks and add displayed/clicked tracking when needed. |
| `LP027` | Used rewarded ads have the required loaded, load-failed, display-failed, and closed callback subscriptions; displayed, clicked, and rewarded callbacks remain optional. | High | Missing required callbacks are high-confidence `FAIL`; missing optional callbacks are low-severity `WARN`; no visible rewarded use is low-confidence `UNKNOWN`. | Wire the required rewarded lifecycle callbacks and review optional tracking/reward events for the product flow. |
| `LP028` | Used banners have reviewable lifecycle callback subscriptions. | Medium | Incomplete banner callback evidence is a `WARN`; missing banner callbacks do not fail because integrations may intentionally use only part of the lifecycle. No visible banner use is low-confidence `UNKNOWN`. | Review banner lifecycle subscriptions and retain only the events required by the integration. |
| `LP029` | LevelPlay callback subscriptions do not duplicate active known events or target unsupported LevelPlay-looking event names. | Medium | Duplicate or unsupported subscriptions are high-confidence `WARN`; no callback evidence is low-confidence `UNKNOWN`; unsubscribes are ignored for duplicate detection. | Register each callback once from a central path and use only events exposed by the API reference. |
| `LP030` | Typed interstitial/rewarded `ShowAd` calls or configured qualified aliases have matching positive readiness guards; placement caps are also reviewed. | Medium | Matches the same ad object through bounded non-overridable predicate methods and read-only property chains, preserving lexical bindings. Guards must immediately lead to the show or transparent private helpers with every caller covered. Intervening work, second shows, effectful arguments, compound predicates and ambiguous entries remain advisory. Independent direct guards retain public entry support. Source must match its indexed fingerprint. Unrelated `ShowAd` methods do not count as SDK shows; placement-bearing paths without `IsPlacementCapped` warn. Runtime readiness and concurrency are not verified. | Check `IsAdReady` immediately before showing the same ad object and check `IsPlacementCapped` when using a placement; review intervening work. |
| `LP031` | Fullscreen load/display failure callbacks have retry or reload evidence. | Medium | Direct helper, scheduled, and statically identifiable event paths are recognized; reflection, arbitrary dynamic event-bus delivery, and runtime behavior remain outside the boundary. | Reload from failure callbacks and use a fixed delay or bounded backoff. |
| `LP032` | Fullscreen retry behavior has visible delay, cap, or backoff evidence. | Medium | Static analysis cannot prove runtime retry limits; missing retry evidence remains `UNKNOWN` because LP031 owns retry existence. | Add a retry cap, fixed delay plus limit, exponential backoff, or a maximum delay clamp. |
| `LP033` | Fullscreen load-failed, display-failed, and closed callbacks reach a load on the matching ad object. | Medium | Bounded same-owner helpers/events and literal/`nameof` Unity Invoke are recognized. Forwarded literals and simple same-file enum values select matching switch/if branches. Matching terminal receiver names must also share the callback's qualified owner and source file; a different owner's namesake field is not proof. Wrong, dynamic or mutated discriminators and runtime-conditional parameter routing do not prove recovery. Missing terminal callback evidence is `UNKNOWN`. | Verify that each terminal callback reaches `LoadAd` on the matching object through a helper, subscriber, or scheduled consumer. |
| `LP034` | Initial LevelPlay loading is staged behind initialization callbacks, guards, or delays. | Low | This is a best-practice advisory and does not prove runtime sequencing. | Start the first load after initialization success and stage later formats behind a guard or delay. |
| `LP035` | Optional impression-data callbacks cover visible ad instances with version-appropriate ordering. | Medium | Global events remain valid on 9.4.1. The reviewed wrappers with per-ad callbacks require instance-specific evidence. Uncertain versions, ordering or coverage are advisory; runtime delivery is not proven. | Subscribe per instance before load/show, or use the legacy global callback before initialization; review deprecation guidance for the detected wrapper. |
| `LP036` | Detected Firebase Analytics, AppsFlyer, and Adjust revenue contracts have canonical event/API and required field evidence. | Low | No detected provider keeps the rule neutral; incomplete provider evidence is advisory because provider delivery, dashboards, and indirect runtime pipelines are not proven. | Forward LevelPlay impression revenue through each detected provider's canonical contract with required value, currency, and network/mediation fields where applicable. |
| `LP037` | LevelPlay revenue handlers avoid direct Unity UI/scene mutation without a recognized main-thread dispatch body. | Low | Nullable payload fields need not all be present; generated code, actual values and runtime callback behavior are outside the boundary. | Preserve useful metadata when available, handle nullable revenue, and dispatch UI/scene work to Unity's main thread. |
| `LP038` | LevelPlay adapter-debug settings are disabled for production. | Medium | Reads LevelPlay settings under the supplied root; it cannot prove which Unity configuration was used for a particular build. | Disable `EnableAdapterDebug` before release unless the release intentionally requires adapter diagnostics. |
| `LP039` | LevelPlay Integration Helper and `ValidateIntegration` diagnostics are not left active unexpectedly. | Low | Static analysis reports settings and API call evidence; it cannot prove whether a call is reachable in a release build. | Use Integration Helper during development, then disable the setting and remove `ValidateIntegration` from release paths. |
| `LP040` | LevelPlay debug, test-suite, and verbose hooks are reviewed for production safety. | Medium | Debug APIs, `LaunchTestSuite`, test-suite metadata, logs, and test literals are heuristic; compile defines, wrappers, and generated/native code may not be visible. | Remove production debug/test hooks or guard them to development-only build paths before release. |

Every non-pass finding includes evidence paths where available, remediation, confidence, and this official documentation link. Pass findings do not require a documentation link. Policy severity overrides affect severity, not status semantics.

LP033 also recognizes direct synchronous callback lambdas/anonymous delegates
and bounded constructor injection of sealed `this` or stable private existing
receivers. A path returning to the original owner's ad can establish reload
evidence; another owner's namesake ad cannot. Async/nested callback bodies,
reassigned references, factories and unresolved runtime routing stay advisory.
Private fields need not be `readonly` when an explicit initializer or supported
single constructor assignment establishes the binding, with no other writes or
reference/address escapes in owner source. Other constructor statements may store
same-typed parameters or primitive literals in fields within the bounded statement
budget; attributed multi-field storage, calls, setters, conversions, repeated stores and conditional bodies remain
unresolved. Non-readonly fields with field/owner
attributes remain unresolved to avoid assuming serializer/injection behavior.
Other lifecycle assignments and unknown construction context do not establish this proof.
Recovery branch discriminators can use same-file `const` fields and bounded
initialized local aliases with supported primitive/enum types. Aliases must remain
in the same method or callback body without mutation/reference escapes. Captured
locals, getters, shadowed names, conditional compilation and over-budget source
remain unresolved; a wrong event value cannot certify reload of the original ad.

LP033 also follows a private field assigned an explicit `new` as the first
statement of private/default-private, parameterless synchronous `void` `Awake` or
`Start`, immediately before a subscription or a direct, uniquely called wiring
method containing only subscription statements. Constructor-injected sealed `this`
listeners retain the subscribed ad's instance through the return path. Exact `new`
receivers need not be sealed. Repeated/escaped entry points, iterator wiring,
`OnEnable`, conditional/factory construction, unsealed `this` listeners and
replacement instances remain advisory. Runtime delivery is not certified.

## Platform Rule Semantics

The platform rules inspect supported Unity project evidence present under the supplied root:

- `LP007` reads `ProjectSettings/ProjectVersion.txt` and compares the Unity editor version using a Unity-aware parser that handles suffixes such as `f2`.
- `LP008` reads recognized Unity Android API settings and reports `UNKNOWN` when Unity leaves the target API automatic or no authoritative value is present.
- `LP009` checks resolver installation, Android settings in `ProjectSettings/GvhProjectSettings.xml` or `ProjectSettings/ExternalDependencyManagerResolverSettings.asset`, Jetifier, resolver output and custom Gradle templates. Resolver output is advisory because a team may resolve dependencies manually before building.
- `LP006` reviews the profile-owned adapter matrix against `requiredNetworks`. Missing optional networks are not failures; required missing networks, concrete dependency/resolver version disagreements, unresolved evidence, and detected platform gaps are advisory warnings.
- `LP010` reads Unity iOS deployment-target settings under the supplied root. It treats `13.0` as the protected minimum and warns below the recommended `15.0` target.
- `LP011` checks the custom main manifest and direct `Assets/Plugins/Android/*.androidlib/AndroidManifest.xml` files. Library metadata cannot substitute for application settings. XML namespaces, removal directives, API-limited permissions, and available importer settings are considered; conditional sources require review. Exact additions in recognized Unity build callbacks or bounded same-type synchronous helpers can satisfy permission evidence. Loose SDK templates, archives, external packages, and generated manifests are not read by this check.
- `LP012` checks iOS settings, source literals, and recognized source assignments/calls in iOS build/post-process paths for `NSUserTrackingUsageDescription`. Generated `Info.plist` and generated Xcode projects are intentionally outside the scanner boundary.
- `LP013` reads parsed LevelPlay settings fields and visible `LevelPlay.Init` or approved legacy initialization arguments. It follows simple field and assignment chains when comparing values, without claiming that runtime environment selection or remote secrets are correct.
- `LP014` recognizes LevelPlay ad-unit constructors and supported creation APIs, not unrelated load/show arguments. It resolves string literals and same-owner literal-backed fields used by those consumers, alongside bounded Unity settings/assets. Unconsumed code fields do not establish coverage or duplicate IDs. Unknown member receivers and mutable values with assignment writes remain review warnings: assignment facts do not prove branch execution. Proven null/placeholder arguments still fail, even when other fallback evidence exists.
- `LP015` recognizes the SDK's `ShowAd` method token from the LevelPlay API reference. It does not require a project-specific placement naming convention and does not infer dashboard placement configuration.
- `LP016` matches the SDK's initialization API reference, including approved policy aliases, and treats one shared call or mutually exclusive Android/iOS call sites as one effective initialization path. It does not prove runtime platform selection or reflection-based calls.
- `LP017` requires fingerprinted source and same-owner private state, not suggestive field/handler names. Pure guard wrappers can return supported boolean or enum comparisons. Private zero-argument synchronous init helpers retain every caller's prefix; staging helpers cannot be shared with unrelated or delayed callers. Enum guards admit only the known initial state, request stores choose a distinct pending value, success chooses a distinct completed value, and failure restores the initial value. Enum declarations must be same-file with unique integral values; aliases, flags, casts, qualified type aliases and uncertain inherited binding remain advisory. Bounded synchronous helpers and direct lambdas can establish callback transitions, but later event handlers cannot own lifecycle resets. Static proof does not establish concurrency safety, every exception path or runtime delivery; `LP018` assesses subscription ordering separately.
- `LP018` matches the SDK's success/failure initialization event symbols and supports instance-style event targets through API member names. Both callback groups must have visible coverage for each initialization site. Source ordering supports up to four synchronous helper hops per endpoint and 64 anchors within the same qualified type/file. Iterator, async, deferred, conditional, shadowed, recursive and ambiguous paths do not establish coverage. Known late subscriptions take precedence over unresolved extra listeners. Static ordering does not prove runtime execution or resolve cross-object/interface dispatch.
- `LP019` matches official `LoadAd` symbols from the API reference, including typed instance targets. Every selected load and ad-object creation needs completion provenance. Supported paths include registered `OnInitSuccess` handlers, direct synchronous lambdas, same-owner private helper chains and handlers registered after completion. Pure private zero-argument methods and get-only properties may wrap completion-backed conditions. Private default-false booleans require all true writes to originate in completion. Private same-file enum guards must exclude the initial value and admit only values whose writes are completion-owned; equality and combined exclusions are supported, without inferring roles from member names. Every caller of a load helper needs proof. Fact-only inputs, arbitrary schedules, cross-owner/interface dispatch, mutable aliases and ambiguous writers remain reviewable; names or returning from `Init` are not completion evidence. This proves bounded completion history, not runtime delivery or a complete reset/concurrency lifecycle.
- `LP020` reports obvious method-name background heuristics and Unity UI/scene calls inside recognized LevelPlay callback handlers, including bounded helper and custom-event paths. It cannot prove actual thread affinity or runtime dispatcher behavior.
- `LP021` recognizes CMP/UMP/custom consent-flow tokens and the SDK 9+ privacy API reference. It reports source evidence only and does not certify consent UX, regional coverage, or legal compliance.
- `LP022` compares consent and initialization locations only when both are visible in the same source method. Cross-method execution is intentionally a warning rather than an inferred pass or failure.
- `LP023` warns on supported consent setters, raw consent-string assignments/fields/literals, and multiple recognizable flow families. It does not decide which consent provider is authoritative.
- `LP024` checks source-controlled privacy URL settings or privacy-context URL literals and direct ATT request tokens. Generated `Info.plist`, generated Xcode projects, native binaries, and runtime ATT behavior are outside the static boundary.
- `LP025` recognizes audience and age-signal API names, fields, assignments, and literals. Missing signals are not treated as a legal or product failure because applicability depends on the app and audience.
- `LP026` and `LP027` use the normalized SDK API reference to match format-specific instance or static callback subscriptions. Shared method names alone do not mark another ad format as used; a format-specific receiver/type token is also required.
- `LP028` treats banner lifecycle coverage as advisory and does not fail when optional banner events are absent.
- `LP029` groups active known subscriptions by event target to detect duplicates and compares LevelPlay-looking targets against the normalized API reference to identify unsupported event names. Unsubscribe expressions are excluded from duplicate evidence.
- `LP030`-`LP034` use the SDK 9+ API reference to evaluate fullscreen readiness, failure retry/reload, bounded backoff, terminal reload signaling, and staged loading. LP030 requires the matching ad object and a positive readiness path; wrapper proof requires a simple returned predicate, not merely a readiness-looking method name. LP033 traces owner-scoped helper/event/Invoke paths to the matching object load, including unique explicit interface implementations on proven receivers when the declared contract and signature match. Routing must return to the originally subscribed instance; a flag without connected scheduling remains review evidence, not proof. LP031/LP032 retry heuristics are separate. Reflection, ambiguous contracts, cross-owner event buses, and runtime scheduling remain advisory.
- `LP033` also follows a single synchronous anonymous subscriber on a private field-like custom event when registration precedes the SDK callback in the same proven startup block. Direct and `Invoke` event calls retain signal values and the original ad instance. Several inert startup subscriptions may follow receiver construction before wiring; effectful setup, custom accessors, event replacement/removal/reference escapes and unrelated registration methods remain unresolved. This does not broaden LP031/LP032's retry heuristics.
- `LP035`-`LP037` use the SDK 9+ impression-data callback reference plus the LevelPlay-owned Firebase/AppsFlyer/Adjust inventory. Revenue payload and thread/UI evidence can follow bounded helper and event paths, while provider forwarding remains project-wide because analytics calls do not need to be lexically inside a LevelPlay callback. Missing provider forwarding is only actionable when revenue intent is visible; no provider or no intent is neutral.
- `LP038` reads parsed LevelPlay settings fields for adapter debugging. It is an advisory release check and does not inspect Unity's generated build output.
- `LP039` uses the API reference's `DebugApi` symbols, including `LevelPlay.ValidateIntegration`, together with the serialized Integration Helper setting. Static analysis cannot prove reachability or build configuration.
- `LP040` combines API-backed diagnostic calls with conservative debug/test/verbose log and literal heuristics. A guarded finding remains a warning because static syntax analysis cannot prove the final release path.
- Callback handler UI and scene safety remains owned by `LP020`; these callback rules do not attempt to prove runtime callback delivery or thread affinity.

The default platform thresholds are policy-protected. Local policy may raise them, but invalid or weaker overrides are ignored and produce a policy diagnostic. SKAdNetwork identifier validation is outside the current profile and is not claimed by `LP012`.

The platform settings and resolver workflow align with Unity's [LevelPlay developer tools](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/developer-tools) guidance. These rules do not replace Unity, EDM4U, Gradle, CocoaPods, or Xcode validation.

### LP004 Settings Semantics

`LP004` parses recognized serialized settings assets instead of treating a filename or root marker as sufficient evidence. Developer settings are optional because the documented SDK also supports code-managed initialization. When an asset is present, the parser validates its recognized root, required fields for that asset type, and known booleans such as `EnableIronsourceSDKInitAPI`, `EnableAdapterDebug`, and `EnableIntegrationHelper`; unknown serialized fields are tolerated for forward compatibility. App-key coverage remains the responsibility of `LP013`.

When more than one recognized settings asset is present, the scanner compares shared nonempty field values. Conflicting values fail `LP004` and include the settings paths for review. This is a structural check only: app-key quality, platform-specific credential correctness, initialization behavior, and runtime consent behavior are separate rules. The expected fields follow Unity's [LevelPlay developer tools](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/developer-tools) and [LevelPlay Unity documentation](https://docs.unity.com/grow/levelplay/sdk/unity).

## Adapter Matrix

LevelPlay reports include a profile-owned adapter matrix when matrix evidence is available. Matrix rows describe only static evidence present under the supplied root:

| Status | Meaning |
| --- | --- |
| `missing` | No recognized adapter evidence was found for the network. |
| `resolved` | Resolver evidence under the supplied root contains matching adapter evidence. This does not prove that Unity, Gradle, CocoaPods, or a device resolved it. |
| `needs-resolution-evidence` | Adapter or dependency evidence exists, but resolver output was not found under the supplied root. |
| `conflict` | Static adapter, dependency/resolver, or SDK 9+/adapter-major compatibility evidence conflicts. |
| `platform-gap` | The project contains evidence for a platform, but the detected adapter has no matching dependency evidence for that platform. |

The matrix can include installed adapter identifiers, Android/iOS version strings, dependency metadata, resolver evidence, platform-gap status, compatibility-conflict metadata, and source paths. Dynamic ranges remain static evidence; the CLI does not resolve them. A version conflict includes multiple concrete versions on one platform, disagreement between dependency metadata and resolver output, and the documented LevelPlay 9+ adapter-major floor. The adapter-major check is intentionally conservative and does not claim that a concrete adapter is runtime-compatible; Unity's Integration Helper remains the authoritative runtime verification path.

Helix is optional. Its LevelPlay adapter files use the Voodoo name, so
`voodoo` and `helix` share one `helix` row. The Android adapter is
`com.unity3d.ads-mediation:voodoo-adapter`. On iOS the matrix recognizes
the LevelPlay Voodoo Swift package's `VoodooAdapter` product and the legacy
`IronSourceVoodooAdapter` pod. In a paired declaration, a Swift replacement
at `5.7.0` and its pod at `5.7.0.0` are equivalent. The Unity adapter package
version and the partner SDK (`VoodooAdn`) are not native adapter versions.

## Static Boundary

The profile is source inspection only. It checks visible LevelPlay callback subscriptions, initialization/load call patterns, and consent/privacy/audience source patterns, but it does not validate runtime callback delivery, loading/showing behavior, legal consent sufficiency, dashboard configuration, network APIs, generated Unity builds, final Gradle dependency resolution, Xcode output, native output, emulator/device behavior, or runtime logs. It does not modify the Unity project. Missing generated evidence may therefore be `UNKNOWN` rather than proof of a runtime failure.

The profile is selected explicitly with:

```bash
easy-ads-validator scan ./MyUnityProject --mediation levelplay --profile levelplay-unity --format markdown
easy-ads-validator scan ./MyUnityProject --profile levelplay-unity --format json --summary-only
```

The default profile remains `max-unity` for existing invocations.

LevelPlay callback, loading, retry, terminal-reload, and revenue rules use the same static-analysis boundary as MAX: direct SDK API references are preferred, while bounded helper/event paths can be recognized when the source index proves the relationship. Reflection, dynamic delegates, remote-only configuration, generated build output, and runtime callback delivery remain review items rather than claims of proof.

## Finding documentation links

Non-passing findings include an official topic link alongside their recommendation. Links are bundled constants, not fetched during scans. Rule-specific remediation takes precedence over fallback guidance; statuses, severities, and evidence checks are unchanged by this mapping.

| Rules | Official reference |
| --- | --- |
| `LP001`, `LP005`, `LP007`, `LP008`, `LP010`, `LP011`, `LP013`, `LP016`-`LP019` | [Package integration and initialization](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/package-integration) |
| `LP002`, `LP003` | [Migration to SDK 9+](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/migrate-to-9-0-0) |
| `LP004`, `LP009`, `LP038` | [Developer settings and dependency resolution](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/developer-tools) |
| `LP006` | [Mediated networks](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/mediation-networks) |
| `LP012` | [iOS privacy and ATT](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/ios-privacy-settings-configurations) |
| `LP021`-`LP023`, `LP025` | [Consent and audience APIs](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/regulation-advanced-settings) |
| `LP024` | [Privacy settings overview](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/regulations-index) |
| `LP026` | [Interstitial callbacks](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/interstitial-integration) |
| `LP027` | [Rewarded callbacks](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/rewarded-ad-integration-package) |
| `LP028` | [Banner and MREC callbacks](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/banner-integration) |
| `LP014`, `LP015`, `LP029`-`LP034` | [Ad formats](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/ad-formats-index), selecting the format actually used |
| `LP020`, `LP035`-`LP037` | [Impression revenue and callback threading](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/impression-level-revenue-integration) |
| `LP039` | [Integration Helper](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/integration-helper) |
| `LP040` | [Integration test suite](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/integration-test-suite) |

References reviewed on 2026-10-07. Unity updates these pages independently of this tool; select APIs supported by the installed SDK rather than copying the newest example into every SDK 9+ project. In particular, the consent page distinguishes 9.3-and-earlier, 9.4, and 9.5 APIs, and the current revenue page describes SDK 9.5+ per-ad impression events. A documentation link does not establish scanner support for every API on that page. Cross-format checks use an index rather than assuming interstitial behavior applies to banners or rewarded ads. Thread-related findings link to the impression callback caveat; that does not mean every LevelPlay callback runs in the background. External guidance may include manual runtime steps, but this validator never performs them.
