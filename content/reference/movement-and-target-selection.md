# Movement and target selection

SimulationMode supports Straight, Ballistic, Accelerated, DirectHoming, PredictiveHoming, Sine, Helix, Orbit, Waypoints, Spline and Boomerang. Select a mode first, then edit its Motion fields. A path asset holds shared local-space samples. A phase can switch mode after an elapsed time or travel distance.

## Set up a seeker

In the target actor’s Blueprint, call Register Target on the UMP Target Registry when its identity is ready. Pass Self and a Target Info with a positive StableId and the actor’s team. Call it again if metadata changes. The registry refreshes positions automatically. Call Unregister Target on End Play.

For automatic homing, select DirectHoming, ForwardCone selection and a radius and cone that cover the intended enemy. Set a positive turn rate and pass the firing team and owner in the spawn request. For a lock-on weapon, select Assigned and put the enemy’s StableId in the request’s TargetId. PredictiveHoming leads moving targets using their sampled velocity.

### RegisterTarget

`bool RegisterTarget(AActor* Actor,const FUMPTargetInfo& Info)`

Game thread. Registers a live actor from this world under a positive stable ID. Register it again to change metadata. Returns false for an invalid actor, ID, score or ID already owned by another live actor. Position refresh is automatic.

### UnregisterTarget

`void UnregisterTarget(int32 Id)`

Removes the target identified by its stable gameplay ID from this world's acquisition registry.

### SetRefreshInterval

`void SetRefreshInterval(float Seconds)`

Changes the interval in simulation seconds between refreshes of registered actors' cached target data.

## Target registration fields

**`int32 StableId=0`**  
Positive game-assigned target ID unique among live actors in this registry.

**`int64 OwnerId=0`**  
Gameplay owner key used for target exclusion.

**`int32 Team=INDEX_NONE`**  
Gameplay team used when rejecting allies during acquisition.

**`float Health=1`**  
Game-supplied health score used for lowest-health selection.

**`float Priority=0`**  
Game-supplied target preference used by weighted selection.

**`bool bAlive=true`**  
Makes this actor eligible for acquisition as a living target.

**`bool bCollisionEligible=true`**  
Makes this actor eligible for searches that require an interactable target.

## Motion fields

**`float MinSpeed=0`**  
Lower bound on advanced movement speed in centimetres per second.

**`float MaxSpeed=100000`**  
Upper bound on advanced movement speed in centimetres per second.

**`float TurnDegreesPerSecond=180`**  
Maximum guided heading change in degrees per simulation second.

**`float AngularAcceleration=0`**  
Rate of change of angular speed in degrees per second squared.

**`float Delay=0`**  
Simulated seconds to travel before guidance activates.

**`float Duration=0`**  
Guidance window length in simulation seconds.

**`float MinimumDistance=5`**  
Near-target distance in centimetres used by the guidance evaluator.

**`float PredictionStrength=1`**  
Amount of target lead applied during predictive homing.

**`float MaxLeadSeconds=1`**  
Maximum simulated seconds of target travel considered when estimating an intercept.

**`EUMPSelection Selection=EUMPSelection::Nearest`**  
How to select an eligible target from the registry.

**`EUMPLoss TargetLoss=EUMPLoss::Reacquire`**  
Movement response when the assigned target becomes unavailable.

**`float LossTimeout=0`**  
Simulation time in seconds used by the target-loss policy.

**`float AcquisitionRadius=3000`**  
Maximum search radius in world centimetres around the projectile.

**`float SearchInterval=.2f`**  
Simulation seconds between eligible target searches.

**`float ConeHalfAngle=180`**  
Angular search limit in degrees on either side of the forward direction.

**`bool bAllowAllies=false`**  
Includes same-team actors among otherwise eligible targeting candidates.

**`bool bLineOfSight=false`**  
Adds a visibility check to candidate selection. This can increase scene query cost.

**`FName RequiredTag`**  
Optional gameplay name used to filter registered target metadata.

**`TSubclassOf<AActor> RequiredClass`**  
Optional actor class restriction for candidate targets.

**`TSubclassOf<UInterface> RequiredInterface`**  
Optional Unreal interface that a candidate actor must implement.

**`float PriorityWeight=1`**  
Contribution of registered priority to weighted selection.

**`float DistanceWeight=1`**  
Contribution of separation from the projectile to weighted selection.

**`float Amplitude=100`**  
Lateral wave displacement in centimetres.

**`float Frequency=1`**  
Oscillation frequency in cycles per simulation second.

**`float PhaseDegrees=0`**  
Starting angular phase of the procedural trajectory in degrees.

**`bool bSeedPhase=false`**  
Uses the spawn seed to vary the procedural starting phase.

**`bool bWorldAxes=false`**  
Evaluate oscillation relative to world axes instead of the launch basis.

**`float Radius=100`**  
Radial distance from the trajectory axis or orbit centre in centimetres.

**`float RadialGrowth=0`**  
Rate of change of helix radius in centimetres per simulation second.

**`float OrbitDegreesPerSecond=180`**  
Angular velocity around the orbit centre in degrees per simulation second.

**`FVector CentreOffset=FVector::ZeroVector`**  
Displacement of the orbit centre from its reference origin in centimetres.

**`bool bTrackCentre=false`**  
Follow a tracked target as the orbit centre when its sample is available.

**`FVector ExitDirection=FVector::ZeroVector`**  
Desired direction of travel when leaving the orbit.

**`float ReturnTime=1`**  
Simulated outbound time in seconds used to trigger boomerang return.

**`float ReturnDistance=0`**  
Outbound distance threshold in centimetres used to trigger return.

**`float ReturnSpeed=2000`**  
Boomerang return speed in centimetres per second.

**`TObjectPtr<UUMPPath> Path`**  
Shared sampled route to evaluate for waypoint or spline motion.

**`EUMPPathEnd End=EUMPPathEnd::Coast`**  
How the projectile continues when it reaches the end of the route.

**`float ArrivalRadius=1`**  
Distance in centimetres used to recognize arrival on a path.

**`bool bReverse=false`**  
Begin path traversal in the reverse direction.

**`int32 Substeps=4`**  
Upper bound on subdivisions of a curved movement step for collision, from 1 to 16.

**`float ChordTolerance=0.5f`**  
Maximum desired deviation from a collision chord in cm, subject to Substeps.

## Phase and path assets

**`EUMPSimulationMode Mode=EUMPSimulationMode::Straight`**  
Movement evaluator used while this phase is active.

**`EUMPTransition Condition=EUMPTransition::ElapsedTime`**  
Selects time since phase entry or distance travelled since entry as the transition measure.

**`float Threshold=0`**  
End threshold relative to phase entry. Zero keeps this phase until expiry.

**`bool bRequireTargetForTransition=false`**  
Require a valid target before advancing to the next phase.

**`bool bUseOriginalDirection=false`**  
Use the launch direction when establishing this phase's movement basis.

**`float EntrySpeed=-1`**  
Negative retains the current forward speed.

**`FUMPMotionOptions Options`**  
Configuration specific to this stage of the trajectory.

**`TArray<FVector> Points`**  
Local-space path samples in centimetres, shared by all projectiles referencing this asset.

**`bool bClosed=false`**  
Connects the last local sample back to the first to form a closed route.

### BakeSpline

`bool BakeSpline(USplineComponent* Spline,float SampleSpacing=50)`

Samples Spline into the shared local-space path. SampleSpacing is in centimetres. Returns whether baking succeeded.
