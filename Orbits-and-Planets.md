# Orbits and Planets

## The solar system

The mod turns the planets already in your world into a working solar system:

- **Planets orbit their star; moons orbit their planets.** In the standard SE2 system, Verdure and Kemik orbit
  **Delfos**, a red dwarf. Palatine orbits Verdure (at about 1,140 km) and Caligo orbits Kemik (at about 1,170 km).
- **It is compact so it is playable.** A year on Verdure lasts about 3 days, on Kemik about 6. A transfer between
  them takes about 2.3 days, which is where [time warp](Time-Warp) comes in.
- **Planets spin** with the world's day ([setting](Settings): *Planet day length*).
- **Gravity falls off with distance** the way real gravity does (1/r²). Vanilla SE2 gravity stops at a fixed shell,
  so real orbits are impossible without this.
- The game's sun still lights the world as usual. In flight, Delfos is also drawn in the sky where it really is.
- Far away, planets are drawn as globes in their true place (they swap to the real planet as you arrive). Rings are
  drawn too.

Colonization sectors become places in this system: orbits about their planet, Lagrange points (L1-L5), the asteroid
belts, the rings. Worlds without sectors get the same kinds of zones, built from the system.

## A planet's own space

Each planet has its own space: a region around it where the game runs as normal. It ends near the top of the
atmosphere (about **9.5 km up at Verdure**; on airless moons, a little above the hills).

| Where you are | What happens |
|---|---|
| Inside a planet's space | Ordinary SE2 flight: the game's physics and voxels. The speed cap is 1,000 m/s. The planet's spin is felt (Coriolis and centrifugal forces on fast or high movement). |
| Above it (on rails) | Your orbit is simulated exactly around the planet, a moon or the star. No speed cap. Time warp works. |

**Crossing the line** takes you onto the rails, or back off them. You keep your true position and speed. Coming
down from orbit, you pass through [re-entry](Re-entry) first.

## On rails: how orbits work in game

Everything above the planets' air lives in **frames**: a ship (or a group of ships close together) shares one orbit.
The orbit runs on the rails, and the ships inside fly with normal SE2 physics around its centre. Practical effects:

- **Your orbit continues while you are away.** Ships left in orbit keep orbiting and are where physics says when you
  come back.
- **Ships near you are in your frame.** You can fly, dock and walk between them normally.
- **Holding station costs fuel.** Ships near you feel the small relative pull of your orbit. With dampeners on, a ship
  holds station instead, and its thrusters pay for it in power or hydrogen (your suit pays on foot). A **Frame
  origin** marker shows the spot where holding is free.
- **Meeting things** (sectors, rocks, other ships) happens when your orbits bring you together. See
  [Encounters and Asteroids](Encounters-and-Asteroids).
- **Fast travel** is untouched.

Ships on orbit are kept far out in world space between visits. This is one reason
[removing the mod from a world is not supported](Troubleshooting-and-FAQ#can-i-remove-the-mod-from-a-world).

## The speed cap

| Where | Cap |
|---|---|
| Inside a planet's space | **1,000 m/s** (vanilla: 300 m/s). Arrivals from orbit are brought down to 990 m/s. |
| On rails | None |

The raised cap applies to every world while the mod is loaded, because the game sets it before a world loads.

## Delfos's heat

Getting too close to Delfos is deadly: the game's own star-heat hazard (warning, screen effect, damage) is moved onto
the mod's Delfos. Time warp stops before you reach it.

## A short stall now and then

When a ship lands in a fresh, empty piece of space, the game may pause for a fraction of a second while it builds
physics there. The mod keeps a few such places "warm" to avoid most of these (you may see one-block grids named
**Orbital warm berth** in grid lists; they are part of this and safe to ignore).
