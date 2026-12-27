# ea-modeling

Claude Code plugin which connects Sparx Systems Enterprise Architect (EA) through a dedicated MCP server.

## Structure

```
ea-modeling/
├── .claude-plugin/
│   └── plugin.json    Plugin manifest
├── .mcp.json          MCP server configuration (development version, see below)
├── agents/            Subagents (still empty)
├── skills/            Skills (Git submodules)
├── templates/         Empty EA models (UML and FMC4SE), copied to start a new model
└── README.md
```

## Development and testing

For development this folder is used directly, nothing is copied. The checked-in `.mcp.json` starts the MCP
server from the source tree of the MCP4EA repository (`dotnet run`, path relative to
`${CLAUDE_PLUGIN_ROOT}`). It therefore only works if this plugin is a submodule of the MCP4EA repository.
The server is rebuilt at the start of each session if needed, no build script has to be called. Skills and
manifest are read directly from this folder as well.

Build the EaServer once and register the Windows scheduled task which starts it on demand
(in the root directory of MCP4EA):

```powershell
dotnet build .\src\MDD4All.MCP4EA.EaServer\src\MDD4All.MCP4EA.EaServer\MDD4All.MCP4EA.EaServer-dev.csproj
```

```powershell
.\register-easerver-task.ps1
```

**Claude desktop app:** The file `.claude-plugin/marketplace.json` in the root directory of MCP4EA is a local
marketplace which points to this folder. It is enabled in `.claude/settings.local.json` via
`extraKnownMarketplaces` (source `directory` with the path of the root directory) and `enabledPlugins`
(`ea-modeling@mcp4ea-dev`). Then start a new session in the root directory.

**CLI:**

```powershell
claude --plugin-dir .\ea-modeling-plugin\ea-modeling
```

Use `/mcp` to check whether the MCP server is connected.

| Change to | Takes effect |
|---|---|
| Skill, manifest | in a new session |
| MCP server | in a new session, the build runs at startup. If another session with this plugin is still running, the DLLs are locked and the start fails |
| EaServer | stop the task, rebuild, restart the session |

```powershell
Stop-ScheduledTask -TaskName MCP4EA-EaServer
```

## Release

The development version is not meant for distribution. The GitHub Action
`.github/workflows/build.yml` of the MCP4EA repository creates the distributable version from this folder:
its own `.mcp.json` which starts the server as NuGet package via `dnx` (requires the .NET 10 SDK), the skills
copied without Git metadata, and the version numbers. There are two of them:

| Version | Source | Raise it |
|---|---|---|
| Plugin | `Version.txt` plus the build number | automatically with every build |
| MCP server (NuGet package) | `ServerVersion.txt` | by hand, when the server, the EaServer or one of their libraries changes |

A change of only skills or templates therefore only needs the new marketplace content. After raising
`ServerVersion.txt`, publish the NuGet package first and then the marketplace content. A version on nuget.org
cannot be replaced. For local tests with a changed server, also raise the version, because `dnx` keeps a
package of the same version in its cache. The package
contains the EaServer, which the MCP server installs itself. The result is the content of the marketplace
repository `specificator/mcp4ea-marketplace`.
