<a id="artifact-verification"></a>

# Verify Your NuGet Installation

Install the tools from NuGet. GitHub hosts the
[release notes](https://github.com/techdigga/easy-ads-integration-validator/releases).
Use the [quickstart](quickstart.md) for the CLI and
[MCP setup](agent-contract.md#mcp-onboarding) for the optional server.

| Tool | NuGet package | Command |
| --- | --- | --- |
| CLI | [EasyAdsIntegrationValidator](https://www.nuget.org/packages/EasyAdsIntegrationValidator) | `easy-ads-validator` |
| Optional MCP server | [EasyAdsIntegrationValidator.Mcp](https://www.nuget.org/packages/EasyAdsIntegrationValidator.Mcp) | `easy-ads-validator-mcp` |

## Check Installed Versions

List your global tools, then check the version your shell actually runs:

```bash
dotnet tool list --global
easy-ads-validator --version
```

If you installed MCP, also run:

```bash
easy-ads-validator-mcp --version
```

Each command should report the version listed for its package. Keep both
tools on the same release. If a command is missing or prints a different
version, check which executable your shell selects:

```bash
# macOS or Linux
command -v easy-ads-validator
```

```powershell
# Windows PowerShell
Get-Command easy-ads-validator -All
```

For MCP, substitute `easy-ads-validator-mcp`. Check the
[global tools directory and runtime](quickstart.md#troubleshooting), then
restart the terminal or MCP client after changing its environment.

## Current trust model

The commands above verify installed versions, not package authenticity.
Check the package IDs against the NuGet pages above and use trusted
[NuGet sources](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-nuget-list-source).
Report suspected tampering privately using the [security policy](../SECURITY.md).
