# ea-modeling

Claude Code Plugin zur Anbindung von Sparx Systems Enterprise Architect (EA) über einen eigenen MCP-Server.

## Struktur

```
ea-modeling/
├── .claude-plugin/
│   └── plugin.json    Plugin-Manifest
├── .mcp.json          MCP-Server-Konfiguration
├── agents/            Subagenten (noch leer)
├── server/            Eigener MCP-Server (noch leer)
├── skills/            Skills (noch leer)
└── README.md
```

## MCP-Server

Der Server `enterprise-architect` ist in Entwicklung. Die `.mcp.json` enthält dafür einen Platzhalter:
Transport `stdio`, Programm `${CLAUDE_PLUGIN_ROOT}/server/ea-mcp-server.exe`.
`command` und `args` sind anzupassen, sobald Laufzeit und Dateiname feststehen.

Solange das Programm fehlt, kann Claude Code den Server nicht starten.

## Lokal testen

Im Wurzelverzeichnis des Repositorys:

```powershell
claude --plugin-dir ./ea-modeling
```

Mit `/mcp` lässt sich prüfen, ob der Server verbunden ist.
