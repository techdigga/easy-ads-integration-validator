# Documentation

Easy Ads Integration Validator checks Unity projects using AppLovin MAX, LevelPlay, or CloudX. This documentation targets version `1.5.1`. Install the [CLI](https://www.nuget.org/packages/EasyAdsIntegrationValidator) and optional [MCP server](https://www.nuget.org/packages/EasyAdsIntegrationValidator.Mcp) from NuGet. See [release notes](https://github.com/techdigga/easy-ads-integration-validator/releases) for changes.

## Guides

| Guide | Use it for |
| --- | --- |
| [Quickstart](quickstart.md) | Install/update, scan with any profile, review one finding, rescan, and connect optional MCP tools. |
| [Configuration](configuration.md) | Customize supported policy thresholds, required networks, aliases, and report detail. |
| [SDK Compatibility](sdk-compatibility.md) | Compare policy floors, discrete reviewed wrappers, native references, and exclusions. |
| [MAX Unity Profile](max-unity-profile.md) | Review MAX validation areas, evidence, matrices, official SDK documentation, and static-analysis limits. |
| [LevelPlay Unity Profile](levelplay-unity-profile.md) | Review LevelPlay validation areas, evidence, matrices, official SDK documentation, and static-analysis limits. |
| [CloudX Unity Profile](cloudx-unity-profile.md) | Review CloudX validation areas, evidence, matrices, official SDK documentation, and static-analysis limits. |
| [Agent Contract](agent-contract.md) | Feed compact or full reports to Codex, Claude, or another coding agent safely. |
| [JSON Report Schema](schemas/audit-report.schema.json) | Validate stable machine-readable reports in CI and agent workflows. |
| [Verify your installation](artifact-verification.md) | Check package IDs, installed versions, and command paths. |

## Recommended Workflow

1. Install the `EasyAdsIntegrationValidator` .NET tool.
2. Run a compact JSON scan for quick triage.
3. Read the critical and high-severity findings first.
4. Request full evidence only for findings you need to investigate.
5. Review changes through your normal development process and rerun the scan.

The optional `EasyAdsIntegrationValidator.Mcp` package exposes the same read-only scan and report workflow to local Codex, Claude, and other MCP clients. The validator remains deterministic and does not silently modify Unity files.

Select matching values for CLI `--mediation` / `--profile` or MCP `scan_project` fields:

| Unity SDK | Mediation | Profile |
| --- | --- | --- |
| AppLovin MAX (default) | `max` | `max-unity` |
| Unity LevelPlay | `levelplay` | `levelplay-unity` |
| CloudX | `cloudx` | `cloudx-unity` |

Follow the [MCP setup and four-tool walkthrough](agent-contract.md#mcp-onboarding) for client configuration and compact-first requests. Use the same profile with `get_rule_docs`. Read coverage/exclusions as well as findings; see the [quickstart](quickstart.md#4-interpret-one-finding) for status interpretation.

## Public Scope

The current package supports Unity projects using AppLovin MAX by default, or explicit `levelplay-unity` and `cloudx-unity` profiles. See the [SDK compatibility catalog](sdk-compatibility.md) for minimums and explicitly reviewed evidence; minimums do not certify all newer SDK behavior. It does not run Unity, builds, devices, runtime logs, dashboard APIs, callback delivery, or legal compliance checks. It does inspect source-level callback wiring, load ordering, and obvious thread/UI risks. `WARN` and `UNKNOWN` findings are review prompts, not runtime certification. Each profile guide links to the corresponding official SDK documentation.

## Support

Use the [GitHub issue tracker](https://github.com/techdigga/easy-ads-integration-validator/issues) for reproducible product issues. For security concerns, follow [SECURITY.md](../SECURITY.md).
