# Fire your first projectile

Place the UltimateMassProjectiles folder in YourProject/Plugins, enable the plugin and restart. Build the project’s Win64 Development Editor target with the UE 5.8.2 C++ toolchain. The plugin uses Niagara and Enhanced Input. A native gameplay module that includes its public headers must list UltimateMassProjectiles in its Build.cs dependencies.

Create a Data Asset of class UMPProjectileDefinition in your own Content folder. Give it a mesh or visual profile, choose Straight movement and set InitialSpeed to 2000 cm/s. Leave collision disabled while checking the launch transform. The world subsystem caches the definition on first use. Restart play after editing it to test fresh settings.

Open Project Settings → Ultimate Mass Projectiles for world-wide settings. Set shared defaults there, weapon behaviour on the definition, and the muzzle, team and aim on each spawn request. Enable Show Plugin Content when you want to copy an existing graph, surface asset or Niagara listener.

## Wire a single shot

On your pawn’s fire input, get the muzzle socket’s world location and forward vector. Make a UMP Spawn Request. Set Definition, Position and Direction, set OwnerActor and InstigatorPawn to the firing pawn, then set TeamId. Call Spawn Projectile on Get UMP World Subsystem. Save the returned ID if you need to query or remove the shot. This is the standalone or authority-side route.

## Use the same request from C++

Include UMPWorldSubsystem.h. In the following pawn method, Definition is your loaded asset and Muzzle is a world-space FTransform. Call this on the game thread.

```cpp
FUMPSpawnRequest Shot;
Shot.Definition = Definition;
Shot.Position = Muzzle.GetLocation();
Shot.Direction = Muzzle.GetUnitAxis(EAxis::X);
Shot.OwnerActor = this;
Shot.InstigatorPawn = this;
if (auto* Sim = GetWorld()->GetSubsystem<UUMPWorldSubsystem>())
{
    const int64 ShotId = Sim->SpawnProjectile(Shot);
    // Zero means the shot was rejected.
}
```

## Make the target take damage

Enable **Collision Enabled** on the definition and leave **Channel** at Visibility for this test. Set the target capsule to query collision and **Block** on Visibility. Add **UMPDamageable** in the target Blueprint’s Class Settings and implement **Receive Projectile Damage**. Subtract **Impact → Damage** from Health on authority. Try 8 base damage with unit multipliers and no falloff. A direct hit should take a target from 100 HP to 92 HP.

[Spawn request pins and return values](../reference/spawning-and-cleanup.md) · [Damage event payload](../reference/collision-and-damage.md)
