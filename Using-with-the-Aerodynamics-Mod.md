# Using with the Aerodynamics Mod

The [Aerodynamics Mod](https://github.com/xianson/se2-aerodynamics-mod) ([wiki](https://github.com/xianson/se2-aerodynamics-mod/wiki))
gives every ship real drag, lift, structure and heating. The two mods are separate on purpose: **each works alone**,
and neither needs the other. Install both and they find each other automatically. There is nothing to configure.

Both need the [`-loadScripts` launch option](Getting-Started#1-turn-on-mod-scripts--loadscripts). One setting covers
both. Their settings sit side by side in the same **Mods** tab (sections *Orbital* and *Aerodynamics*).

## What you get with both

| Feature | Without the Aerodynamics Mod | With it |
|---|---|---|
| Re-entry from orbit | Braking and the heat rule ([Re-entry](Re-entry)) | Also its **re-entry plasma**, and the hull heats, takes load and scorches as in a real entry |
| Aerobraking on rails | One standard drag figure for every ship | Each ship's drag measured from its real shape and mass |
| Structural failures | — | A toast when the ship you fly breaks: "Structural failure: 2 sections broke away, 41 blocks", "Burn-through: 3 blocks burnt through" |
| Build hints | — | Stability, top speed and drag on the ship you are building (below) |
| Flight gauges and warnings | — | STALL, LOSS OF CONTROL, STRUCT and HEAT on the HUD (below) |
| Moves and warp | — | The Aerodynamics Mod is told about the Orbital Mod's moves and orbit changes, so they never count as impacts on your structure |

## Build hints

While you hold a block to place and aim at a ship (the grid and everything jointed to it), the HUD shows how that
ship would fly **with the wind coming from your camera**. Look at its nose to see forward flight.

| Hint | Meaning |
|---|---|
| Yellow ring | Centre of mass |
| Filled dot / ring | Centre of pressure below / above the speed of sound (Mach 0.5 / Mach 2). Green: stable. Grey: neutral. Red: the air turns the ship away. |
| Blue line with an arrow | Thrust along that direction, through the centre of thrust |
| Amber arm with a distance | How far the thrust line misses the centre of mass (that leverage turns the ship) |
| Boxes by SPD | Sea-level top speed, thrust-to-weight |
| Boxes by ALT | Stability at the overlay's Mach (with static margin), lift-to-drag |
| **Drag overlay** (`O`: off / subsonic / supersonic) | The faces the air meets, coloured green (little drag) through yellow to orange (most) |

Turn them off with **Build and aero hints** (Flight HUD, this PC).

## Flight gauges and warnings

Seated and flying through air:

| Gauge / warning | Meaning |
|---|---|
| Stability box | Stability at the Mach you are flying, in the direction you are going, with your controls |
| L/D box | Lift-to-drag right now |
| **STRUCT** | How close the most loaded joint is to its limit |
| **HEAT** | The hottest skin: amber when softening, red when burning |
| **STALL** | Over the reticle: amber when close, red and large when pulling harder only loses lift |
| **LOSS OF CONTROL** | Over the reticle: the air is about to overpower your controls |

## Versions

Use current versions of both mods. If the Aerodynamics Mod is missing or too old for a feature, that feature is
simply absent; everything else works. The mods also reconnect on their own if one is reloaded.

## Known interaction

Very heavy breakups at high speed combined with teleports have crashed the game's physics in testing. See
[Troubleshooting](Troubleshooting-and-FAQ#game-crash-there-are-still-active-bodies-in-native-world).
