# Support

Easy Ads Integration Validator is a static analysis tool. Support answers are limited to the documented CLI, MCP, report, policy, and Unity MAX, LevelPlay, or CloudX workflows. See the [SDK compatibility table](README.md#supported-versions) for minimums and explicitly reviewed versions.

## Before Asking For Help

1. Check the [quickstart](docs/quickstart.md), [configuration guide](docs/configuration.md), and profile documentation.
2. Check the installed version with `easy-ads-validator --version` or `easy-ads-validator-mcp --version`.
3. Reproduce the problem with the smallest CLI command or MCP request possible.

## Where To Ask

- [Report a bug](https://github.com/techdigga/easy-ads-integration-validator/issues/new?template=bug_report.yml) for an installation problem, crash, incorrect finding or missed check.
- [Request a feature](https://github.com/techdigga/easy-ads-integration-validator/issues/new?template=feature_request.yml) for a new check or workflow change.
- [Open a documentation pull request](CONTRIBUTING.md) to correct a guide or example. Public pull requests are limited to documentation.
- Report suspected vulnerabilities according to [SECURITY.md](SECURITY.md), not through public support channels.

## What To Include

Give the tool version, host OS, .NET version, reproduction steps and expected
versus actual behavior. For scan issues, include the profile, Unity editor and
mediation plugin versions, Android or iOS target, and rule ID when available.

Issues are public. Share only a redacted excerpt, never a full report or project.
Remove credentials, SDK keys, app and ad unit IDs, personal paths, customer data
and proprietary code. Replace project-specific values with synthetic examples.

The tool cannot verify dashboard configuration, runtime behavior, devices,
emulators, simulators or generated Unity builds.
