# Troubleshooting and FAQ

## Nothing happens

There is no orbit card, no warp, the map is the game's own, and there is no Orbital section under Settings > Mods,
but the Telescope and Radar are in the build menu.

**The game was started without `-loadScripts`.** SE2 then loads the mod's blocks but never runs its scripts, and says
nothing about it. Add it: Steam > Library > Space Engineers 2 > right-click > Properties > General > Launch Options,
type `-loadScripts` ([Getting Started](Getting-Started#1-turn-on-mod-scripts--loadscripts)). Check that the mod is in
the world's mod list too.

To confirm: your game log (below) has no line starting with `[ORBIT]`.

## The Mods tab is missing from Settings

- It only exists **inside a world**, not in the main menu.
- If it still does not appear, you get one toast per session pointing to the settings files, which still work (see
  [Settings](Settings#for-server-admins-and-tinkerers-the-settings-files)). The log has a line with
  `settings tab: not added` that says why.

## A world setting is greyed out

- You are not the host. Only the host (or you, in single player) can change world settings.
- It says "forced by ...": the host's `OrbitalMod.world.cfg` sets it. Comment the line out (`#`) to free it.

## I changed a setting and nothing happened

Settings marked *reload* (Planet day length, Contacts tab) apply after you reload the world. The asteroid, encounter
and ring-rock switches also take full effect only after a reload.

## Something went wrong in flight

The game log's `[ORBIT-FAULT]` and `[ORBIT-FRAME]` lines say what the mod saw. Please [report it](#reporting-a-bug).

## Game crash: "There are still active bodies in native world"

**Status: under investigation.** In testing, the game's physics engine (Havok) crashed twice with this message. Both
times there was a high-speed structural breakup (with the Aerodynamics Mod) shortly after a long teleport of a grid.

Already in 1.0.0 to prevent it:
- Static grids are never moved in the middle of a physics step.
- Long moves, and moves of ships with joints (rotors, hinges, wheels, docked ships), happen only in a safe phase
  before physics runs.
- A static grid that would land beside a physics region is moved in two hops so it never stays behind in the old one.
- An audit checks the physics regions once a second and writes an `[ORBIT-HAVOK] cluster ...` line to the log if
  anything does not add up.

If it happens to you, please report it with your game log (the `[ORBIT-HAVOK]` lines are the most useful part) and
the crash report from `%APPDATA%\SpaceEngineers2\Temp\CrashReports\`.

## A short freeze when a ship arrives somewhere new

A fraction of a second, sometimes, when a ship lands in a fresh piece of space: the game builds physics there. The
mod keeps a few places warmed up to avoid most of these. See
[Orbits and Planets](Orbits-and-Planets#a-short-stall-now-and-then).

## FAQ

### Can I add it to an existing world?

Yes. Things already sitting in open space outside every planet's space (for example near the spawn area) stay as the
game has them, not on orbits: they are at rest relative to the planet and would fall in if they were. The Advanced
world setting *Orbits in the spawn area* puts them on orbits anyway.

### Can I remove the mod from a world?

**Not supported.** Ships on orbits are kept far out in space between visits. Without the mod they stay wherever it
last put them. Keep a backup of the world from before you added the mod.

### Does it work on dedicated servers?

**Not yet.** Single player and listen hosts only.

### Why is the speed cap 1,000 m/s in all my worlds?

The game sets the cap before a world loads, so while the mod is loaded it applies to every world.

### Is there automatic route planning?

No. You place the burns. An armed burn (Auto-burn) flies only the burn you placed.

### Do I need the Aerodynamics Mod?

No. It adds re-entry plasma, structural alerts and build / flight hints. See
[Using with the Aerodynamics Mod](Using-with-the-Aerodynamics-Mod).

### What are the "Orbital warm berth" grids?

One-block placeholder grids the mod parks to keep physics regions alive and avoid stalls. Leave them alone.

### What is saved with the world?

Your orbit and every ship's, the universe clock, maneuver nodes (armed or not), your target, contacts, the Contacts
tab's pins, names and hidden rows, and the world settings.

## Reporting a bug

Open an issue: https://github.com/xianson/se2-orbital-mod/issues

Please include:
1. **Your game log:** `%APPDATA%\SpaceEngineers2\Temp\Logs\`, the newest `SpaceEngineers2_*.log`. The mod's lines
   start with `[ORBIT`. It writes only its startup summary, warnings and real failures (about twenty lines an hour),
   so the log stays readable.
2. What you were doing, and whether the Aerodynamics Mod was loaded.
3. For a crash, the newest report in `%APPDATA%\SpaceEngineers2\Temp\CrashReports\`.
4. Your game version (the mod is made for 2.4.x).

| Log tag | Meaning |
|---|---|
| `[ORBIT]` | Startup summary and general warnings |
| `[ORBIT-FAULT]` | A part of the mod failed and was skipped |
| `[ORBIT-FRAME]` | A problem with a ship on orbit, or saved orbital data that could not be restored |
| `[ORBIT-HAVOK]` | The physics-region audit found a mismatch |
| `[ORBIT-ROIDS]` | A stray generated asteroid was deleted |
| `[ORBIT-STRUCT]` | A structural failure on your ship (with the Aerodynamics Mod) |
| `[ORBIT-INV]` | An internal consistency check failed |
