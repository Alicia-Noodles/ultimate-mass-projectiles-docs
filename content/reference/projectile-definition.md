# Projectile definition

The definition is shared by every round using the asset. CollisionRadius controls the query size in centimetres. VisualScale changes the mesh independently. For a ballistic round, choose Ballistic and set GravityScale. Use Phases for a round that changes behaviour in flight. Phase zero takes effect at spawn.

**`int32 NetworkDefinitionId=0`**  
Positive persistent wire ID. Zero is reserved for local definitions.

**`TObjectPtr<class UUMPVisualProfile> VisualProfile`**  
Selects the presentation profile used for projectile visuals and channel events.

**`float CorrectionDistance=100`**  
Position-deviation threshold in world centimetres for movement corrections.

**`float CorrectionAngle=12`**  
Angular deviation threshold in degrees used by the correction policy.

**`float CorrectionSpeed=100`**  
Velocity deviation threshold in centimetres per second for movement corrections.

**`float MaxCorrectionInterval=1`**  
Maximum interval in seconds used by the movement correction policy.

**`FUMPMotionOptions Motion`**  
Shared movement and acquisition settings for the selected simulation mode.

**`TArray<FUMPMotionPhase> Phases`**  
If populated, phase zero replaces SimulationMode at spawn.

**`FUMPContactOptions Contacts`**  
Optional continuation rules used when resolving contacts for this projectile definition.

**`TMap<TEnumAsByte<EPhysicalSurface>,FUMPSurface> SurfaceOverrides`**  
Per-definition responses keyed by Unreal physical surface type.

**`bool bClientMayFire=false`**  
Allows this definition through the default server permission check for client firing requests. Endpoint overrides can impose additional rules.

**`float RelevanceDistance=30000`**  
World-space distance in centimetres used by the network relevancy policy.

**`TObjectPtr<UUMPSurfaces> Surfaces`**  
Reusable physical-surface response asset for impacts caused by this definition.

**`bool bCollisionEnabled = false`**  
Requests collision checks along simulated movement segments. Disable for shots that need movement and presentation only.

**`bool bSphereSweep = true`**  
Requests a swept sphere using CollisionRadius. Disable for line queries.

**`bool bTraceComplex = false`**  
Requests complex collision geometry from the scene query. The target mesh must supply compatible collision.

**`TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility`**  
Trace channel used for channel-based collision queries.

**`FName CollisionProfile`**  
Named Unreal collision profile for profile-based queries.

**`TArray<TEnumAsByte<EObjectTypeQuery>> ObjectTypes`**  
Object types to include when selecting collision geometry by object type.

**`float BaseDamage = 10`**  
Starting gameplay damage before distance, velocity, contact and surface multipliers.

**`float FalloffDistance = 0`**  
Distance scale in centimetres for reducing damage with travel. Zero disables distance falloff.

**`bool bVelocityScaling = false`**  
Scales damage using projectile velocity relative to launch velocity.

**`bool bFriendlyFire = false`**  
Permits same-team hits through the projectile team filter.

**`bool bStandardDamage = false`**  
Enables integration with Unreal's standard actor damage dispatch.

**`FName DamageTag`**  
Game-defined name carried in the damage payload for receiver-specific responses.

**`float InitialSpeed = 2000`**  
Default launch speed in centimetres per second when a spawn request supplies no override.

**`float MaximumLifetime = 10`**  
Simulation age in seconds at which the projectile expires.

**`EUMPSimulationMode SimulationMode = EUMPSimulationMode::Straight`**  
Starting movement behaviour when the definition has no authored movement phases.

**`float GravityScale = 1`**  
Multiplier applied to world gravity during ballistic integration.

**`float Acceleration = 0`**  
Acceleration along current direction (cm/s squared), in Accelerated and Ballistic modes.

**`float Drag = 0`**  
Exponential velocity damping per second, in Accelerated and Ballistic modes.

**`float CollisionRadius = 5`**  
Sphere sweep radius in centimetres for radius-based collision.

**`float MaximumSimulationDistance = 100000`**  
Accumulated path length, not displacement from spawn. Zero disables.

**`TObjectPtr<UStaticMesh> Mesh`**  
Mesh shared by projectiles drawn with the instanced mesh backend.

**`TObjectPtr<UMaterialInterface> Material`**  
Material override used for instanced projectile meshes.

**`FVector VisualScale = FVector(0.05)`**  
Per-axis visual mesh scale. Configure sweep size independently with CollisionRadius.

**`bool bOrientToVelocity = false`**  
Aligns the visual mesh with the projectile's direction of travel.

**`EUMPNetworkPolicy ReservedNetworkPolicy = EUMPNetworkPolicy::LocalOnly`**  
Selects local, server-authoritative or owner-predicted firing policy for this definition.

### ValidateMovement

`FString ValidateMovement() const`

Returns a diagnostic describing invalid movement configuration, or an empty string when validation succeeds.
