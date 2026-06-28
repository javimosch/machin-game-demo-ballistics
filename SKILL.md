---
name: machin-game-demo-ballistics
description: Build, run, and modify machin-game-demo-ballistics — an interactive cannon sim with trajectory prediction, drag, wind, and hit detection. Use when working on this repo or as the reference for ballistic physics (quadratic drag, Euler integration, trajectory prediction) in machin.
---

# machin-game-demo-ballistics

An **interactive cannon sim**: aim with UP/DOWN, adjust power with LEFT/RIGHT, fire with SPACE. A predicted trajectory (dim dots) shows the arc before you shoot. The projectile integrates gravity + quadratic drag + wind at a fixed timestep.

> Shared game-dev setup, the FFI surface, and gotchas live in the canonical **[machin-gamedev skill](https://github.com/javimosch/machin/blob/main/skills/machin-gamedev/SKILL.md)**. This file covers the specifics of this demo.

## Build & run

```bash
./build.sh                                   # → ./machin-game-demo-ballistics
./machin-game-demo-ballistics
```

Needs `machin` **v0.48.0+**, a C compiler, **raylib**, and a display.

## Architecture

### Constants

| const | value | effect |
|---|---|---|
| `GRAVITY` | -12.0 | downward acceleration (m/s²) |
| `DRAG_COEFF` | 0.003 | quadratic drag factor (multiplies `-|v|·v`) |
| `WIND_X` | 0.4 | constant cross-wind in the +X direction |
| `PHYS_DT` | 1/60 | fixed timestep for the integrator |

### Phases

A 3-state machine controls the demo:

| phase | behaviour |
|---|---|
| **0 (aiming)** | Angle/power adjustable. Predicted trajectory visible. SPACE to fire. |
| **1 (firing)** | Projectile advances under the physics integrator each frame. Past positions stored in `trail` and drawn as dim dots. Impact detected when `y < 0`. |
| **2 (impact)** | HIT/MISS shown for 2 seconds. Countdown timer resets to phase 0. |

### Ballistic integrator

`compute_traj(sx, sy, sz, vx, vy, vz)` runs the physics forward for up to 500 steps and returns the trajectory as a `[]Vec3`. The same integrator is used inline during the firing phase for the live projectile.

The drag model is **quadratic**: `drag_accel = -drag_coeff · |v| · v`. This produces realistic arcs — projectiles slow down more at higher speeds, steepening the descent.

### Rendering

| element | how |
|---|---|
| Cannon base | `DrawCube` (dark grey) with cross-hair lines at the centre |
| Barrel | `DrawLine3D` from pivot to muzzle, with a small `DrawSphere` at the tip |
| Predicted trajectory | `DrawSphere` every 3rd step (dim blue, small radius) |
| Projectile trail | Past positions as `DrawSphere` (warm gold, fading) |
| Projectile | `DrawSphere` (bright orange, 0.2 radius) |
| Target | `DrawSphere` (green, ring around base via `DrawLine3D` circle) |
| Ground | `DrawGrid` at y=0 |

## Patterns worth copying

- **Same integrator for prediction + execution.** The `compute_traj` function and the inline firing integrator use identical math. The prediction is trustworthy because it IS the simulation.
- **State machine for UI flow.** Three phases (aim → fire → impact) are managed by a single `phase` int. Each phase reads different inputs and draws different UI elements.
- **Trail as a slice of positions.** `trail = []Vec3{}` grows with `append` each frame during flight. Rendered by iterating and drawing small spheres. The slice is capped at 500 to prevent unbounded growth.
- **Incremental angle/power with clamped delta.** Arrow keys adjust by `40°·dt` (angle) and `20·dt` (power) — smooth, frame-rate independent. Clamped to `[5°,85°]` and `[4,50]`.
- **Hit/miss feedback with a timer.** Phase 2 shows the result for 2 seconds then auto-resets. The `timer` decrements each frame.

## Modifying

- **Gravity**: change `GRAVITY` — negative = down, zero = space, positive = anti-gravity.
- **Drag**: adjust `DRAG_COEFF` — 0 = vacuum (perfect parabola), >0.01 = thick atmosphere.
- **Wind**: change `WIND_X` — positive = rightward, negative = leftward, zero = no wind.
- **Target position**: change `target_x` and `target_z` in `main()`. To randomize, use an LCG.
- **Projectile colour**: change the `col(255, 200, 80)` in the firing render section.

## Future

- **Multiple target types** — moving targets, airborne targets, targets at different elevations.
- **Wind indicator** — a visual arrow or streamer showing wind direction and strength.
- **Muzzle velocity variation** — slight randomness per shot to simulate real cannon inaccuracy.
- **Terrain collision** — projectiles hit the ground mesh, not just a flat plane.
- **Score / round system** — N shots, count hits, display accuracy percentage.
