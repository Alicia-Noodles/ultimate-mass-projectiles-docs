# Pattern graphs

Create Add → Gameplay → Projectile Pattern Graph. Set Default Definition, connect Start to a formation, compile and save. A definition supplies the round. The graph supplies the formation, timing and reactions. Play in the graph editor to preview. In game, call PlayPattern on the world’s UMP Pattern Scheduler with the compiled asset and an activation.

Example: connect Start to Repeat with Count 3. Connect Branch to Radial / Ring with Count 16, then Delay with 0.25 seconds. Leave Delay’s output open and connect Next on Repeat to Stop. Pass the world muzzle transform and allow at least 48 spawns in the activation. PausePattern pauses future scheduled work. Shots already in flight keep moving.

For a split after glass, attach Split Projectile to On Penetration Exit. Choose the child definition and allow enough descendants. Decide whether to preserve the parent. With three children, preserving it leaves four outgoing rounds. For a moving emitter, use Start Child Emitter with a compiled child graph, interval and emission limit.

## Expose a graph input

Add an Exposed Graph Parameter with an Integer type and name it PelletCount. Connect its output to the formation Count pin. For local PlayPattern, add PelletCount to Activation.Parameters using an integer pattern value. Different callers can now run the same graph with different counts. FirePattern takes a graph, direction and prediction flag; it has no per-call parameter map.

## Scheduler functions

### PlayPattern

`int64 PlayPattern(UUMPPattern* Pattern,const FUMPPatternActivation& Activation)`

Starts a server or standalone pattern. Zero indicates rejection. StartTick uses the projectile world clock.

### CancelPattern

`void CancelPattern(int64 Instance)`

Cancels the scheduler run identified by the activation handle returned from PlayPattern.

### PausePattern

`void PausePattern(int64 Instance,bool Paused)`

Suspends or resumes scheduling for this pattern instance. Existing projectile movement is driven by the world simulation.

### IsPatternActive

`bool IsPatternActive(int64 Instance) const`

Returns whether the scheduler still tracks the supplied pattern activation handle.

### TriggerPattern

`bool TriggerPattern(int64 Instance,int64 Projectile)`

Queues a manual-trigger reaction for a live member of the specified pattern. Returns false if no reaction was queued.

### CancelChildExecution

`void CancelChildExecution(int64 Instance,int64 ParentProjectile)`

Cancels child execution associated with the specified parent projectile in this pattern instance.

### ActiveChildCalls

`TMap<int64,int64> ActiveChildCalls(int64 Instance) const`

Lists individual subgraph invocations, including their parent invocation. The root is the activation ID.

### CancelChildCall

`bool CancelChildCall(int64 Instance,int64 Call)`

Cancels a single active subgraph invocation. Returns false during scheduler advancement or if the call is no longer active.

## Activation fields

**`FTransform Transform`**  
World-space launch frame for this pattern activation.

**`int32 Seed=1`**  
Initial random seed shared by this activation's schedule.

**`TWeakObjectPtr<APawn> InstigatorPawn`**  
Optional firing pawn. PlayPattern captures its player ID before any scheduled work.

**`int64 OwnerId=0`**  
Gameplay owner key propagated to projectiles created by this activation.

**`int32 Team=0`**  
Gameplay team applied to the pattern's projectile requests.

**`int32 Target=0`**  
Initially assigned target registry ID for the activation.

**`int64 StartTick=0`**  
World fixed-step tick used to schedule the activation.

**`TMap<FName,FUMPPatternValue> Parameters`**  
Named typed input overrides for exposed graph parameters.

**`int32 ActiveLimit=10000`**  
Activation-specific cap on active graph projectiles.

**`int32 SpawnBudget=10000`**  
Activation-specific budget for graph projectile spawns.
