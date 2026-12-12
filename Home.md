# Calendriel Wiki

> **Calendriel** (`Calendar` + `Galadriel`) is an open-source AI event calendar project from Colorado Startups. It reads public feeds, never registers people for events, and never hosts third-party user tokens.

```mermaid
flowchart LR
  B["1. blueprints/calendriel.yaml<br/>Topic + Region"] --> H["2. 6h Harvester (Strict TS)<br/>ICS + RSS + JSON-LD"]
  H -->|"HMAC-SHA256 /api/sync"| W["3. Self-Hosted $0 Cloudflare Edge<br/>Worker + SQLite DO"]
  W --> U["Web Calendar + .ics + RSS"]
  W --> M["4. Streamable HTTP /mcp<br/>13+ Allowed AI Desktops"]
```

## KPIs & Next Session Queue

| Surface | Status | Link |
| --- | --- | --- |
| Project Board | Active (`2 Todo · 7 Done`) | [Board #36: Calendriel](https://github.com/orgs/Colorado-Startups/projects/36) |
| Tracked Issues | Active (`#19` P0, `#20` P1) | [Issues](https://github.com/Colorado-Startups/calendriel/issues) |
| Paid Store Companion | Active (`$99` Mac & MS Stores) | [Colorado-Startups/calendriel-pro](https://github.com/Colorado-Startups/calendriel-pro) (`Board #37`) |
| Flagship Community Instance | Public & Live (`28` feeds) | [Colorado-Startups/events](https://github.com/Colorado-Startups/events) (`Board #20`) |

## Next Session Handoff (Ordered by Priority)

| Priority | Status | Issue | Next Concrete Action |
| :---: | :---: | --- | --- |
| `P0` | `Todo` | [`#19`](https://github.com/Colorado-Startups/calendriel/issues/19) | Verify signed macOS/Windows releases and `calendriel-pro` `product.lock` sync |
| `P1` | `Todo` | [`#20`](https://github.com/Colorado-Startups/calendriel/issues/20) | Add offline regression fixture suite for ICS, RSS/Atom, and JSON-LD parsers |
| `Done` | `Closed` | `#1` to `#5`, `#15`, `#17` | OSS engine, Worker + DO, Dual AI Desktop pack, Tauri 2 HUD, Linux releases, Pages docs |
