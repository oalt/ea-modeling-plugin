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

```powershell
.\build-dev-plugin.ps1
```

```powershell
claude --plugin-dir .\artifacts\dev-plugin\ea-modeling
```

Der EaServer muss separat gestartet sein. Mit `/mcp` lässt sich prüfen, ob der MCP-Server
verbunden ist. Vor einem erneuten Lauf des Skripts die Testsitzung beenden.
