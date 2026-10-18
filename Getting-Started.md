# Getting Started

## 1. Turn on mod scripts (`-loadScripts`)

Space Engineers 2 (2.4) runs mod scripts only when the game is started with the `-loadScripts` launch option. Nearly
everything this mod does is script, so without it you get the Telescope and Radar blocks and nothing else. The game
gives no warning about this.

**Add `-loadScripts` to the game's launch options:** Steam > Library > Space Engineers 2 > right-click > Properties >
General > Launch Options, type `-loadScripts`. Then start the game from Steam as usual.

Good to know:
- The option is game-wide. It turns on scripts for **every** mod you load, not only this one. Only load script mods
  you trust.
- You set it once. It stays until you remove it.
- The [Aerodynamics Mod](https://github.com/xianson/se2-aerodynamics-mod/wiki) needs the same option. One setting
  covers both.

## 2. Install

1. Subscribe on the Steam Workshop: [Orbital Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3822389424).
2. Add **Orbital Mod** to your world's mod list (for an existing world: Load > the world > Mods).
3. Optional: also add the Aerodynamics Mod (see [Using with the Aerodynamics Mod](Using-with-the-Aerodynamics-Mod)).

It works in a new world or an existing one. In an existing world, read
[the note on old worlds](Troubleshooting-and-FAQ#can-i-add-it-to-an-existing-world) first.

## 3. Check that it is running

Load the world, then check:
- The pause menu > Settings has a **Mods** tab with an **Orbital** section.
- The terminal's **Map** tab shows the orbital map: planets to scale, with their orbits.
- Once you are above a planet's air, an orbit card appears in flight.

If none of these show up, `-loadScripts` is missing. See [Troubleshooting](Troubleshooting-and-FAQ#nothing-happens).

## 4. First flight to orbit

1. **Climb.** A planet's own space ends near the top of its atmosphere (about 9.5 km up at Verdure; a little above
   the hills on airless moons). Below that line, flying works as it always has, now with a speed cap of 1,000 m/s.
2. **Cross the line.** Your ship goes on the rails: its orbit around the planet is simulated exactly. The orbit card
   shows your altitude, speed, periapsis / apoapsis, period and warp.
3. **Warp.** Press `.` to warp faster, `,` to slow down, `/` to go back to x1. Warp only works on rails.
4. **Plan.** Open the terminal's Map tab. Right-click your path and choose **Add maneuver**, then drag its handles to
   add delta-v. See [Map and Maneuvers](Map-and-Maneuvers).
5. **Burn.** Back in flight, a marker shows where to point and a countdown shows when to burn. Or set the maneuver to
   **Auto-burn: on** in its right-click menu and the ship flies the burn itself.
6. **Come home.** Lower your periapsis into the air. On the way down the ship is braked and heated in the upper air.
   The orbit card warns you ahead. See [Re-entry](Re-entry).

## 5. The blocks

The mod adds two sensor blocks, both **unlocked from the start**:

| Block | What it is | Where in the G-menu |
|---|---|---|
| **Telescope** | Passive optical / infrared sensor (built on the Ore Detector's body) | With the Ore Detector (detectors) |
| **Radar** | Active sensor with a Transmit Power slider (built on an antenna's body) | With the Antenna (communication) |

Both need power and must be switched on. You can also type the name into the G-menu's search box. See
[Sensors and Contacts](Sensors-and-Contacts).

## Next

- [Keys and Controls](Keys-and-Controls)
- [Settings](Settings)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
