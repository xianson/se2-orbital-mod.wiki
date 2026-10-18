# Map and Maneuvers

The terminal's **Map** tab becomes an orbital map: planets and moons to scale on their orbits, your path ahead, and
the tools to plan burns. Close and reopen the terminal to get back to flight.

## Your path

- Your path is drawn patched-conic: each sphere of influence in its own colour, encounters drawn around a ghost of the
  body where you will meet it, and periapsis / apoapsis tagged.
- Atmosphere entry, max q and "no air" points are marked when your path comes down (see [Re-entry](Re-entry)).
- **Point at anything** (a ship, a planet or moon, an orbit line, a sector, your own path) and a card by the cursor
  gives its orbit: Ap / Pe, which body it orbits, inclination, period.
- The sector list gives each sector a quick guide from your orbit: delta-v and trip time.

## Maneuver nodes

| To | Do |
|---|---|
| Add a maneuver | Right-click your path > **Add maneuver** |
| Add delta-v | Select the maneuver and drag one of its six handles (prograde / retrograde, normal / anti-normal, radial in / out). The further you pull, the faster it grows. |
| Type exact values | Click a handle's number, or right-click the maneuver and type prograde / normal / radial |
| Move it in time | Drag the maneuver along your path |
| Remove it | Right-click it > **Remove maneuver** (right-click empty space to remove all) |
| Let it fly itself | Right-click it > **Auto-burn: on** |

The path after the maneuver updates as you drag. Maneuvers (and whether they are armed) are saved with the world.

### Flying a burn

In flight, the orbit card shows the next burn: delta-v, burn time and time to start. A navball marker points along
the burn. The countdown runs to **half the burn before the node**, so the burn is centred on it. The node is done when
less than 0.1 m/s is left.

### Auto-burn

A maneuver with **Auto-burn: on** flies itself: the ship turns to the burn (starting 30 s before it, setting *Align
before auto-burn*) and its thrusters fly it. On foot, your jetpack does. It flies only the burn you placed: there is
no automatic route planning.

## Attitude hold

| Key | Does |
|---|---|
| `;` | Hold on / off (seated) |
| `Ctrl` + `;` | Pick the mode: prograde, retrograde, normal, anti-normal, radial out, radial in, level |

The ship turns at 30°/s by default (*Attitude hold turn rate*, [Settings](Settings)). The cockpit HUD's **align
button** shows the hold and lights up while holding.

## Targets

You can target a planet or moon, a sector or rock, or a ship or station (your own, and contacts you have seen; see
[Sensors and Contacts](Sensors-and-Contacts)).

- **`N`** over something targets it. Press again for the next thing under the cursor. Press it on the target alone to
  clear it. Right-click also works: when several things are under the cursor, the menu lists each one.
- The **target list** under the sector list shows your ships and known contacts (nearest first), then the planets and
  moons, with distances. Click a row to target it.
- The target is bracketed on the map. Your path's **closest approach** is marked at any distance, for example
  "closest 1,240 km in 2:10:00 · 380 m/s" (for a planet: the altitude you pass at). It becomes a **rendezvous** when you
  come close enough to meet.
- The **target card** at the foot of the map gives its full orbit (Ap / Pe / e, inclination, node, argument of
  periapsis, period, semi-major axis), where it is now, how it compares with your orbit (Ap / Pe differences, the
  angle between the planes, how far ahead or behind) and the closest approach.
- In flight, `N` targets the body or contact marker nearest the crosshair. The target is saved with the world.

## The Rendezvous tab

The map's third tab shows your planned path relative to your target, in the target's own frame, with the zone where
you would meet it. You can edit maneuvers there just as on the map.

With a **planet or moon** targeted it shows a **porkchop plot**: departure time against flight time, coloured by total
delta-v, with your current plan marked as a cross. Use it to pick a good transfer window.

## The Contacts tab

The map's GPS tab becomes a Contacts list. See [Sensors and Contacts](Sensors-and-Contacts#the-contacts-tab).

## Map settings

Your own (this PC): *Orbital map*, *Maneuver nodes*, *Predicted orbit segments* (3), *Map text size* (1.3x), and under
Advanced: zoom-out limit, free camera, hide the game's sector grid, rings on the map. See [Settings](Settings).
