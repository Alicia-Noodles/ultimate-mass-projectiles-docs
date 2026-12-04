# Project settings and packaging

Project Settings → Ultimate Mass Projectiles owns admission limits, fixed-step timing, default rendering and network registration. If a volley is short, check MaximumBatchSize and MaximumSpawnsPerSecond, then the graph’s SpawnBudget and ActiveLimit. In Development builds, use UMP.Stats, UMP.Collision.Stats and UMP.Net.Stats to separate simulation, contact and transport costs.

Merge the relevant entries from Docs/Guide/ShowcaseEngine.ini, ShowcaseGame.ini and ShowcaseInput.ini into your project’s corresponding Default files. Configure your physical surface slots, input bindings and network registry. Include the gameplay maps and referenced definitions, graphs, surfaces, visual profiles and soft-loaded assets in the cook. Test the packaged game with two separate processes if it uses networking.

## Project defaults

**`int32 MaximumPatternInstances=256`**  
Maximum number of simultaneous graph activations admitted by the world scheduler.

**`int32 PatternSpawnsPerStep=65536`**  
Global limit on graph-driven spawns during one fixed simulation step.

**`int32 PatternInstructionsPerStep=131072`**  
Global instruction budget shared by executing graph instances during one fixed step.

**`EUMPVisualBackend VisualBackend=EUMPVisualBackend::InstancedMesh`**  
Default presentation backend for profiles that select Project.

**`TSoftObjectPtr<UUMPVisualProfile> DefaultVisualProfile`**  
Fallback presentation profile for definitions without their own visual profile.

**`TMap<int32,TSoftObjectPtr<UUMPProjectileDefinition>> NetworkDefinitions`**  
Stable positive IDs. Zero is reserved. Include these assets in the game cook.

**`TArray<TSoftObjectPtr<UUMPProjectileDefinition>> NetworkProjectileAssets`**  
Projectile assets to register using the persistent network IDs stored in each asset. Include these assets in the cook.

**`TArray<TSoftObjectPtr<class UUMPPattern>> NetworkPatterns`**  
Only registered graphs can be requested through a player's network endpoint.

**`bool bNetworkDemo=false`**  
Enables built-in network demonstration configuration and fixtures.

**`int32 NetworkPayloadBytesPerSecond=96000`**  
Per-connection application payload budget. Engine channel overhead is additional.

**`EUMPDeliveryPolicy DeliveryPolicy=EUMPDeliveryPolicy::GameplayFirst`**  
Selects how the endpoint prioritizes detail, gameplay state and checkpoint recovery.

**`int32 IdentityBudgetMs=150`**  
Scheduling latency budget in milliseconds for owner identity delivery.

**`int32 TrajectoryBudgetMs=150`**  
Scheduling latency budget in milliseconds for authoritative trajectory state.

**`int32 TerminationBudgetMs=150`**  
Scheduling latency budget in milliseconds for projectile termination state.

**`int32 HitBudgetMs=250`**  
Scheduling latency budget in milliseconds for confirmed impacts.

**`bool bLatestStateDelivery=true`**  
Coalesce complete state records until transmission in state-first delivery modes.

**`int32 MaximumPendingRevisions=16384`**  
Upper bound on unsent latest-state revisions tracked by an endpoint.

**`int32 RevisionPagesPerFrame=1`**  
Maximum revision pages scheduled per frame, clamped to one through three.

**`int32 BulkFlightBytes=16384`**  
In-flight ordered payload ceiling. Leave two reliable page slots for urgent state. Zero uses the original full window.

**`float CompactBacklogSeconds=1.f`**  
Opt-in compact recovery barrier when the oldest unsent page exceeds this age.

**`int32 SnapshotScanBudget=12`**  
Bounds the work an endpoint performs scanning snapshot candidates per update.

**`int32 NetworkPendingBytes=2097152`**  
Encoded backlog bound. Crossing it replaces historical presentation with an authoritative checkpoint.

**`float MaximumImpactPresentationAge=.5f`**  
Skip cosmetic rendering of confirmed contacts older than this many seconds. Zero always presents them.

**`TSet<int32> CosmeticExitDefinitions`**  
Opt in per definition ID. Non-damaging exit visuals may expire. Continuing trajectories still receive authoritative repair.

**`TSubclassOf<class AUMPNetwork> NetworkEndpointClass`**  
Player-owned endpoint subclass to instantiate. Override its permission and muzzle hooks to integrate a game.

**`float SimulationFrequency = 60`**  
Fixed simulation ticks per second. The default of 60 gives a step of one sixtieth of a second.

**`int32 MaximumCatchUpSteps = 4`**  
Maximum fixed steps the world may execute in a single frame to recover accumulated time.

**`int32 MaximumActiveProjectiles = 20000`**  
Maximum number of live Mass projectiles admitted in one simulation world.

**`int32 MaximumSpawnsPerSecond = 20000`**  
World-wide spawn rate limit used by the admission budget.

**`int32 MaximumBatchSize = 10000`**  
Maximum requests admitted from one batch submission.

**`int32 MaximumStreams = 256`**  
Maximum simultaneous fixed-step stream emitters in this world.

**`bool bExpireOutsideWorldBounds = false`**  
Expires projectiles that leave the configured world-space box.

**`FBox WorldBounds = FBox(FVector(-1000000), FVector(1000000))`**  
Axis-aligned simulation limits in world centimetres when bounds expiration is enabled.

**`bool bEnableRendering = true`**  
Enables projectile presentation by default when initializing the world.

**`float MeasurementInterval = 2`**  
Sampling interval in seconds for aggregated performance counters.
