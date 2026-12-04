# ea-modeling

Claude Code Plugin zur Anbindung von Sparx Systems Enterprise Architect (EA) über einen eigenen MCP-Server.

## Struktur

```
ea-modeling/
├── .claude-plugin/
│   └── plugin.json    Plugin-Manifest
├── .mcp.json          MCP-Server-Konfiguration
├── agents/            Subagenten (noch leer)
├── skills/            Skills (Git-Submodule)
└── README.md
```

## MCP-Server

Die eingecheckte `.mcp.json` ist immer die Release-Konfiguration: Sie startet den Server
`enterprise-architect` als NuGet-Paket über `dnx` (benötigt das .NET-10-SDK).

Das Paket ist noch nicht veröffentlicht, die Version `0.0.0` ist ein Platzhalter.

## Lokal testen

Für die Entwicklung wird die `.mcp.json` nicht geändert. Im Wurzelverzeichnis des
Repositorys MCP4EA erzeugt ein Skript eine lokale Kopie des Plugins mit eigenem Server-Build:

Einmalig den EaServer bauen und die Windows-Aufgabe registrieren, die ihn bei Bedarf startet:

```powershell
dotnet build .\src\MDD4All.MCP4EA.EaServer\src\MDD4All.MCP4EA.EaServer\MDD4All.MCP4EA.EaServer-dev.csproj
```

```powershell
.\register-easerver-task.ps1
```

Danach die Entwicklungskopie erzeugen und testen:

```powershell
.\build-dev-plugin.ps1
```

```powershell
claude --plugin-dir .\artifacts\dev-plugin\ea-modeling
```

In der Claude-Desktop-App ersetzt ein lokaler Marketplace den Parameter `--plugin-dir`: Die Datei
`.claude-plugin/marketplace.json` im Wurzelverzeichnis von MCP4EA verweist auf die Entwicklungskopie.
Aktiviert wird sie in `.claude/settings.local.json` über `extraKnownMarketplaces` (Quelle `directory`
mit dem Pfad des Wurzelverzeichnisses) und `enabledPlugins` (`ea-modeling@mcp4ea-dev`).

Den EaServer startet der MCP-Server beim ersten Zugriff selbst über die Aufgabe. Mit `/mcp` lässt
sich prüfen, ob der MCP-Server verbunden ist. Vor einem erneuten Lauf des Skripts die Testsitzung
beenden. Vor einem neuen Build des EaServers die Aufgabe stoppen:

```powershell
Stop-ScheduledTask -TaskName MCP4EA-EaServer
```
