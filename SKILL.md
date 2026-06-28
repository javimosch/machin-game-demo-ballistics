---
name: machin-game-demo-ballistics
description: Build, run, and modify machin-game-demo-ballistics — an interactive cannon sim with trajectory prediction, drag, wind, and hit detection. Use when working on this repo or as the reference for ballistic physics (quadratic drag, Euler integration, shared prediction + flight integrator) in machin.
---

# machin-game-demo-ballistics

An **interactive cannon sim**: aim with UP/DOWN, adjust power with LEFT/RIGHT, fire with SPACE. A predicted trajectory (dim dots) shows the arc before you shoot. The projectile integrates gravity + quadratic drag + wind at a fixed timestep.

Part of the gamedev sibling demos:

- [cloth](https://github.com/javimosch/machin-game-demo-cloth)
- [ropes](https://github.com/javimosch/machin-game-demo-ropes)
- [sand](https://github.com/javimosch/machin-game-demo-sand)
- [softbody](https://github.com/javimosch/machin-game-demo-softbody)

> Shared game-dev setup, the FFI surface, and the MFL gotchas (int/float wrap, < -x lexer trap, struct-mutation writeback, []…{} literal pattern, empty-init-then-append) live in the canonical **[machin-gamedev skill](https://github.com/javimosch/machin/blob/main/skills/machin-gamedev/SKILL.md)**. This file covers the specifics of this demo.

## Build & run

```bash
./build.sh                                   # -> ./machin-game-demo-ballistics
./machin-game-demo-ballistics
```

Needs `machin` **v0.48.0+**, a C compiler, **raylib**, and a display.

## Architecture (vs the gamedev substrate)

The substrate (math3d, raylib FFI block, helpers, `FlyCam`) is verbatim from the gamedev template. The deltas are:

| block | role |
|---|---|
| `Step` struct + `sim_step(...)` | the ONE ballistic integrator. Returns a `Step` (pos fields + vel fields). Quadratic drag, gravity, constant cross-wind, fixed `PHYS_DT`. |
| `compute_traj(...)` | calls `sim_step` in a loop, accumulates a `[]Vec3` of positions, breaks at `y < 0`. |
| `Projectile` + `Shoot` structs | `Projectile` bundles `(pos, vel)`. `Shoot` bundles angle, power, phase, projectile, trail, hit, timer. `main` is one flat FSM loop over `s`. |
| `shoot_new` / `shoot_muzzle` | state init + muzzle velocity from `angle`/`power`. |

The `main` loop:

1. read input (only in phase 0)
2. advance the projectile via `sim_step` (only in phase 1)
3. tick the impact countdown (only in phase 2)
4. recompute the predicted trajectory (only in phase 0 — that's the gating trick)
5. render

## Constants

| const | value | effect |
|---|---|---|
| `GRAVITY` | -12.0 | downward acceleration (m/s²) |
| `DRAG_COEFF` | 0.003 | quadratic drag factor (multiplies `-|v|·v`) |
| `WIND_X` | 0.4 | constant cross-wind in +X (m/s) |
| `PHYS_DT` | 1/60 | fixed timestep |
| `MAX_STEPS` | 500 | cap on prediction AND trail length |
| `TRAJ_EVERY` | 3 | draw every Nth step of the prediction |
| `CANNON_X/Y/Z` | 0.0/0.5/8.0 | cannon pivot |

## Patterns worth copying

- **ONE integrator, two callers.** `compute_traj` and the in-flight loop both call `sim_step`. To change the physics, edit one function. There is no second copy to keep in sync.
- **State structs instead of scattered floats.** `main` declares one `s := shoot_new()` and never reaches for a top-level float. Adding state means adding a field, not a new var + every callsite.
- **Refactor-friendly return shape.** `sim_step` returns a `Step` struct (not 6 separate `float`s or a tuple). Struct literals + field reads sidestep the multiple-return-assignment semantics in MFL.
- **Gate expensive work on the phase that needs it.** The trajectory is only recomputed in phase 0. During flight, the dim dots aren't drawn anyway, so the sim doesn't run.
- **Trail as a `[]Vec3` slice with append.** The cap (`MAX_STEPS`) prevents unbounded growth.
- **`SetTargetFPS(60)`.** Rate-locks the loop so the sim matches wall-clock; otherwise the `dt > 0.1` fallback fires on slow frames and the prediction no longer matches reality.

## Modifying

- **Gravity**: change `GRAVITY`. Negative = down, 0 = space, positive = anti-gravity.
- **Drag**: change `DRAG_COEFF`. 0 = vacuum (perfect parabola), >0.01 = thick atmosphere.
- **Wind**: change `WIND_X`. Positive = rightward, negative = leftward, 0 = no wind.
- **Target position**: change `tgt` in `main`. To randomize, use `rngf`.
- **Projectile color**: change `col(255, 200, 80)` in the firing render section.
- **Add a second target**: extend `Shoot` with `targets []Vec3` and iterate on hit-detect. The FSM doesn't change.

## Future

- **Multiple target types** — moving, airborne, different elevations.
- **Wind indicator** — a visual arrow + streamer showing wind direction and strength.
- **Muzzle velocity variation** — slight per-shot randomness to simulate cannon inaccuracy (use `rngf`).
- **Terrain collision** — hit a heightfield, not a flat plane (replace the `py < 0.0` check with a heightmap lookup).
- **Score / round system** — N shots, accuracy percentage, best-of session.
