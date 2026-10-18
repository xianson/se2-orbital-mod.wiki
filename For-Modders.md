# For Modders

## The Orbital API (`OrbitalMod.OrbitalApi`, version 3)

Other mods can read the Orbital Mod's state, and ask for a few things, through one class: `OrbitalMod.OrbitalApi`. The
full reference with every member and signature is in the repository:
[`docs/API.md`](https://github.com/xianson/se2-orbital-mod/blob/master/docs/API.md).

| Area | What you get |
|---|---|
| Solar system | The bodies (star first, then planets and moons), their parameters, states, orbits, spin, and where each planet sits in the world |
| Frames | Every group of grids on an orbit: body, members, orbit, state. Lock-free `Peek*` reads for per-frame use. |
| Grids | Any grid's frame, orbit, summary and status; what Orbital wrote into its physics velocity (`TryGetGridEdits`) |
| Orbit math | Propagate, convert, apsides and times, sampled paths into your buffer, on any element set |
| Time warp | The clock, warp levels, request a warp factor, a stop time |
| The local player | Orbit, maneuver nodes, next burn, attitude hold, target, closest approach |
| Sites and contacts | Encounter sites, what the player has detected |
| Re-entry | Speed caps, entry bands, heat, wear, the true air state of a railed re-entry, the player's next pass |
| Settings | Every setting, its value, menu label / group / tier, who may change it, reset a group |

### How to call it

SE2 compiles each mod separately, so you cannot reference this mod. Use reflection:

1. Find the type `OrbitalMod.OrbitalApi` in `AppDomain.CurrentDomain.GetAssemblies()`.
2. Read the `const int Version` with `FieldInfo.GetRawConstantValue()`. Check `Version >= n` for version n's members.
3. Find each member by name **and parameter types** (`GetMethod(name, Type[])`; `out` parameters are
   `typeof(T).MakeByRefType()`), and bind it once as a typed delegate (`Delegate.CreateDelegate(type, method, false)`).
4. Look again when the number of loaded assemblies changes, in case the Orbital Mod loads after yours.

```csharp
delegate long FrameOfFn(Entity grid);
delegate bool OrbitSummaryFn(long frameId, out double periapsisAltitude, out double apoapsisAltitude,
                             out double period, out double inclination);
static FrameOfFn _frameOf; static OrbitSummaryFn _orbit; static int _asmCount = -1;

static bool OrbitOf(Entity grid, out double pe, out double ap)
{
    pe = ap = 0;
    var asms = AppDomain.CurrentDomain.GetAssemblies();
    if (asms.Length != _asmCount)
    {
        _asmCount = asms.Length; _frameOf = null; _orbit = null;
        foreach (var a in asms)
        {
            var t = a.GetType("OrbitalMod.OrbitalApi");
            if (t == null) continue;
            if ((int)t.GetField("Version").GetRawConstantValue() < 1) break;
            var d = typeof(double).MakeByRefType();
            var frameOf = t.GetMethod("GetFrameOf", new[] { typeof(Entity) });
            var orbit = t.GetMethod("TryGetFrameOrbitSummary", new[] { typeof(long), d, d, d, d });
            if (frameOf == null || orbit == null) break;
            _frameOf = (FrameOfFn)Delegate.CreateDelegate(typeof(FrameOfFn), frameOf, false);
            _orbit = (OrbitSummaryFn)Delegate.CreateDelegate(typeof(OrbitSummaryFn), orbit, false);
            break;
        }
    }
    if (_frameOf == null || _orbit == null) return false;   // not installed, or too old
    long frame = _frameOf(grid);
    return frame >= 0 && _orbit(frame, out pe, out ap, out _, out _);
}
```

### Rules worth knowing

- **Types:** signatures use only .NET and engine types. An orbit is always **eight doubles**: a, e, i, Ω, ω, ν at the
  epoch, the epoch (universe time, s), and μ.
- **Threads:** any thread. Members marked *frame lock* can block for a whole server step: never call them from a
  per-frame render path; use the `Peek*` members (snapshot, never blocking, never allocating) there.
- **Never call the API while holding a lock of your own.**
- **Stability:** members are only added, never changed or overloaded. A new shape gets a new name.
- **Where it answers:** where the server runs (single player, a host). A remote multiplayer client gets nothing yet.
- **No writes that move things.** Setting orbits, teleports or frame merges are deliberately not exposed.

## Adding your own section to the Mods settings tab

Any mod can add a section to the shared **Mods** tab without sharing code, through the `ModSettings/v1` Tag contract:
find the `TabItem` tagged `"ModSettings/v1"` in the Options screen (or add one: header "Mods", a `ScrollViewer` around a
`StackPanel` tagged `"ModSettings/v1/host"`), then add an `Expander` tagged `"ModSettings/v1/<YourModId>"`. Details:
[`docs/API.md` (Settings)](https://github.com/xianson/se2-orbital-mod/blob/master/docs/API.md#settings).

## How it works with the Aerodynamics Mod

The two mods compile apart and meet only by reflection, one link each way:
- Orbital finds `AeroMod.AeroApi` only through `Scripts/Simulation/Api/AeroLink.cs` (the last loaded copy, re-bound
  after a reload). It registers as Aero's re-entry plasma source and reads aerobraking drag, the border's air, the
  build-hint / flight figures and structural-failure events.
- Aero finds `OrbitalApi` only through its own `Api/OrbitalLink.cs`, reading a railed grid's true air state
  (`TryGetEntryState2`) and Orbital's velocity edits (`TryGetGridEdits`).
- `tools/check_contract.sh` checks both directions from source (names, signatures, no overloads, the one-link rule).

Full table: [`docs/API.md` (The Aerodynamics Mod)](https://github.com/xianson/se2-orbital-mod/blob/master/docs/API.md#the-aerodynamics-mod).
The Aerodynamics side: [its wiki](https://github.com/xianson/se2-aerodynamics-mod/wiki).

## Working on the mod itself

| Doc | What |
|---|---|
| [`docs/ARCHITECTURE.md`](https://github.com/xianson/se2-orbital-mod/blob/master/docs/ARCHITECTURE.md) | How it works: frames, rails, the server and client ticks, warp, entry, encounters, threading, persistence |
| [`docs/REFLECTION_AND_WHITELIST.md`](https://github.com/xianson/se2-orbital-mod/blob/master/docs/REFLECTION_AND_WHITELIST.md) | Every reflection use into the engine (keep it current with every change) |
| `Scripts/Simulation/*/README.md` | One README per feature folder |
| [`tools/harness/README.md`](https://github.com/xianson/se2-orbital-mod/blob/master/tools/harness/README.md) | Driving the game from a shell |

### Tests, three tiers

| Tier | Command | Time | When |
|---|---|---|---|
| Fast gate | `tools/test_fast.sh` | about a minute, no game | Every change. The scripts compiled exactly as the game compiles them (ModCheck), the cross-mod contract, every offline suite in `Tests/` (~4,480 checks). |
| Smoke | `tools/harness/test_smoke.sh` | ~3 min, one launch | Engine-facing changes |
| Integrate | `tools/harness/test_integrate.sh` | ≤ 5 min, one launch, both mods | Before merging a batch |
| Long | `tools/harness/test_all.sh` | ~1 h | Releases, bug hunts |

Put logic in the game-free core (`Scripts/Simulation/Core`) so the fast gate covers it.

- `test_fast.sh` needs **ModCheck** (an offline compiler that matches the game's). Point `MODCHECK=` at your copy of
  `ModCheck.csproj`. **[PLACEHOLDER: public location of ModCheck]**
- `check_contract.sh` looks for the Aerodynamics Mod's source next to this one (`../Aerodynamics Mod/Scripts`; override
  with `AERO=`) and skips if it is absent.

### The in-game harness

- The dev harness runs only when `%TEMP%\OrbitalMod\dev.flag` exists (`tools/harness/relaunch.sh` creates it).
  Players never have it.
- It polls `%TEMP%\OrbitalMod\cmd.txt` and writes `status.txt`. `tools/harness/orb.sh "cmd" ...` sends commands and
  prints the reply. Every name the scripts depend on is listed in `tools/harness/COMMANDS.md`.
- **Every script that launches the game kills the running game first. Never run one while someone is playing.** None
  saves the player's world (`save` only writes the harness's own "Orbital Test World").
- The flag also turns on the mod's narrated log lines (frame events, encounters, contacts, hitches).

### Mod-script gotchas

- Never use `var` for an array of a mod-defined type: the game rejects it (VRS1001) and the mod fails to load.
  ModCheck's rule MODVAR1 catches it.
- Reflection into the engine must be listed in `docs/REFLECTION_AND_WHITELIST.md`.
