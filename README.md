# Easy Ads Integration Validator

### Find Unity mediation gaps before they become build failures, lost revenue, or release surprises.

Easy Ads Integration Validator is a local, read-only static analysis tool for Unity game development teams using AppLovin MAX, Unity LevelPlay, or CloudX ad mediation. It checks the project files under a supplied Unity project root and produces evidence-based reports for developers, CI, Codex, Claude, and compatible coding agents.

**One scan. Clear evidence. Faster fixes.**

[Quickstart](docs/quickstart.md) | [SDK compatibility](docs/sdk-compatibility.md) | [MCP setup](docs/agent-contract.md#mcp-onboarding) | [Documentation](docs/index.md) | [Release notes](https://github.com/techdigga/easy-ads-integration-validator/releases)

## Why Teams Use It

- Check mediation setup without opening Unity or building the game.
- Find missing SDK files, adapters, dependencies, privacy settings, callbacks, and ad lifecycle wiring.
- See each result's status, severity, confidence, evidence, remediation, and limitations.
- Use compact JSON in CI or provide focused report evidence to an AI coding tool.
- Keep scans deterministic, local, read-only, and independent of dashboard APIs.

## What It Validates

All profiles share the same report format and static-analysis boundaries, with profile-specific coverage. See the [SDK compatibility catalog](docs/sdk-compatibility.md) for reviewed evidence and exclusions. Static fixture coverage is not representative LevelPlay or CloudX game acceptance.

| Area | Coverage examples |
| --- | --- |
| SDK setup | Assets or UPM installation, duplicate installs, supported versions, assembly definitions, settings, and app keys. |
| Dependencies | Google EDM4U and Unity EDM settings, Android resolver output, CocoaPods and Swift Package Manager declarations, and the [ad network matrix](docs/configuration.md#reading-dependency-evidence). |
| Privacy | Consent flow, privacy URL, ATT-related ownership, age signals, and conflicting direct consent configuration. |
| Platform readiness | Unity version, Android API levels, Gradle/resolver settings, manifest signals, and iOS deployment evidence. |
| Ad configuration | App IDs, SDK keys, ad units, duplicate IDs, placement tracking, and local fallback values for remote configuration. |
| Initialization | Initialization call sites, singular guards, callback subscriptions, state handling, and load ordering. |
| Ad lifecycle | Readiness checks, show/load callbacks, terminal-path recovery, banner refresh, retries, and backoff delays. |
| Events and revenue | Impression, click, display, paid-revenue, analytics forwarding, expected payload fields, and background-callback UI risks. |
| Production safety | Debug settings, diagnostic tools, production flags, and unsafe UI work in background callbacks. |

## Supported Profiles

### AppLovin MAX

The default profile for Unity MAX projects.

```bash
easy-ads-validator scan /path/to/unity-project
```

MAX validation covers direct or UPM installation, plugin version, settings, platform configuration, keys, ad units, initialization, consent, callbacks, loading, retry behavior, revenue, analytics, adapters, dependencies, and production safety.

Details: [MAX Unity profile](docs/max-unity-profile.md).

### Unity LevelPlay

The LevelPlay profile inspects Unity LevelPlay integrations.

```bash
easy-ads-validator scan /path/to/unity-project --mediation levelplay --profile levelplay-unity
```

LevelPlay validation covers direct or UPM installation, SDK version, settings, platform configuration, app keys, ad units, initialization, consent, callbacks, loading, retry behavior, revenue, analytics, adapters, dependencies, and production safety.

Details: [LevelPlay Unity profile](docs/levelplay-unity-profile.md).

### CloudX

The CloudX profile inspects Unity CloudX integrations; unreviewed wrapper evidence retains compatibility-review guidance.

```bash
easy-ads-validator scan /path/to/unity-project --mediation cloudx --profile cloudx-unity
```

CloudX validation covers SDK and platform setup, keys, ad units, initialization, privacy, adapters, dependencies, callbacks, recovery, revenue, and production safety for standalone interstitial, rewarded, banner, and MREC flows. Advanced arbitration and unsupported formats retain explicit coverage limits.

Details: [CloudX Unity profile](docs/cloudx-unity-profile.md).

## Supported Versions

The tool runs on .NET `8`, `9`, or `10`. Profile policy and review evidence:

<!-- compatibility:summary:start -->
| Unity mediation SDK | Minimum SDK policy | Minimum Unity policy | Explicitly reviewed wrappers |
| --- | --- | --- | --- |
| MAX Unity | 8.6.0 | 2022.3.62f2 | 8.6.4, 8.6.5, 8.6.6, 8.6.7, 8.7.0, 8.7.1, 9.7.1 |
| Unity LevelPlay | 9.0.0 | 2022.3.62f2 | 9.4.1, 9.5.0, 9.6.0, 9.7.0, 9.7.1 |
| CloudX Unity | 4.10.0 | 2022.3.62f2 | 4.10.0, 4.12.0, 4.13.0, 4.13.1, 4.14.0, 4.14.1, 4.14.2 |

Reviewed wrappers are discrete evidence sets, not continuous ranges or upper bounds. Meeting a policy floor does not certify later SDK behavior. Unity wrapper and native dependency versions are separate; unreviewed evidence retains uncertainty.
<!-- compatibility:summary:end -->

See the [SDK compatibility catalog](docs/sdk-compatibility.md) for native references and exclusions.

These are validator policy floors, not guarantees about every SDK/platform combination. Confirm compatibility in the official [MAX Unity documentation](https://developers.applovin.com/en/max/unity/overview/integration/), [LevelPlay Unity documentation](https://docs.unity.com/grow/levelplay/sdk/unity), and [CloudX Unity documentation](https://docs.cloudx.io/en/unity/integration).

## AI-Friendly By Design

- Compact JSON keeps the first agent response small.
- Full reports provide targeted files and lines for investigation.
- The optional MCP server exposes local scan, summary, finding, and rule-documentation tools.
- Stable rule IDs let agents retrieve only the evidence needed for the next decision.
- Deterministic reports let Codex, Claude, and compatible agents explain findings and propose fixes without replacing the validator.

Typical workflow:

1. Run a compact JSON scan.
2. Give the report to Codex or Claude, or use the MCP server.
3. Ask for an explanation and a minimal fix plan.
4. Apply changes through the normal development workflow.
5. Scan again to confirm the static evidence changed.

The validator does not modify Unity projects automatically.

## Install

Get the [CLI](https://www.nuget.org/packages/EasyAdsIntegrationValidator) and optional [MCP server](https://www.nuget.org/packages/EasyAdsIntegrationValidator.Mcp) from NuGet. The CLI is all you need to run scans.

NuGet tool installation requires a .NET SDK, not only a runtime. Use the .NET 10 SDK with runtime 10.0.16 or a later 10.0 patch. The tools retain .NET 8 and 9 compatibility assets, but those runtimes are [out of Microsoft support](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core). See the [quickstart](docs/quickstart.md) for runtime and PATH troubleshooting.

**First install**

```bash
dotnet tool install --global EasyAdsIntegrationValidator --version 1.5.1
easy-ads-validator --version
```

**Update an existing installation**

```bash
dotnet tool update --global EasyAdsIntegrationValidator --version 1.5.1
easy-ads-validator --version
```

See [Verify your installation](docs/artifact-verification.md) to check package IDs, versions, and command paths.

## First Scan

The default command scans a Unity project with the MAX profile:

```bash
easy-ads-validator scan /path/to/unity-project
```

Windows PowerShell:

```powershell
easy-ads-validator scan "C:\Projects\My Unity Game"
```

The scan is read-only and does not require Unity to be installed or open.

## Reports

Markdown is the default human-readable output:

```bash
easy-ads-validator scan /path/to/unity-project --format markdown
```

Use compact JSON for CI and agents:

```bash
easy-ads-validator scan /path/to/unity-project --format json --report-detail compact
```

Write both formats to a directory:

```bash
easy-ads-validator scan /path/to/unity-project --format markdown,json --out audit-report
```

Use SARIF for GitHub Code Scanning or compatible CI systems:

```bash
easy-ads-validator scan /path/to/unity-project --format sarif --out audit-report
```

Use full evidence when investigating a finding:

```bash
easy-ads-validator scan /path/to/unity-project --format markdown,json --out audit-report --include-passes --report-detail full
```

Reports redact common credential-shaped values, but redaction is heuristic rather than a complete secret scanner. Review reports before sharing them.

## CI And MCP

Gate CI on high-severity failed findings:

```bash
easy-ads-validator scan "$UNITY_PROJECT" --format json --report-detail compact --fail-on high
```

| Exit code | Meaning |
| --- | --- |
| `0` | Scan completed without a failed finding at the configured threshold. |
| `1` | Scan completed with a failed finding at the configured threshold. |
| `2` | Input/configuration was invalid or the scan was partial. |
| `3` | Unexpected internal tool error. |

For Codex, Claude, or another MCP client, install the optional server at the same version as the CLI:

```bash
dotnet tool install --global EasyAdsIntegrationValidator.Mcp --version 1.5.1
easy-ads-validator-mcp --version
```

Already installed? Use `dotnet tool update --global EasyAdsIntegrationValidator.Mcp --version 1.5.1` instead. Follow [MCP setup](docs/agent-contract.md#mcp-onboarding) to register the local stdio server. It uses the same deterministic validator, does not call an LLM, and does not modify Unity files.

## Configuration

Use a local JSON policy for supported project-specific thresholds and requirements:

```bash
easy-ads-validator scan /path/to/unity-project --policy examples/ads-audit.json
```

See [Configuration](docs/configuration.md) and the [sample policy](examples/ads-audit.json).

## Boundaries

This is static repository inspection, not build or runtime certification. It does not:

- Query mediation, analytics, Apple, Google, or other dashboards/APIs.
- Run Unity, Gradle, Xcode, emulators, simulators, devices, or game builds.
- Prove that an ad loads, displays, earns revenue, or invokes a callback at runtime.
- Verify waterfalls, bidding, server-side reporting, or account configuration.
- Certify GDPR, ATT, TCF, COPPA, or other legal/privacy compliance.
- Modify the Unity project automatically.

`WARN` and `UNKNOWN` findings are review signals. Read the confidence, evidence, remediation, and limitations in the report.

## Documentation

- [Documentation index](docs/index.md)
- [Quickstart](docs/quickstart.md)
- [Configuration](docs/configuration.md)
- [MAX Unity profile](docs/max-unity-profile.md)
- [LevelPlay Unity profile](docs/levelplay-unity-profile.md)
- [CloudX Unity profile](docs/cloudx-unity-profile.md)
- [MCP agent contract](docs/agent-contract.md)
- [Verify your installation](docs/artifact-verification.md)

## Troubleshooting

- **Command not found:** add `$HOME/.dotnet/tools` on macOS/Linux or `%USERPROFILE%\.dotnet\tools` on Windows to `PATH`, then open a new shell.
- **Unsupported profile:** use matching pairs `max/max-unity`, `levelplay/levelplay-unity`, or `cloudx/cloudx-unity`.
- **Unexpected `UNKNOWN` results:** confirm the supplied path is the Unity project root and that SDK, settings, resolver, and integration files are present below it.
- **Partial scan:** review `summary.isPartial`, then rerun with appropriate scan limits before using the result as a gate.
- **Remaining runtime or build issue:** use the normal Unity, platform, mediation, and dashboard workflows; this CLI cannot perform those checks.

## Support And Security

Open reproducible product issues in the [GitHub issue tracker](https://github.com/techdigga/easy-ads-integration-validator/issues). Include the tool version, operating system, command shape, exit code, and a redacted report excerpt. Do not upload private Unity projects, credentials, SDK keys, or personal data.

For suspected vulnerabilities or private-data exposure, follow [SECURITY.md](SECURITY.md).

## License

Apache-2.0. See [LICENSE](LICENSE).
