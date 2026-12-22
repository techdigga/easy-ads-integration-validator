# SDK Compatibility

Policy floors and explicitly reviewed evidence for the three Unity mediation profiles. These are static-analysis references, not runtime certification. Local policy overrides may change thresholds but do not establish new reviewed SDK semantics.

<!-- compatibility:catalog:start -->
| Unity mediation SDK | Minimum SDK policy | Minimum Unity policy | Explicitly reviewed wrappers |
| --- | --- | --- | --- |
| MAX Unity | 8.6.0 | 2022.3.62f2 | 8.6.4, 8.6.5, 8.6.6, 8.6.7, 8.7.0, 8.7.1, 9.7.1 |
| Unity LevelPlay | 9.0.0 | 2022.3.62f2 | 9.4.1, 9.5.0, 9.6.0, 9.7.0, 9.7.1 |
| CloudX Unity | 4.10.0 | 2022.3.62f2 | 4.10.0, 4.12.0, 4.13.0, 4.13.1, 4.14.0, 4.14.1, 4.14.2 |

Reviewed wrappers are discrete evidence sets, not continuous ranges or upper bounds. Meeting a policy floor does not certify later SDK behavior. Unity wrapper and native dependency versions are separate; unreviewed evidence retains uncertainty.

## MAX Unity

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

## Unity LevelPlay

Selection: `--mediation levelplay --profile levelplay-unity`.

Unity wrappers, native declarations and resolver records are selected independently. A Network Manager catalog is not a dependency lock; no native version is inferred from the wrapper alone.

## CloudX Unity

Selection: `--mediation cloudx --profile cloudx-unity`.

Expected core declarations are not observed resolution. Native behavior requires matching, selected-platform evidence; Unity and iOS core version numbers differ.

| Unity wrapper | Android native reference | iOS native reference |
| --- | --- | --- |
| 4.10.0 | 4.10.0 | 3.11.0 |
| 4.12.0 | 4.12.0 | 3.12.0 |
| 4.13.0 | 4.13.0 | 3.13.0 |
| 4.13.1 | 4.13.1 | 3.13.0 |
| 4.14.0 | 4.14.0 | 3.14.0 |
| 4.14.1 | 4.14.0 | 3.14.0 |
| 4.14.2 | 4.14.1 | 3.14.0 |

## Exclusions

- No app-open validation or scene/prefab inspection.
- No dashboard/API checks, generated build inspection, runtime ad serving or analytics delivery verification.
- No automatic project edits or legal compliance certification.
- CloudX advanced loading/arbitration paths retain explicit coverage limitations.
<!-- compatibility:catalog:end -->

## Reviewing an SDK upgrade

- [MAX](max-unity-profile.md#reviewed-sdk-versions): 8.7.1 declares the iOS core
  through both CocoaPods and Swift Package Manager. With 9.7.1, check that Swift
  resolution is enabled instead of adding a missing pod.
- [LevelPlay](levelplay-unity-profile.md#reviewed-sdk-versions): for 9.7.0 and
  9.7.1 using Unity EDM and Swift, check the UnityFramework linker settings
  separately from the main target.
- [CloudX](cloudx-unity-profile.md#network-and-revenue-reports): the reviewed
  4.14 wrappers use Swift Package Manager for the iOS core. On Android, compare
  any required x86_64 add-on with the native core, not the Unity wrapper.

See [reading dependency evidence](configuration.md#reading-dependency-evidence)
before interpreting adapter versions or missing resolution records.
