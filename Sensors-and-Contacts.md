# Sensors and Contacts

Beyond your own ships, **you can only target what you have seen**: by eye, with a Telescope, or with a Radar. Each
sensor counts only while its block is built, switched on and powered.

## The sensors

| Sensor | Kind | Sees | Gives you away? |
|---|---|---|---|
| Your eyes / cockpit | — | Everything within 20 km | No |
| **Telescope** | Passive, optical + infrared | Sunlit ships and rocks far off (optical); warm hulls, day or night (infrared) | No (except when ranging your target, see below) |
| **Radar** | Active | Every contact in reach at once, fast and exact | **Yes**: anyone about twice as far away sees you |

### Rough ranges

| Target | Telescope, optical (sunlit) | Telescope, infrared | Radar, full power |
|---|---|---|---|
| A 1.5 km rock | ~1,500 km | — | ~950 km |
| A 150 m station / hull | ~275 km | ~100 km (warm hull) | ~300 km |

What changes them:
- **Optical** needs sunlight on the target: nothing in a planet's shadow and nothing within 15° of the sun. Light
  reflected from a nearby planet helps. A target seen against a planet's sunlit face is harder to see (down to a
  quarter of the range).
- **Infrared** depends on how warm the target is.
- **Radar** range grows with the target's size and with transmit power (to the fourth root). Nothing sees through a
  planet.

### The Radar's Transmit Power slider

The Radar has a **Transmit Power** slider in its terminal (0 to 100 %). Less power means less range, less power drawn,
and a smaller distance at which others notice you. At full power it draws much more than the block's idle draw.

## Detected or tracked

Seeing something is not the same as knowing its orbit.

| State | Shown as | What you get |
|---|---|---|
| **Detected** | "≈ name", distance rounded | A direction and a rough distance. No orbit, so no closest approach or rendezvous. |
| **Tracked** | name, exact distance | Its orbit is known: closest approach, rendezvous, orbit cards |

- Eyes and radar track at once.
- A telescope alone needs **2 minutes** of watching (an orbit fit needs an arc of bearings). Progress shows as
  "tracking 40%".
- A telescope on **your current target** uses its laser rangefinder and tracks 12x faster (10 s). Like radar, this
  gives you away.
- Watching progress is kept while the target is out of sight.

## The Contacts tab

The map's GPS tab becomes a **Contacts** list: the game's own screen (search, sort by name or distance, folding
groups, the eye icon) over the mod's list.

| Group | Contains |
|---|---|
| Your ships | Your grids |
| Contacts | Everything your sensors have seen |
| Planets and moons | The bodies |
| Sectors | The sectors |
| Places | Your GPS points, where they truly are |
| Hidden | Rows you put away with `Del` |

- Distances are true, even across planets.
- **Select** a row to target it. Its **eye** pins it to the HUD.
- **`Del`** hides a ship, body or sector (under Hidden; `Del` there brings it back). On a place, it deletes that GPS
  point.
- **`F2`** renames a row. Renaming a place renames its GPS point.
- Your real GPS data is never changed by the list itself. A GPS point added from the tab is a real one and shows
  under Places.
- Pins, names and hidden rows are saved with the world.

The HUD marks your target, what you pinned, and contacts within 50 km. Everything else lives in the list. New
contacts are announced with a toast.

## Settings

| Setting | Default | Scope |
|---|---|---|
| Contacts tab | on (applies after a world reload) | this PC |
| Contacts must be detected (Advanced) | on (off: everything is known) | this PC |

See [Settings](Settings).
