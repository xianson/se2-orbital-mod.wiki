# Settings

## Where

In a world: **pause menu > Settings > Mods**, section **Orbital**. The Mods tab is shared with the Aerodynamics Mod and
only exists inside a world (mods do not run in the main menu).

- Basic settings are shown. Each group's advanced ones are under a collapsed **Advanced**.
- Every setting has its description in the screen's side panel.
- Each group has **Reset to defaults**.
- Most settings apply at once. Those marked *reload* apply after you reload the world.

## Two kinds of settings

| Kind | Saved | Who can change it |
|---|---|---|
| **World** | With the world (on its next save) | The host, or you in single player. Others see them read-only. |
| **Your own (this PC)** | `OrbitalMod.client.cfg` | You |

## World settings

### Orbits and world

| Setting | Default | What it does |
|---|---|---|
| Planet day length | the world's own | How long a planet takes to spin once (s). 0: planets do not spin. *Reload.* |
| Re-entry | on | Ships coming in from orbit are braked and heated in the upper air. Off: they arrive at orbital speed. |
| Orbiting asteroid belts | on | Belts and their rocks on orbits. *Full effect after a reload.* |
| Orbiting encounters | on | The game's encounter sites on orbits. *Full effect after a reload.* |
| Ring rocks | on | Rocks in planetary rings to rendezvous with. *Full effect after a reload.* |
| *Advanced:* Orbits in the spawn area | off | Put the space outside every planet's space (for example the spawn area) on orbits too. Things already there would then fall towards the planet. |
| *Advanced:* Aerobraking strength | 0.002 kg/m³ | The outer air's density at a planet's border. Orbits dipping into it lose speed. 0: off (only speed over the cap is braked). |
| *Advanced:* Encounters near sectors | on | An encounter site on orbit at every deep-space sector's centre. *Full effect after a reload.* |
| *Advanced:* Rocks per ring | 120 | Ring rocks per ring (0-1000). |
| *Advanced:* Remove stray generated asteroids | on | Deletes the game's own procedural asteroids that slipped through, only when safe ([details](Encounters-and-Asteroids#the-games-own-asteroids)). Each deletion is logged. Off: keep every asteroid. |

### Time warp

| Setting | Default | What it does |
|---|---|---|
| Maximum time warp | x10,000 | The highest warp the keys, the warp bar and other mods can ask for (x1, x5, x10, x50, x100, x1,000, x10,000) |
| Warp uses energy | on | Warping drains batteries and tanks for the time skipped |
| *Advanced:* Warp stops before events | 30 s | How long before a burn or a planet's air warp drops to x1 (5-120 s) |

## Your own settings (this PC)

### Planets

| Setting | Default | What it does |
|---|---|---|
| Distant planets as globes | on | Far planets are drawn as globes in their true place (off: the real planets are never touched) |
| Planet rings | on | Rings around the distant globes |
| *Advanced:* Hide far atmospheres with terrain | on | Hide the real planet's atmosphere and clouds with its terrain |
| *Advanced:* Atmospheres on distant globes | on | The globes' own atmosphere. If the game refuses to make one, they are off for the session. |
| *Advanced:* Distant globe detail | High (64) | Low / Medium / High / Very high: rounder globes take longer to build |
| *Advanced:* Globe surface relief | on | Baked surface relief on the globes |
| *Advanced:* Wait for terrain before swapping | on | Keep the globe up until the real planet's terrain has loaded (no pop-in) |
| *Advanced:* Fade on arrival | off | A short fade to black as you arrive in or leave a planet's space |

### Flight HUD

| Setting | Default | What it does |
|---|---|---|
| Orbit line and card | on | The predicted orbit line and the orbit card |
| Planet and moon markers | on | Body markers in flight |
| Orbiting ship markers | on | Markers on other orbiting frames |
| Align button on the cockpit HUD | on | The attitude hold's button |
| Build and aero hints | on | Build hints and flight gauges (needs the Aerodynamics Mod) |
| *Advanced:* Orbit line width | 0.0025 | Line width per metre of distance |
| *Advanced:* Frame origin marker | on | Marks where holding station is free |
| *Advanced:* Orbital speed icon | on | The icon in the cockpit's SPD box |
| *Advanced:* Contacts must be detected | on | Off: every ship and rock is known without sensors |

### Map

| Setting | Default | What it does |
|---|---|---|
| Orbital map | on | The orbital map in place of the game's map |
| Maneuver nodes | on | Maneuver nodes on the map |
| Predicted orbit segments | 3 | Conic patches drawn ahead (0-10) |
| Map text size | 1.3x | 0.5-3x |
| Contacts tab | on | The Contacts list in place of the GPS tab. *Reload.* |
| *Advanced:* Map zoom-out limit | 6x | How far the map zooms out, x the game's own limit |
| *Advanced:* Free map camera | on | Right-drag to orbit, drag to pan |
| *Advanced:* Hide the game's sector grid | on | |
| *Advanced:* Planet rings on the map | on | |

### Autopilot

| Setting | Default | What it does |
|---|---|---|
| Attitude hold turn rate | 30 °/s | How fast the hold turns your ship (5-180) |
| *Advanced:* Align before auto-burn | 30 s | How long before its burn an auto-burn starts turning (5-120) |

## For server admins and tinkerers: the settings files

The same settings are in two text files, in `%APPDATA%\SpaceEngineers2\ModSettings\`:

| File | What |
|---|---|
| `OrbitalMod.client.cfg` | Your own settings, written with every setting and its description |
| `OrbitalMod.world.cfg` | A host's defaults for its worlds. Written once with every line commented out. **An uncommented line wins over every world's own value** and shows locked in the menu ("forced by ..."). |

- Format: `name = value`, `#` starts a comment, `true` / `false` for switches.
- Both files are re-read about every 2 seconds, so you can edit them while playing.

### Setting names

The menu labels above map to these names in the files (and in the [modder API](For-Modders)):

| Name | Menu label | Scope | Default | Range |
|---|---|---|---|---|
| `Orbit.PlanetDaySeconds` | Planet day length | world | -1 (the world's own) | -1 to 10,000,000 |
| `Orbit.CaptureLegacySpace` | Orbits in the spawn area | world | false | |
| `Entry.Enabled` | Re-entry | world | true | |
| `Entry.DragDensity` | Aerobraking strength | world | 0.002 | 0-0.1 |
| `World.Asteroids` | Orbiting asteroid belts | world | true | |
| `World.Encounters` | Orbiting encounters | world | true | |
| `World.SectorAnchors` | Encounters near sectors | world | true | |
| `World.RingRocks` | Ring rocks | world | true | |
| `World.RingRocksPerRing` | Rocks per ring | world | 120 | 0-1000 |
| `World.DeleteGeneratedAsteroids` | Remove stray generated asteroids | world | true | |
| `Warp.MaxLevel` | Maximum time warp | world | 6 (x10,000) | 0-6 |
| `Warp.CostsEnergy` | Warp uses energy | world | true | |
| `Warp.StopLead` | Warp stops before events | world | 30 | 5-120 |
| `Proxy.HideRealPlanets` | Distant planets as globes | client | true | |
| `Proxy.HideAtmosphere` | Hide far atmospheres with terrain | client | true | |
| `Proxy.Atmospheres` | Atmospheres on distant globes | client | true | |
| `Proxy.Rings` | Planet rings | client | true | |
| `Proxy.GlobeDetail` | Distant globe detail | client | 2 (High) | 0-3 |
| `Proxy.NormalMaps` | Globe surface relief | client | true | |
| `Proxy.WarmBeforeShow` | Wait for terrain before swapping | client | true | |
| `Fx.ArrivalFade` | Fade on arrival | client | false | |
| `Hud.ShowOrbit` | Orbit line and card | client | true | |
| `Hud.OrbitLineThickness` | Orbit line width | client | 0.0025 | 0.0005-0.05 |
| `Map.BodyMarkers` | Planet and moon markers | client | true | |
| `Map.FrameMarkers` | Orbiting ship markers | client | true | |
| `Hud.FrameOrigin` | Frame origin marker | client | true | |
| `Hud.AlignButton` | Align button on the cockpit HUD | client | true | |
| `Hud.SpeedIcon` | Orbital speed icon | client | true | |
| `Hud.BuildHints` | Build and aero hints | client | true | |
| `Hud.ContactsNeedDetection` | Contacts must be detected | client | true | |
| `Map.Orbital` | Orbital map | client | true | |
| `Map.ManeuverEditor` | Maneuver nodes | client | true | |
| `Map.OrbitPatches` | Predicted orbit segments | client | 3 | 0-10 |
| `Map.TextScale` | Map text size | client | 1.3 | 0.5-3 |
| `Map.ZoomOutFactor` | Map zoom-out limit | client | 6 | 1-100 |
| `Map.FreeCamera` | Free map camera | client | true | |
| `Map.HideGameSectors` | Hide the game's sector grid | client | true | |
| `Map.Rings` | Planet rings on the map | client | true | |
| `Map.ContactsTab` | Contacts tab | client | true | |
| `Autopilot.HoldTurnRate` | Attitude hold turn rate | client | 30 | 5-180 |
| `Autopilot.BurnAlignLead` | Align before auto-burn | client | 30 | 5-120 |

### Advanced: file-only settings

These are not in the menu. Change them only if you know why.

| Name | Scope | Default | What it does |
|---|---|---|---|
| `Orbit.FictitiousMinSpeed` | world | 20 m/s | In a spinning planet's space, the spin's Coriolis / centrifugal forces apply above this speed... |
| `Orbit.FictitiousMinAltitude` | world | 5000 m | ...or above this altitude |
| `Warp.SafetySpeed` | world | 800 m/s | Warp is held so that no ship moving in your frame is carried faster than 0.75x this |
| `Proxy.Mode` | client | 0 | Distant planets: 0 a globe outside the planet's space, 1 always the globe, 2 never (the real planet), 3 alternate (for comparison) |
| `Proxy.ClampDistance` | client | 0 | Draw globes no further than this (m), keeping their size on screen. 0: true distance. |
| `Proxy.FrameEnterFactor` / `Proxy.FrameExitFactor` | client | 1 / 1.1 | When the real planet shows / hides, as a multiple of its gravity reach (enter must stay below exit) |
| `Proxy.MinFrameRadii` | client | 1.5 | The smallest planet space, in planet radii |
| `Proxy.AlternateSeconds` | client | 10 | Mode 3's switching period (s) |
| `Map.LineWidth` | client | 0.003 | No longer used (kept so old files still load) |

### Multiplayer note

SE2 2.4 runs the server inside the host's game, so world settings are the host's. Dedicated servers are not supported
yet.
