# Changelog

A player-facing summary. The full developer history is in
[`CHANGELOG.md`](https://github.com/xianson/se2-orbital-mod/blob/master/CHANGELOG.md).

## 1.0.0: first public release

Needs Space Engineers 2 2.4.x started with [`-loadScripts`](Getting-Started#1-turn-on-mod-scripts--loadscripts).

**What is in it**
- A solar system made from your world's planets: planets on orbits around their star, moons around their planets,
  planet spin with the world's day, gravity that falls off with distance.
- Orbits on rails above each planet's atmosphere. Arrivals at sectors, asteroids and other ships by conjunction, at
  your true relative position and speed.
- Time warp from x1 to x10,000 that stops by itself before arrivals, burns, re-entry and sphere-of-influence changes,
  and costs your ship's energy.
- Maneuver planning on the game's map: burns you place and drag, targets and closest approach, a Rendezvous tab with a
  porkchop plot, burns that fly themselves, an attitude hold (`;`).
- Re-entry: braking and heating in the upper air, with warnings ahead of time. Heat wear on the forward armour only for
  arrivals far faster than a normal transfer.
- Telescope and Radar blocks, a Contacts list in place of the map's GPS tab, contact toasts.
- Asteroid belts, ring rocks and encounter sites on orbits.
- An in-game settings menu: pause menu > Settings > Mods > Orbital (shared with the Aerodynamics Mod).
- With the Aerodynamics Mod (optional): re-entry plasma, structural-failure alerts, build and flight hints.

**Good to know**
- Single player and listen hosts only; no dedicated servers yet.
- Stray procedural asteroids from the game are removed when nobody is near them (*Remove stray generated asteroids*,
  on by default; each one is logged). Asteroids a player edited or is near are never touched.
- The speed cap is 1,000 m/s inside a planet's space while the mod is loaded.
- A quiet game log: only the startup summary, warnings and real failures (about twenty lines in an hour of play).

**Fixed and improved during release preparation** (highlights)
- Warp energy is billed exactly once per frame, for the frame's real game time (it could bill twice with several
  planets, or keep billing while paused).
- The map no longer draws your path through a small moon, and short passes through a moon's sphere of influence are
  found (warp stops for them).
- Orbits whose apoapsis sits at a moon's sphere of influence no longer flip between parents every pass.
- A newly loaded world starts clean: the clock, contacts and orbits of the previous world no longer carry over.
- Re-entry wear works on every entry, not only the first.
- On a listen host, rider velocity, suit costs and Delfos's heat go to the local player, not a remote one.
- Saving while editing the Contacts tab no longer fails the save.
- Physics-safe moves: static grids are never moved mid-step, and long or jointed moves happen in the safe phase
  before physics (see [the Havok crash note](Troubleshooting-and-FAQ#game-crash-there-are-still-active-bodies-in-native-world)).
- 24 more settings, and an in-game menu for all of them.
- For modders: OrbitalApi versions 2 and 3, and the shared `ModSettings/v1` settings-tab contract
  ([For Modders](For-Modders)).
