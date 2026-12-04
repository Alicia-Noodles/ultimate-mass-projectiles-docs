# Multiplayer setup

Assign a unique positive NetworkDefinitionId to each networked definition and add the assets to NetworkProjectileAssets in project settings. Duplicating a definition resets its ID. Add each compiled network graph to NetworkPatterns. Server and clients need matching registries and cooked assets. Enable Iris for the supplied multiplayer configuration.

Create a Blueprint subclass of UMPNetwork and select it as NetworkEndpointClass. In a networked world the server creates an endpoint owned by each PlayerController. Use the endpoint owned by the firing player when calling FireProjectile or FirePattern from input. If resolving an endpoint by class in Blueprint, match Get Owner to the local PlayerController and cache the match once it replicates.

Override CanFire and CanFirePattern to enforce your loadout rules. Override ResolveFireTransform to return a world-space muzzle transform with +X along the accepted aim. Both the server and the predicting owner must be able to resolve that muzzle. For a predicted graph, call FirePattern once with Predict enabled. The server creates the authoritative shots and applies damage.

## Endpoint calls and override hooks

### Fire

`void Fire(int32 Definition, FVector Direction, int32 Count=1, EUMPFormation Formation=EUMPFormation::Burst)`

Requests a formation from this player-owned endpoint using the registered network definition ID. Direction is world-space aim. The endpoint resolves the muzzle and the server validates the request.

### FireProjectile

`void FireProjectile(UUMPProjectileDefinition* Definition,FVector Direction,int32 Count=1,EUMPFormation Formation=EUMPFormation::Burst)`

Fires through the same validated endpoint as Fire, using the projectile asset to resolve its network definition ID.

### ResolveFireTransform

`FTransform ResolveFireTransform(APawn* Pawn, UUMPProjectileDefinition* Definition, FVector Direction) const`

World-space origin and aim (+X) for one firing request. Called on the predicting owner and independently on authority. Direction is the normalized requested aim. For graph shots Definition is the graph's default projectile. Scale is ignored. The native default uses the pawn view location.

### FirePattern

`int32 FirePattern(class UUMPPattern* Pattern,FVector Direction,bool Predict=true)`

Requests a registered compiled graph from this player-owned endpoint. Predict enables immediate owner-side preview when eligible. Returns the request key, or zero when the request cannot start.

### CanFirePattern

`bool CanFirePattern(APawn* Pawn,class UUMPPattern* Pattern) const`

Override to authorize the pawn to activate this registered graph. The default checks permission for its default projectile definition.

### CanFire

`bool CanFire(APawn* Pawn, int32 Definition) const`

Override to check the owning pawn and its permission to fire the requested definition. The default consults the registered definition and its client firing policy.

### GetSessionId

`FGuid GetSessionId() const`

Generation used to match this endpoint's spawn, correction and impact messages.

### FindLocalProjectile

`int64 FindLocalProjectile(int64 AuthoritativeId) const`

Returns the live local simulation ID for an authoritative projectile ID, or zero if the mapping or live entity is missing.

### StartFiringStream

`void StartFiringStream(int32 Definition,FVector Direction,int32 Count,float Interval,EUMPFormation Formation)`

Starts a repeating network firing request for the registered definition. Interval is in seconds and Count is requested per emission.

### StopFiringStream

`void StopFiringStream()`

Clears the endpoint firing timer. Previously accepted shots continue in the simulation.

## Endpoint events

**`FUMPPatternNoticeEvent OnPatternActivation`**  
Reports an authoritative graph activation; projectile identities arrive through the spawn transport.

**`FUMPImpactEvent OnConfirmedImpact`**  
Receives confirmed network impact data for local presentation.

**`FUMPOwnerIdentityEvent OnOwnerIdentity`**  
Fires once for each matched owner request, including matches recovered after visual retirement.
