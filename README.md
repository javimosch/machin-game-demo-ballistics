# machin-game-demo-ballistics

An **interactive cannon sim** with trajectory prediction, drag, wind, and hit detection. Aim with UP/DOWN, adjust power with LEFT/RIGHT, fire with SPACE. A predicted trajectory (dim dots) shows the arc before you shoot — same paths the projectile will actually fly.

Part of [**awesome-machin**](https://github.com/javimosch/awesome-machin) and the gamedev siblings:

- [cloth](https://github.com/javimosch/machin-game-demo-cloth)
- [ropes](https://github.com/javimosch/machin-game-demo-ropes)
- [sand](https://github.com/javimosch/machin-game-demo-sand)
- [softbody](https://github.com/javimosch/machin-game-demo-softbody)

```
        o    <- target         machin -- ballistics
        |                      Interactive cannon with drag + wind
       ___                     Predicted trajectory (dim dots)
      |   |   <- cannon        Projectile trail + hit/miss
     /_____/                   (auto-resets after 2 s)
    ^ angle | <- power
```

## Why it exists

A pull-toward-target projectile with **gravity + quadratic drag + cross-wind**, integrated at a fixed timestep. Two forces drive the demo:

- The same single Euler step (`sim_step`) is the prediction AND the flight. The dots you see while aiming are computed by the exact code that runs the projectile.
- An aiming / flight / impact FSM keeps the inputs / render partitioned — `main` is one flat loop over a `Shoot` struct.

| what | why |
|---|---|
| **One integrator, two callers** | `compute_traj` (prediction) and the in-flight loop call `sim_step`. They cannot drift. Read the source — that's the whole trick. |
| **`Shoot` + `Projectile` structs** | All aim/fire/impact state lives on `s`; no scattered top-level floats. `main` is a flat FSM, not a 200-line procedural wall. |
| **Predicted trajectory cached only when aiming** | 500-step sim × 60 FPS would be wasted work during flight/impact. The dot trail is gated on `phase == 0`. |
| **Interactive controls** | UP/DOWN elevation (5°–85°), LEFT/RIGHT power (4–50 m/s). SPACE fires. R resets the camera. WASD + mouse fly camera. |
| **Hit/miss feedback** | Bright "HIT" or "MISS by Xm" at the impact point. Target ring flips red on hit, then auto-resets after 2 s. |

## Build

```bash
./build.sh                              # -> ./machin-game-demo-ballistics
./machin-game-demo-ballistics
```

Needs `machin` **v0.48.0+** ([install](https://github.com/javimosch/machin)), a C compiler, **raylib**, and a display.

## Controls

| key | action |
|---|---|
| UP / DOWN | elevation (5°–85°) |
| LEFT / RIGHT | muzzle power (4–50) |
| SPACE | fire |
| WASD | fly camera around the scene |
| Mouse | look around |
| Q / E | fly up / down |
| Shift | boost camera speed |
| R | reset camera |
| Esc | quit |

## How it works

### One integrator, two callers

```mfl
// per fixed timestep (1/60 s):
spd = length(v)
drag = DRAG_COEFF * spd
v += (-drag * v + (WIND_X, GRAVITY, 0)) * dt
p += v * dt
```

Wrapped in `sim_step(x, y, z, vx, vy, vz, dt, wind_x) -> Step` and called by both `compute_traj` and the in-flight loop. Quadratic drag means projectiles slow more at higher speeds, steepening the descent — the arrows you aim show this honestly.

### State machine

| phase | behavior |
|---|---|
| **0 (aim)** | angle/power adjustable, predicted dot trail visible, SPACE fires |
| **1 (flight)** | the projectile advances via `sim_step` per frame, trail grows by `append` |
| **2 (impact)** | HIT/MISS shown for 2 s, then auto-resets to phase 0 |

### Hit detection

When the projectile crosses `y < 0` (ground), the horizontal distance to the target center is checked against `target_r = 1.2`. On hit, the target goes red and `HIT` flashes. On miss, the miss distance is shown.

## License

MIT
