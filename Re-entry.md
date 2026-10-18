# Re-entry

On rails nothing caps your speed. Inside a planet's space the cap is 1,000 m/s. Re-entry is how a fast ship gets
from one to the other: it is braked and heated in the upper air on the way down.

## How it works

- **The entry band.** From the *entry interface* (about 10 km above the planet's border at Verdure) down to the
  border, any speed over the cap is braked away. You always arrive at or under the cap (990 m/s).
- **Climbs and ordinary orbits are untouched.** The cap braking acts only on speed over the cap, on the way in.
- **Aerobraking.** The band is also a thin atmosphere. Orbits that dip into it lose speed to drag, so passes through it lower your apoapsis. With the Aerodynamics Mod, each ship's drag comes from its own shape; without it, every ship
  uses one standard figure. Strength: *Aerobraking strength* (Advanced).

## Heat

The energy shed heats the front of your ship.

| | Value |
|---|---|
| Heat tolerance | 1.15 MJ/kg |
| With heavy armour in front (a heat shield) | x2 |
| Normal transfer arrivals | Always within tolerance |
| Past the tolerance | The forward layer is worn in 5 % chunks, at most half a block's health per entry |

The rule never destroys a ship by itself. Only arrivals much faster than a normal transfer wear armour.

**Airless bodies** (such as Palatine) have no band. An arrival over the cap is clamped at the border: a jolt worth a
quarter of the same heat.

## Seeing it coming

- **The orbit card** warns ahead: "Entry in 2:46 · 1,669 -> 990 m/s · heat 82%", then "braking 5.3 g" during the pass.
- **The map** marks Atmosphere entry, Max q and No air on your path.
- **Warp** stops 30 s before the pass.

## With the Aerodynamics Mod

With the [Aerodynamics Mod](Using-with-the-Aerodynamics-Mod) installed, ships braking on rails also glow with its
re-entry plasma, and their hull heats, takes load and scorches as in a real entry. Without it, the braking and the
heat rule above still apply.

## Settings

| Setting | Default | Scope |
|---|---|---|
| Re-entry | on (off: no braking or heat; ships arrive at orbital speed) | world |
| Aerobraking strength (Advanced) | 0.002 kg/m³ at the border (0: off, only speed over the cap is braked) | world |
| Warp stops before events (Advanced) | 30 s | world |
