# ea-modeling

Claude Code Plugin zur Anbindung von Sparx Systems Enterprise Architect (EA) über einen eigenen MCP-Server.

## Struktur

```
ea-modeling/
├── .claude-plugin/
│   └── plugin.json    Plugin-Manifest
├── .mcp.json          MCP-Server-Konfiguration (Entwicklungsversion, siehe unten)
├── agents/            Subagenten (noch leer)
├── skills/            Skills (Git-Submodule)
└── README.md
```

## Entwicklung und Test

Zum Entwickeln wird dieser Ordner direkt benutzt, es wird nichts kopiert. Die eingecheckte `.mcp.json`
startet den MCP-Server aus dem Quellbaum des Repositorys MCP4EA (`dotnet run`, Pfad relativ zu
`${CLAUDE_PLUGIN_ROOT}`). Sie funktioniert deshalb nur, wenn dieses Plugin als Submodul im Repository
MCP4EA liegt. Der Server wird bei jedem Start der Sitzung bei Bedarf neu gebaut, ein Aufruf eines
Build-Skripts ist nicht nötig. Skills und Manifest werden ebenfalls direkt aus diesem Ordner gelesen.

Einmalig den EaServer bauen und die Windows-Aufgabe registrieren, die ihn bei Bedarf startet
(im Wurzelverzeichnis von MCP4EA):

```powershell
dotnet build .\src\MDD4All.MCP4EA.EaServer\src\MDD4All.MCP4EA.EaServer\MDD4All.MCP4EA.EaServer-dev.csproj
```

```powershell
.\register-easerver-task.ps1
```

**Claude-Desktop-App:** Die Datei `.claude-plugin/marketplace.json` im Wurzelverzeichnis von MCP4EA
ist ein lokaler Marketplace, der auf diesen Ordner zeigt. Aktiviert wird er in
`.claude/settings.local.json` über `extraKnownMarketplaces` (Quelle `directory` mit dem Pfad des
Wurzelverzeichnisses) und `enabledPlugins` (`ea-modeling@mcp4ea-dev`). Danach eine neue Sitzung im
Wurzelverzeichnis starten.

**CLI:**

```powershell
claude --plugin-dir .\ea-modeling-plugin\ea-modeling
```

Mit `/mcp` lässt sich prüfen, ob der MCP-Server verbunden ist.

| Änderung an | Wirksam |
|---|---|
| Skill, Manifest | in einer neuen Sitzung |
| MCP-Server | in einer neuen Sitzung, der Build läuft beim Start. Läuft noch eine andere Sitzung mit diesem Plugin, sind die DLLs gesperrt und der Start schlägt fehl |
| EaServer | Aufgabe stoppen, neu bauen, Sitzung neu starten |

```powershell
Stop-ScheduledTask -TaskName MCP4EA-EaServer
```

## Release

Die Entwicklungsversion ist nicht zur Verteilung gedacht. Ein später angelegtes Skript soll aus diesem
Ordner eine verteilbare Version erzeugen: eigene `.mcp.json`, die den Server als NuGet-Paket über `dnx`
startet (benötigt das .NET-10-SDK, Beispiel `"command": "dnx", "args": ["MDD4All.MCP4EA.Server@<Version>", "--yes"]`),
kopierte Skills ohne Git-Verwaltung und eine gesetzte Versionsnummer.
