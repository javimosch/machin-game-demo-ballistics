# machin-game-demo-ballistics

An **interactive cannon sim** with trajectory prediction, drag, wind, and hit detection. Aim with UP/DOWN, adjust power with LEFT/RIGHT, fire with SPACE. The predicted trajectory shows where the projectile will land before you pull the trigger.

Part of [**awesome-machin**](https://github.com/javimosch/awesome-machin).

```
       o   ← target          machin — ballistics
      /|\                     Interactive cannon with drag + wind
    ←═══╗  ← cannon          Predicted trajectory (dim dots)
   ↑ angle | ← power         Projectile trail + hit/miss detection
```

## Why it exists

One step toward Tier 4's combat sim: the physics of a projectile under **gravity + drag + wind**, integrated at a fixed timestep, with a real-time interactive UI. The same integrator drives both the **predicted trajectory** (shown before firing) and the **live projectile** (during flight).

| what | why |
|---|---|
| **Ballistic integrator** | Euler integration over a fixed timestep (`1/60s`). Three forces: gravity (`-12 m/s²`), quadratic drag (`-0.003·|v|·v`), and constant cross-wind (`0.4 m/s` in X). |
| **Trajectory prediction** | Before firing, runs the same integrator forward and draws every 3rd step as a dim dot. Lets you dial in the shot. |
| **Projectile physics** | Muzzle velocity from `angle` and `power`. Trail of past positions rendered as fading dots. Impact detection against a ground-plane + radial hit check. |
| **Interactive controls** | UP/DOWN adjust elevation (5–85°), LEFT/RIGHT adjust power (4–50 m/s). SPACE fires. R resets camera. WASD + mouse fly camera to orbit and inspect trajectories. |
| **Hit/miss feedback** | Bright "HIT" or "MISS by Xm" displayed in 3D space at the impact point. Target ring turns red on hit. |

## Build

```bash
./build.sh                              # → ./machin-game-demo-ballistics
./machin-game-demo-ballistics
```

Needs `machin` **v0.48.0+**, a C compiler, **raylib**, and a display.

## Controls

| key | action |
|---|---|
| UP / DOWN | increase / decrease cannon angle (5°–85°) |
| LEFT / RIGHT | decrease / increase muzzle power (4–50) |
| SPACE | fire! |
| WASD | fly camera around the scene |
| Mouse | look around |
| Q / E | fly up / down |
| Shift | boost camera speed |
| R | reset camera |
| Esc | quit |

## How it works

### Physics integrator

```mfl
// per fixed timestep (1/60s):
speed = length(velocity)
drag = DRAG_COEFF * speed
vx += (-drag * vx + WIND_X) * dt
vy += (-drag * vy + GRAVITY) * dt
vz += -drag * vz * dt
x += vx * dt
y += vy * dt
z += vz * dt
```

The same loop drives both prediction and flight. `compute_traj()` runs it forward from the muzzle position with the current angle/power and stores every position.

### Trajectory prediction

Drawn as dim blue dots every 3rd step — visible only during the aiming phase. Updates in real-time as you adjust angle and power.

### Hit detection

When the projectile's Y drops below 0 (ground), the horizontal distance to the target center is checked against `target_r = 1.2`. On hit, the target turns red and "HIT" appears. On miss, the distance is shown.

## License

MIT
