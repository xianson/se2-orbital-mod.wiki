# Orbital Mod for Space Engineers 2

Real orbits for Space Engineers 2. Your world's planets become a small solar system: planets circle their star, moons
circle their planets, and a ship that climbs out of a planet's space goes into orbit, on rails, exactly where it is.
You plan burns on the game's map, warp time to get there, meet other ships, sectors and asteroids by arriving in the
same place at the same time, and come home through a re-entry that brakes and heats your ship.

**Version 1.0.0** · Space Engineers 2 **2.4.x** (made and tested on 2.4.0.95) · single player and listen hosts

> **Needs the `-loadScripts` launch option.** Without it the mod's blocks load but the mod itself never runs.
> See [Getting Started](Getting-Started).

## Features

| Feature | In short | Page |
|---|---|---|
| A solar system | Planets orbit their star and moons orbit their planets. Planets spin with the world's day. Gravity falls off with distance the way real gravity does. | [Orbits and Planets](Orbits-and-Planets) |
| Orbits on rails | Above a planet's air your ship's orbit is simulated exactly, even while nobody is there. | [Orbits and Planets](Orbits-and-Planets) |
| Time warp | x1 to x10,000, on rails only. It stops by itself before anything important, and it uses your ship's energy. | [Time Warp](Time-Warp) |
| Maneuver planning | Your path drawn on the map, burns you place and drag, targets, closest approach, a Rendezvous tab with a porkchop plot, burns that fly themselves, attitude hold. | [Map and Maneuvers](Map-and-Maneuvers) |
| Encounters and asteroids | Sectors, belts, ring rocks and other ships have orbits too. You reach them when your orbits meet. | [Encounters and Asteroids](Encounters-and-Asteroids) |
| Re-entry | Coming in from orbit brakes and heats your ship in the upper air, with warnings ahead of time. | [Re-entry](Re-entry) |
| Sensors | **Telescope** (passive) and **Radar** (active) blocks. You can only target what you have seen. The map's GPS tab becomes a Contacts list. | [Sensors and Contacts](Sensors-and-Contacts) |
| Flight HUD | Orbit card, orbit line, markers across planets, warp bar, cockpit align button. | [Flight HUD](Flight-HUD) |
| Speed cap | 1,000 m/s inside a planet's space (the game's default is 300). Nothing caps you on rails. | [Orbits and Planets](Orbits-and-Planets#the-speed-cap) |
| Settings menu | Pause menu > Settings > Mods > **Orbital**. | [Settings](Settings) |

**Works with the [Aerodynamics Mod](https://github.com/xianson/se2-aerodynamics-mod)** (optional). With both installed
you also get re-entry plasma and hull heating, structural-failure alerts, and build and flight hints on the HUD. See
[Using with the Aerodynamics Mod](Using-with-the-Aerodynamics-Mod).

## Requirements

- Space Engineers 2, version 2.4.x.
- The `-loadScripts` launch option ([how](Getting-Started#1-turn-on-mod-scripts--loadscripts)).
- Single player or a listen host. **Dedicated servers are not supported yet.**
- Optional: the Aerodynamics Mod.

## Links

- Steam Workshop: [Orbital Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3822389424)
- Report a bug or ask a question: [GitHub issues](https://github.com/xianson/se2-orbital-mod/issues) (see
  [Troubleshooting and FAQ](Troubleshooting-and-FAQ#reporting-a-bug) for what to include)
- The Aerodynamics Mod: [repository](https://github.com/xianson/se2-aerodynamics-mod) ·
  [wiki](https://github.com/xianson/se2-aerodynamics-mod/wiki)
- [Changelog](Changelog) · [For Modders](For-Modders)
