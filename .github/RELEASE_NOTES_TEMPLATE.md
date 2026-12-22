# Easy Ads Integration Validator v{{version}}

Local, read-only static analysis for Unity projects using AppLovin MAX, Unity LevelPlay, or CloudX mediation.

## Highlights

{{highlights}}

## SDK Compatibility

| Unity mediation SDK | Minimum policy | Explicitly reviewed versions |
| --- | --- | --- |
| AppLovin MAX | {{max_minimum}} | {{max_reviewed}} |
| Unity LevelPlay | {{levelplay_minimum}} | {{levelplay_reviewed}} |
| CloudX | {{cloudx_minimum}} | {{cloudx_reviewed}} |

Reviewed versions are not continuous ranges or upper bounds. Meeting a minimum does not certify every later SDK's behavior.

## Installation

NuGet tool installation requires the .NET SDK. Use matching CLI and MCP versions. We recommend the .NET 10 SDK with runtime {{runtime_floor}} or a later 10.0 patch. The tools remain compatible with .NET 8 and 9.

### CLI

```bash
# Install
dotnet tool install --global {{cli_package}} --version {{version}}

# Or update
dotnet tool update --global {{cli_package}} --version {{version}}

# Verify
{{cli_command}} --version
```

### MCP Server (Optional)

```bash
# Install
dotnet tool install --global {{mcp_package}} --version {{version}}

# Or update
dotnet tool update --global {{mcp_package}} --version {{version}}

# Verify
{{mcp_command}} --version
```

## Example Scans

```bash
# AppLovin MAX (default)
{{cli_command}} scan "/path/to/unity-project"

# Unity LevelPlay
{{cli_command}} scan "/path/to/unity-project" --mediation levelplay --profile levelplay-unity

# CloudX
{{cli_command}} scan "/path/to/unity-project" --mediation cloudx --profile cloudx-unity
```

## Downloads

NuGet packages: [CLI](https://www.nuget.org/packages/{{cli_package}}/{{version}}) and [MCP server](https://www.nuget.org/packages/{{mcp_package}}/{{version}}).

## Limitations

This static analysis does not certify dashboard configuration, generated builds, runtime ad serving, analytics delivery, or legal compliance. No scene/prefab inspection, app-open validation, or automatic project modifications are included.

See the [full changelog](https://github.com/techdigga/easy-ads-integration-validator/blob/v{{version}}/CHANGELOG.md#{{anchor}}), [quickstart](https://github.com/techdigga/easy-ads-integration-validator/blob/v{{version}}/docs/quickstart.md), and [MCP setup](https://github.com/techdigga/easy-ads-integration-validator/blob/v{{version}}/docs/agent-contract.md#mcp-onboarding).
