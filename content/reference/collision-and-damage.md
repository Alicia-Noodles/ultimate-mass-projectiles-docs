# Collision and damage

Enable bCollisionEnabled on the definition. For channel queries, enable query collision on the target’s capsule or mesh and make it block the definition’s Channel. Use a line for point shots or enable bSphereSweep and choose a radius. Call RegisterTargetTeam on the world subsystem to give a damage receiver a collision team. RegisterTarget on the target registry serves homing separately.

To receive damage, add UMPDamageable under the target Blueprint’s Class Settings. Implement Receive Projectile Damage, break Impact, and subtract Damage from Health on authority. ShooterPlayerId carries the firing player’s ID even if the pawn has been destroyed. A value of −1 means the shot has no player attribution. If you also enable bStandardDamage, route only one callback into your health subtraction.

## World events

**`FUMPImpactEvent OnProjectileHit`**  
Reports a resolved hit to listeners outside the Mass movement loop.

**`FUMPImpactEvent OnProjectileBlocked`**  
Reports a blocking contact through the world's impact dispatcher.

**`FUMPImpactEvent OnProjectileDamagedActor`**  
Delivered with resolved projectile attribution and hit data when the damage pipeline reports damage to an actor.

**`FUMPRemovalEvent OnProjectileDestroyed`**  
Signals projectile removal with the projectile ID and simulation tick.

**`FUMPRemovalEvent OnProjectileExpired`**  
Signals lifetime or bounds expiration with the projectile ID and simulation tick.

**`FUMPRemovalEvent OnPathCompleted`**  
Signals completion of a projectile path with the projectile ID and simulation tick.

**`FUMPMovementEvent OnMovementChanged`**  
Reports movement changes from the fixed-step simulation to interested listeners.

## Damage event payload

**`int64 ProjectileId = 0`**  
Projectile key associated with this contact. Interpret it in the session that produced the event.

**`FGuid Session`**  
Simulation generation that owns the projectile identity.

**`int32 Ordinal=1`**  
Orders contacts for this projectile and disambiguates multiple contacts on one simulation tick.

**`EUMPContactOutcome Outcome=EUMPContactOutcome::Stop`**  
Resolved surface response, including separate penetration entry and exit events.

**`float IncomingPoints=0`**  
Dimensionless projectile energy immediately before resolving this contact.

**`float RemainingPoints=0`**  
Dimensionless projectile energy after resolving the surface response.

**`float RemainingSeconds=0`**  
Unconsumed simulated time in the fixed step after this contact.

**`FVector OutgoingVelocity=FVector::ZeroVector`**  
Resolved world-space velocity in centimetres per second after contact.

**`bool bContinues=false`**  
Whether the resolved response allows this projectile to continue.

**`bool bDamageApplied=false`**  
Damage dispatch status associated with this event.

**`int32 DefinitionId = -1`**  
Definition index carried by the contact. Use the firing player's ShooterPlayerId for attribution.

**`int64 SimulationTick = 0`**  
Fixed simulation step on which collision was resolved.

**`FHitResult Hit`**  
Unreal query result containing contact geometry and any available actor, component and material references.

**`float Damage = 0`**  
Gameplay damage amount computed for this contact.

**`FName DamageTag`**  
Game-defined damage category copied from the projectile definition.

**`FVector Velocity = FVector::ZeroVector`**  
Incoming world-space velocity in centimetres per second.

**`FVector IncomingDirection = FVector::ForwardVector`**  
World-space direction of travel into the contacted surface.

**`int32 TeamId = 0`**  
Gameplay team carried by the projectile at impact.

**`TWeakObjectPtr<AActor> Owner`**  
Weak firing-owner reference. It can expire before the projectile hits.

**`int32 ShooterPlayerId = INDEX_NONE`**  
Server-side APlayerState::GetPlayerId() captured at firing, or -1 for an unattributed shot.

**`TWeakObjectPtr<APawn> Instigator`**  
Weak pawn attribution. Use ShooterPlayerId to identify the firing player after the pawn is destroyed.

**`TEnumAsByte<EPhysicalSurface> Surface = SurfaceType_Default`**  
Physical surface selected from the hit for effects and gameplay modifiers.
