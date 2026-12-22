# Calendriel Wiki

```mermaid
flowchart LR
  B["Topic and region blueprint"] --> H["ICS, RSS, Atom and JSON-LD harvest"]
  H --> W["Worker and calendar feeds"]
  W --> M["Read-only MCP"]
```

Calendriel is an open-source AI agent project from Colorado Startups. It reads public feeds, never registers people for events, and never hosts third-party user tokens.

| Surface | Canonical source |
| --- | --- |
| Session mini-plans | [Board #36](https://github.com/orgs/Colorado-Startups/projects/36) |
| Bugs and quick fixes | [Issues](https://github.com/Colorado-Startups/calendriel/issues) |
| Parser acceptance gaps | [Issue #20](https://github.com/Colorado-Startups/calendriel/issues/20) |
| Linux release integrity | [Verification mini-plan](https://github.com/orgs/Colorado-Startups/projects/36?pane=issue&itemId=344601129) |
| Astro integration contract | [Evidence mini-plan](https://github.com/orgs/Colorado-Startups/projects/36?pane=issue&itemId=339668725) |
| Flagship community instance | [Events](https://github.com/Colorado-Startups/events) |

## Evidence boundaries

| Claim | Verified scope |
| --- | --- |
| Shared Worker and pack helpers | PR #25 merged at `6d77b9d`. Package adoption is not proof that downstream artifacts are synchronized. |
| Parser fixtures | PR #23 merged; uncovered Atom and relative-date obligations remain in Issue #20. |
| Linux helper exclusion | PR #18 merged. Current release lists no helper AppImages; independent checksum verification remains a separate acceptance gate. |
| Wiki mirror | The workflow publishes `docs/wiki/`. Issue #40 tracks stale-snapshot publication risk. |

Board status, a rewritten description or a merged PR does not by itself establish full acceptance or live delivery. Keep private downstream account and commercial requirements outside this public repository.

## Canonical Character Art (Brand Decision 141)

| Asset | Canonical Source |
| --- | --- |
| Portrait (`512x512` Web) | ![Calendriel](https://coloradostartups.org/art/avatars/calendriel.png) ([`coloradostartups.org/art/avatars/calendriel.png`](https://coloradostartups.org/art/avatars/calendriel.png)) |
| Master (`1024x1024` PNG) | [`character-kit/avatars/calendriel-1024.png`](https://github.com/Colorado-Startups/character-kit/blob/main/avatars/calendriel-1024.png) |
| Wide Brand Card (`1280x640`) | [`brand/dist/social/calendriel.jpg`](https://github.com/Colorado-Startups/brand/blob/main/dist/social/calendriel.jpg) |

**Sync rule:** `Colorado-Startups/brand` owns wide cards, keeper stills, and Rive scenes; `Colorado-Startups/character-kit` owns `512`/`1024` gold-octagon avatars and SHA-256 `avatars/manifest.json`. Replaced generic shield icons in `assets/icon-256.png` and `assets/icon-48.png` with the canonical Calendriel gold-octagon avatar (`calendriel#47`).
