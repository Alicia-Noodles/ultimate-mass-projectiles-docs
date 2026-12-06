# Performance benchmarks

**Ultimate Mass Projectiles v0.17.0-rc.1** · Unreal Engine 5.8.2 · Win64

At 5,000 projectiles, a simulation step averaged **0.097 ms** with collision disabled and **12.38 ms** when every projectile hit a surface in the same step. The number of contacts landing together matters when sizing an encounter.

## Simulation and collision

Each value is the mean time in milliseconds for one fixed simulation step over six synchronized bursts. Rendering was disabled using NullRHI.

| Workload | 1,000 | 5,000 | 10,000 |
| :--- | ---: | ---: | ---: |
| Movement only | 0.024 | 0.097 | 0.217 |
| Stop on first contact | 2.34 | 12.38 | 24.63 |
| Ricochet corridor | 7.16 | 36.55 | 72.16 |
| Two layers then stop | 10.48 | 62.06 | 106.53 |
| Mixed combat | 7.61 | 39.72 | 82.19 |

The two-layer test produced five contacts per round. Each projectile entered and exited two panels, then stopped at a third surface. At 5,000 shots, that put **25,000 contacts** into one step. Collision queries alone averaged **47.80 ms**.

## Rendered Pattern Graph preview

A separate test ran a synthetic concurrent pattern in the editor preview. The step measurements include simulation and visual updates. GPU frame time measures the GPU workload for the entire preview frame. All times are in milliseconds.

| Backend | Active at peak | Mean step | Peak step | Mean GPU frame |
| :--- | ---: | ---: | ---: | ---: |
| Instanced mesh | 5,000 | 1.34 | 4.19 | 1.96 |
| Instanced mesh | 10,000 | 2.42 | 7.25 | 2.57 |
| Niagara | 5,000 | 4.92 | 11.39 | 1.71 |
| Niagara | 10,000 | 9.28 | 22.54 | 2.31 |
| Hybrid | 5,000 | 4.47 | 11.51 | 2.15 |
| Hybrid | 10,000 | 7.38 | 17.83 | 3.02 |

At 60 FPS, the full frame has about 16.67 ms available. The Niagara and Hybrid previews both exceeded that time on their slowest 10,000-projectile step. Gameplay frame rates also depend on the map, effects, networking and other game systems.

## First spawn

A 100-shot split pattern created 10 parent projectiles on its first tick. That spawn took **0.485 ms** and the complete first step took **0.917 ms**. The test used a fresh process on a machine with populated shader and asset caches. Loading custom assets for the first time can add latency.

## Test system

Windows 11 23H2, AMD Ryzen 9 5900HX, 32 GB RAM, Radeon RX 6800M, DirectX 12 and Adrenalin 26.8.1.

To measure your own map, run `UMP.Stats` and `UMP.Collision.Stats` in a Development build. Compare normal play with a burst where many projectiles hit in the same tick. [Project settings and limits](reference/project-settings-and-packaging.md)
