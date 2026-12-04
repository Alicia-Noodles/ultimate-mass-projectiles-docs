# Aim a seeker at the right target


**Acquisition** chooses a target. **Homing** turns the round toward it. A player’s **lock** supplies a specific target ID when the weapon uses assigned targeting.

1. In the enemy Blueprint, call **Register Target** on the UMP Target Registry. Pass **Self** and target info containing a unique positive **Stable Id** and the enemy’s team. Register once when identity is ready. Positions refresh automatically. Update registration if team or eligibility changes and unregister on End Play.
2. For automatic selection, choose **DirectHoming**, **ForwardCone**, a nonzero turn rate and enough **AcquisitionRadius** for the encounter. Set the shooter as owner and give the spawn request its team. Leave **Allow Allies** disabled for enemy-only fire.
3. For a player-selected lock, choose **Assigned** and pass the enemy’s Stable Id in **Target Id**. For a moving target, try **PredictiveHoming** to lead its motion.
4. Set **TargetLoss** to **Reacquire** and remove the first enemy during flight. Place a second eligible target in range to see whether the seeker switches.

If it follows the shooter, check the actor stored under the assigned ID, both teams, and the request’s owner. **Shooter Player Id** is damage credit and serves a different purpose.

[Motion fields and target functions](../reference/movement-and-target-selection.md)
