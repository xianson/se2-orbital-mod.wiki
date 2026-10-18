# Time Warp

Time warp speeds up the rails, so long coasts and transfers take minutes instead of days. It works **only on rails**
(above a planet's air). The game's own physics never runs faster.

## Controls

| Key | Does |
|---|---|
| `.` | Faster |
| `,` | Slower |
| `/` | Back to x1 |

The **warp bar** shows the level in flight and on the map (click it on the map to set a level).

**Levels:** x1, x5, x10, x50, x100, x1,000, x10,000. A world can set a lower top level (*Maximum time warp*,
[Settings](Settings)).

## Warp stops by itself

Warp drops back to x1:

| Before | When |
|---|---|
| A maneuver's burn | 30 s before it (the world setting *Warp stops before events*). An Auto-burn turns to its burn during warp, so once it points within 5° of the burn, warp runs until 5 s before. |
| Re-entry | 30 s before you reach the entry interface (same setting) |
| An arrival (meeting a sector, rock or ship) | Before you arrive |
| A rendezvous with your target | Ahead of it |
| A sphere-of-influence change | At the change (for example, leaving Verdure for orbit around Delfos) |
| Delfos's heat | Before you reach it |
| A point you chose | **Warp here** on the map |

A ship moving inside your frame also limits how fast you can warp.

## Warp is not free

With *Warp uses energy* on (the default), batteries and tanks on your ships run at the warp rate: whatever your
systems would have used in the skipped time is taken. **Warp drops to x1 when a battery or tank on your ship runs
dry.**

## Settings

| Setting | Default | Scope |
|---|---|---|
| Maximum time warp | x10,000 | world |
| Warp uses energy | on | world |
| Warp stops before events (Advanced) | 30 s | world |

See [Settings](Settings).
