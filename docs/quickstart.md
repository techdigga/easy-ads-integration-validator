# Quickstart

Install, scan, review one finding, then rescan. No Unity build or AI client is
required. The validator reads project files; it does not modify game code.

## 1. Install Or Update

NuGet tool installation requires a **.NET SDK**, not only a runtime. See
[supported .NET versions](../README.md#supported-versions) and the
[mediation SDK compatibility guide](sdk-compatibility.md). Check your environment:

```text
dotnet --list-sdks
dotnet --list-runtimes
```

Install the [CLI from NuGet](https://www.nuget.org/packages/EasyAdsIntegrationValidator)
using macOS Terminal or Windows PowerShell. Choose one block.

```text
# First installation
dotnet tool install --global EasyAdsIntegrationValidator --version 1.5.1
easy-ads-validator --version
```

```text
# Or update an existing installation
dotnet tool update --global EasyAdsIntegrationValidator --version 1.5.1
easy-ads-validator --version
```

The [MCP server](https://www.nuget.org/packages/EasyAdsIntegrationValidator.Mcp)
is optional. Keep its version aligned with the CLI.
[Verify your installation](artifact-verification.md) or read the
[release notes](https://github.com/techdigga/easy-ads-integration-validator/releases).

## 2. Scan Your Unity Project

Use the project root containing `Assets`, `Packages` and `ProjectSettings`, not
an exported Android/iOS build. Choose **one** profile below. Replace example
paths; keep quotes around paths containing spaces. `--out` is a directory and
avoids interactive output prompts. Use a location outside the Unity project.

```bash
# AppLovin MAX (default)
easy-ads-validator scan "/path/to/unity-project" --format markdown,json --out "./audit-before"
# Unity LevelPlay
easy-ads-validator scan "/path/to/unity-project" --mediation levelplay --profile levelplay-unity --format markdown,json --out "./audit-before"
# CloudX
easy-ads-validator scan "/path/to/unity-project" --mediation cloudx --profile cloudx-unity --format markdown,json --out "./audit-before"
```

Windows PowerShell example (append the same profile options for LevelPlay/CloudX):

```powershell
easy-ads-validator scan "C:\Projects\My Unity Game" --format markdown,json --out "$HOME\audit-before"
```

Compact reports are the default. For rule coverage and limitations, see the
[MAX](max-unity-profile.md), [LevelPlay](levelplay-unity-profile.md) or
[CloudX](cloudx-unity-profile.md) guide.

## 3. Open The Reports

The output directory contains `ads-audit-report.md` for review and
`ads-audit-report.json` for tools. Relative output paths are relative to the
terminal's current directory. Open Markdown with your editor or default app:

```bash
# macOS, using the output directory from the examples above
open "./audit-before/ads-audit-report.md"
```

```powershell
# Windows PowerShell
Invoke-Item "$HOME\audit-before\ads-audit-report.md"
```

For JSON on stdout instead of files, use `--format json` without `--out`. Use
`--format sarif --out "./audit-sarif"` for a SARIF consumer.

## 4. Interpret One Finding

Start with failures, then warnings and unresolved evidence. A higher score is
better, but it is a triage aid, not a certificate that ads work.

| Status | What to do |
| --- | --- |
| `FAIL` | Inspect the reported evidence and address the detected integration problem. |
| `WARN` | Review the recommendation; project-specific handling may already be valid. |
| `UNKNOWN` | Supply or inspect missing evidence; do not assume the integration is broken. |
| `INTERNAL_WARN` | Read diagnostics: this rule could not complete normally. |
| `PASS` | The static check found sufficient evidence, not proof of runtime behavior. |

For adapter findings, [read the network matrix](configuration.md#reading-dependency-evidence)
before changing dependencies. Compare Android and iOS separately and check
whether the report found a declaration or a committed resolver record.

| Exit code | Meaning |
| --- | --- |
| `0` | Scan completed without findings meeting the configured failure threshold. |
| `1` | Findings met the threshold; the report can still be valid. |
| `2` | Invalid input, a partial scan or cancellation; inspect diagnostics and coverage. |
| `3` | Unexpected failure. |

`--fail-on` controls the threshold; it does not change the evidence. A partial
scan may skip oversized files or hit another budget. Resolve the coverage gap
before drawing conclusions, even when individual findings pass.

## 5. Review A Correction And Rescan

Sanitized example: `MAX033` reports that the initialization callback is
subscribed too late. Open the cited game code and check the call order, including
any helper methods. Follow the finding's remediation and official documentation
link. If the subscription really follows initialization, move it before the
initialization call while preserving single registration and the existing guard.
If the result is `UNKNOWN`, inspect the unresolved path first; do not reorder
working code solely to satisfy a heuristic.

Make the smallest reviewed change yourself, then repeat the same command,
profile and policy with `--out "./audit-after"` (Windows: `"$HOME\audit-after"`).
Compare the finding's status, evidence and diagnostics with the earlier report.
A remaining warning needs investigation, not a lower threshold to hide it.

The validator's recommendations are deterministic rule guidance. AI-generated
patches are separate proposals: review them and approve changes explicitly.
Neither a passing report nor a proposed fix verifies runtime ad serving,
dashboard configuration, generated builds, analytics delivery or legal compliance.

## 6. Optional: Review With Codex Or Claude

You can give compact JSON to an AI tool, or install the optional MCP server for
targeted retrieval. Follow [MCP setup and the four-tool walkthrough](agent-contract.md#mcp-onboarding).
Review reports before sharing: redaction is heuristic and may leave source,
identifiers, secrets or private paths. Do not send an entire project by default.

Example request after registering the server:

> Scan this Unity project with its selected mediation profile. Read the compact
> summary, then retrieve only the most important finding and its rule docs.
> Separate proven issues from uncertainty. Suggest a minimal correction with
> evidence and the official documentation link. Do not edit files without approval.

## Troubleshooting

- **Command not found:** add the global tools directory to the current shell's
  PATH, then configure it persistently in your shell/user environment if needed:

  ```bash
  # macOS
  export PATH="$PATH:$HOME/.dotnet/tools"
  ```

  ```powershell
  # Windows PowerShell
  $env:PATH = "$env:PATH;$env:USERPROFILE\.dotnet\tools"
  ```

- **Compatible SDK not found during install/update:** inspect `dotnet --list-sdks`.
  A `global.json` in the current or parent directory can select an unavailable
  SDK. Run installation from a directory outside that checkout; do not modify
  the game's SDK policy just to install the tool.
- **Missing runtime/framework:** compare the launch error with
  `dotnet --list-runtimes`. Install a supported runtime matching the executable's
  architecture. On macOS, avoid
  mixing ARM64 and Intel .NET installations; check `dotnet --info`.
- **Slow or incomplete scan:** append `--verbose` to the same scan command for
  progress on stderr. Inspect diagnostics, skipped files and performance data;
  a filtered project copy cannot establish full-project acceptance.
- **Policy or unresolved values:** see [configuration](configuration.md) before
  changing limits or overrides. Preserve uncertainty when values exist only at
  runtime; do not invent local evidence.
