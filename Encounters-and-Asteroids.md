# Encounters and Asteroids

In this mod you reach a place by **really getting there**: your orbit has to bring you to the same point at the same
time (a *conjunction*).

## Arriving

Sectors, asteroid belts, ring rocks and other ships all have orbits. When your orbit meets one, you **arrive there**
at your true relative position and speed, and the game spawns that sector's encounters around you as usual.

Plan an arrival with the map: target the place, then shape your path until the closest approach becomes a rendezvous
(see [Map and Maneuvers](Map-and-Maneuvers#targets)). Warp stops before arrivals.

## Sectors and encounter sites

- Every deep-space sector has an **encounter site** on an orbit at its charted centre. Reaching it drops you into
  the sector, where the game spawns its encounters (*Encounters near sectors*, Advanced).
- The game's procedural encounters are put on orbits too (*Orbiting encounters*). Spawns close to you stay with you;
  far ones get an orbit of their own. NPC ships fly ordinary Newtonian physics inside their frame.
- Encounters are kept off a planet's border, and the star's hazard zones are kept clear.
- Lagrange-point sectors (L1-L5) ride their points.

## Asteroid belts

Belts hold a fixed set of asteroids on orbits (*Orbiting asteroid belts*). When you rendezvous with one, it is made
real around you. When you leave, it is put away. A rock you mined comes back in the same place.

## Ring rocks

Planetary rings have rocks you can rendezvous with (*Ring rocks*; 120 per ring by default, *Rocks per ring*). Passes
close to them along your planned path show as rendezvous on the map and the flight display. The nearest ones become
real as you get close.

## The game's own asteroids

The mod switches off the game's free-floating procedural asteroids (they would not be on orbits). Any that slip
through (spawned before the mod blocked them, or left behind when an encounter was moved off a planet's border) are
**removed**, but only when that is clearly safe:

- never one a player has edited (or that is saved with the world),
- never one with a grid on it or within 100 m,
- never one with a player within 300 m,
- never an asteroid the mod placed, or anything it cannot prove the game generated.

Each deletion is written to the game log. To keep every asteroid, turn off **Remove stray generated asteroids**
(world setting, Advanced, on by default).

## Settings

| Setting | Default | Notes |
|---|---|---|
| Orbiting asteroid belts | on | full effect after a world reload |
| Orbiting encounters | on | full effect after a world reload |
| Ring rocks | on | full effect after a world reload |
| Encounters near sectors (Advanced) | on | full effect after a world reload |
| Rocks per ring (Advanced) | 120 | |
| Remove stray generated asteroids (Advanced) | on | |

All are world settings: only the host (or you, in single player) can change them. See [Settings](Settings).
