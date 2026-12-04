# Spawning and cleanup

For a shotgun, pass one request to SpawnCone with Count 7 and HalfAngleDegrees 10. For a rotating emitter, put the request in a stream config and set ProjectilesPerSecond and YawDegreesPerSecond. Keep the stream ID and call StopStream on release or End Play. To remove all shots from one weapon, give its requests the same EmitterId and call ClearEmitter.

## World subsystem functions

### SpawnProjectile

`int64 SpawnProjectile(const FUMPSpawnRequest& Request)`

Returns zero on invalid input or overload. IDs are monotonic and never recycled during this world session.

### SpawnBurst

`TArray<int64> SpawnBurst(const FUMPSpawnRequest& Request, int32 Count)`

Spawns Count shots from one launch request with per-shot seeds. World capacity and batch limits can shorten the returned array.

### SpawnBatch

`TArray<int64> SpawnBatch(const TArray<FUMPSpawnRequest>& Requests)`

Creates projectiles in this world from individual requests. Match results to input order. Capacity can truncate the array and rejected entries can have ID zero.

### SpawnRadial

`TArray<int64> SpawnRadial(const FUMPSpawnRequest& Request, int32 Count, FVector Normal = FVector::UpVector)`

Radial plane is perpendicular to Normal.

### SpawnCone

`TArray<int64> SpawnCone(const FUMPSpawnRequest& Request, int32 Count, float HalfAngleDegrees = 10)`

Uses Request.Definition and the seeded spread around Request.Direction. HalfAngleDegrees is the cone half-angle in degrees. Returns local projectile IDs subject to spawn limits.

### StartStream

`int64 StartStream(const FUMPStreamConfig& Config)`

Returns zero if invalid. Streams are fixed-step scheduled and bounded by global limits.

### StopStream

`bool StopStream(int64 StreamId)`

Stops future emissions by stream ID. Returns false if no such stream exists. Previously spawned projectiles continue to simulate.

### RemoveProjectile

`bool RemoveProjectile(int64 Id)`

Removes the live projectile identified by its world-local ID. Returns whether removal succeeded.

### ClearEmitter

`int32 ClearEmitter(int64 EmitterId)`

Stops matching streams, removes active projectiles with the supplied emitter key and returns the number of projectiles removed.

### ClearAll

`void ClearAll()`

Also stops continuous streams. Does not reset the monotonic ID or simulation tick.

### GetActiveCount

`int32 GetActiveCount() const`

Number of live projectiles tracked by this world's simulation.

### GetPerformanceStats

`FUMPPerformanceStats GetPerformanceStats() const`

Copies this world's latest simulation, contact and presentation measurements. Timing fields ending in Ms use milliseconds.

### GetProjectileState

`bool GetProjectileState(int64 Id, FUMPProjectileState& State) const`

Copies the simulation state for a live local projectile ID. Read State only when this returns true.

### SetRenderingEnabled

`void SetRenderingEnabled(bool bEnabled)`

Toggles projectile presentation in this world. Use this when measuring the simulation independently of visual synchronization.

### IsRenderingEnabled

`bool IsRenderingEnabled() const`

Reports whether projectile rendering is enabled for this simulation world.

### RegisterDefinition

`int32 RegisterDefinition(UUMPProjectileDefinition* Definition)`

Cached once per world. Returned index is world-local, not a network/asset ID.

### EmitMuzzleFlash

`void EmitMuzzleFlash(class UUMPVisualProfile* Profile, FVector Location, FRotator Rotation)`

Queue one cosmetic, channel-driven flash at the muzzle. Aim's local +X is forward.

### GetActiveSurfaceMarkCount

`int32 GetActiveSurfaceMarkCount() const`

Number of channel-projected static marks within their display lifetime.

### RegisterTargetTeam

`void RegisterTargetTeam(AActor* Actor,int32 Team)`

Associates a live actor with its gameplay team for collision filtering. Register the actor with the targeting registry separately if guidance should acquire it.

### SetVisualBackend

`void SetVisualBackend(EUMPVisualBackend Backend,int32 Quality=2)`

Switches the world renderer and rebuilds presentation for active shots. Quality is clamped to 0 through 3.

## Reading a live shot

Pass the ID returned by SpawnProjectile to GetProjectileState. Branch on its Boolean result before reading State. A projectile can expire or hit something between calls. EmitterId groups shots for cleanup, TargetId names a registered target, and NetworkDefinitionId selects a reusable asset. Keep these separate from the live shot ID.

**`int64 Id = 0`**  
World-local projectile ID used to query or remove this live entity.

**`FVector Position = FVector::ZeroVector`**  
Current simulated world position in centimetres.

**`int64 ParentProjectileId=0`**  
Session-local authoritative parent ID, including on remote graph descendants.

**`int32 TeamId=0`**  
Gameplay team copied from the launch request.

**`FVector PreviousPosition = FVector::ZeroVector`**  
World position at the beginning of the last simulated movement segment.

**`FVector Velocity = FVector::ZeroVector`**  
Current world velocity in centimetres per second.

**`FVector InitialVelocity = FVector::ZeroVector`**  
World-space launch velocity in centimetres per second, retained for comparison with current motion.

**`FVector Direction = FVector::ForwardVector`**  
Current normalized world-space direction of travel.

**`float Age = 0`**  
Elapsed simulated lifetime in seconds.

**`int64 SpawnTick = 0`**  
World fixed-step counter at creation.

**`int32 DefinitionId = INDEX_NONE`**  
World-local configuration index assigned when registering the projectile definition.

## Spawn request fields

**`TObjectPtr<UUMPProjectileDefinition> Definition = nullptr`**  
Projectile definition to register and use for this shot.

**`FVector Position = FVector::ZeroVector`**  
World-space position in centimetres. At spawn, this specifies the launch origin.

**`FVector Direction = FVector::ForwardVector`**  
World-space aim vector used to initialize the launch velocity.

**`TWeakObjectPtr<AActor> OwnerActor`**  
Weak owner reference used by collision filtering and hit attribution.

**`TWeakObjectPtr<APawn> InstigatorPawn`**  
Weak pawn reference passed through to the damage pipeline.

**`TArray<TObjectPtr<AActor>> IgnoredActors`**  
Additional actors excluded from collision queries for this shot.

**`TArray<TObjectPtr<UPrimitiveComponent>> IgnoredComponents`**  
Additional primitive components excluded without ignoring their entire owning actors.

**`float DamageMultiplier = 1`**  
Per-shot multiplier applied to the definition's gameplay damage.

**`float SpeedOverride = 0`**  
Zero uses definition speed. Otherwise a nonnegative speed in cm/s.

**`int64 OwnerId = 0`**  
Gameplay owner key carried by the projectile. Player damage attribution is tracked separately.

**`int64 EmitterId = 0`**  
Groups projectiles for emitter cleanup and identifies graph lineage when supplied by the scheduler.

**`int32 TeamId = 0`**  
Gameplay team key used by target and collision filters.

**`int32 RandomSeed = 12345`**  
Initial random stream seed for reproducible spawn variations.

**`int32 TargetId = 0`**  
Stable target registry ID for assigned guidance. Automatic acquisition uses the movement definition.

**`int32 SimulationFlags = 0`**  
Caller-supplied simulation bits copied into the projectile identity fragment.

## Stream configuration

**`FUMPSpawnRequest Spawn`**  
Launch request reused for stream emissions.

**`float ProjectilesPerSecond = 60`**  
Requested emission rate in simulation seconds, subject to world spawn limits.

**`float Duration = 0`**  
Zero means until StopStream. Duration is simulation time, not wall time.

**`float YawDegreesPerSecond = 0`**  
Yaw rotation in degrees per simulation second applied to the stream launch direction.
