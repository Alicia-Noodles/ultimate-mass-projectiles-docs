# Projectile visuals

Select a UMPVisualProfile on the definition. For an instanced body, assign Mesh and Material. For Niagara, configure a compatible data channel and shared listener in the profile. Hybrid combines instances and channel effects. EmitMuzzleFlash takes the profile, world location and rotation. Enable impact events and assign surface effects for cosmetic contact feedback.

**`EUMPVisualBackend Backend=EUMPVisualBackend::Project`**  
Selects instancing, Niagara, hybrid presentation or the project default.

**`TObjectPtr<UStaticMesh> Mesh`**  
Mesh used for the instanced portion of this visual profile.

**`TObjectPtr<UNiagaraDataChannelAsset> Channel`**  
Use one global channel per distinct reader layout. Multiple profiles may share one listener.

**`TObjectPtr<UNiagaraSystem> Listener`**  
Shared Niagara system that reads this profile's global channel.

**`TArray<TObjectPtr<UNiagaraSystem>> AdditionalListeners`**  
Other shared Niagara readers that consume the same channel layout.

**`TMap<EUMPVisualEvent,FUMPVisualStyle> Styles`**  
Appearance overrides indexed by visual event kind.

**`TMap<EUMPVisualEvent,TObjectPtr<UUMPVisualEffect>> Effects`**  
Reusable effect assets indexed by visual event kind.

**`TMap<TEnumAsByte<EPhysicalSurface>,FLinearColor> SurfaceTints`**  
Optional impact colour override indexed by Unreal physical surface.

**`FLinearColor Colour=FLinearColor(.1f,.65f,1.f)`**  
Base linear colour written to the presentation stream.

**`float Size=8`**  
Base projectile size used when constructing visual channel rows.

**`int32 EffectId=1`**  
Style identifier supplied to Niagara readers for this profile.

**`bool bTrails=true`**  
Enables projectile trail presentation for this profile.

**`bool bHybridMovementEvents=false`**  
Emits movement rows in hybrid mode alongside the mesh representation.

**`float TrailSeconds=.15f`**  
Lifetime in seconds supplied for trail presentation.

**`bool bImpactEvents=true`**  
Permits this profile to emit cosmetic impact records.

**`TMap<TEnumAsByte<EPhysicalSurface>,int32> SurfaceEffects`**  
Selects an effect ID for each configured physical surface.

**`int32 MaxVisible=10000`**  
Cap on visible projectiles for this visual profile.

**`float CullDistance=0`**  
Distance in world centimetres used for presentation culling.

**`int32 MinimumQuality=1`**  
Minimum quality tier for the profile's presentation, from zero to three.

**`bool bGPUReader=false`**  
Requests that the channel data be made visible to GPU readers.

**`bool bCombatPresentation=false`**  
Uses the combat listener's sprite layers and CPU decal renderer.

**`bool bArcaneProjectile=false`**  
Enables the arcane projectile styling path for this profile.

**`EUMPHostileShotStyle HostileShotStyle=EUMPHostileShotStyle::None`**  
Selects the silhouette and wake used by the shared combat listener for hostile fire.
