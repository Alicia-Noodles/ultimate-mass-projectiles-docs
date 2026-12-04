# Choose a firing node


| What you are firing | In standalone play | From multiplayer player input |
| --- | --- | --- |
| One projectile definition | **Spawn Projectile** on UMP World Subsystem | **Fire Projectile** on the player’s owned UMPNetwork endpoint |
| A spread from one definition | **Spawn Cone** with a spawn request | **Fire Projectile** with the registered definition, count and formation |
| A compiled Pattern Graph | **Play Pattern** on UMP Pattern Scheduler | **Fire Pattern** with the registered graph, aim and Predict setting |

A **Projectile Definition** describes one round. A **Pattern Graph** schedules rounds and reacts to events. Assign a definition to the graph in Graph settings. To execute that graph, pass the graph asset to the scheduler or endpoint.

[Wire a cone](spread.md) · [Set the network muzzle](multiplayer-muzzle.md) · [Pattern activation fields](../reference/pattern-graphs.md)
