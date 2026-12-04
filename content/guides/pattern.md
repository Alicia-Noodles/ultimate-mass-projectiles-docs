# Build three timed rings


![Pattern Graph editor with a live projectile formation below the graph](../assets/designer.jpg)

Create **Add → Gameplay → Projectile Pattern Graph** and assign a **Default Definition**. Try this wiring:

1. Connect **Start** to **Repeat** with **Count = 3**.
2. From **Repeat → Branch**, connect **Radial / Ring** with **Count = 16**, then **Delay** with **0.25 seconds**. Leave the end of Delay open. The branch returns to Repeat.
3. Connect **Repeat → Next** to **Stop**. Compile and save, then press Play in the graph editor. Pause and single-step to inspect a volley.
4. In gameplay, call **Play Pattern** on the world’s UMP Pattern Scheduler. Supply the graph and an activation with the emitter’s world transform, instigator, team and seed. Allow 48 spawns. Keep the instance handle to pause or cancel future emissions.

Open the shipped **Patterns/CircularBarrage** for a working ring example. [See the scheduler API and graph variables](../reference/pattern-graphs.md).
