# Surface responses

Assign a UMPSurfaces asset to the projectile definition. Set DefaultProfile for unlisted surfaces, then add entries keyed by physical surface in Responses. Assign the physical material to the geometry the projectile actually queries. SurfaceOverrides on the definition lets one weapon change a shared response.

For glass, enable Contacts.bEnabled, allow at least one traversal in MaxLayers and select Traverse on the glass response. Give the shot enough InitialPoints to cover the material cost and allow the panel thickness. For a metal deflection, choose Bounce on the metal response and permit a bounce in MaxBounces. Inspect Outcome and the contact ordinal when debugging a shot that interacts more than once.

## Per-projectile contact options

**`bool bEnabled=false`**  
Enables advanced contact responses for this definition when collision is enabled.

**`float InitialPoints=100`**  
Dimensionless gameplay energy assigned at launch.

**`float MinimumPoints=.01f`**  
Energy floor for continued travel after a contact.

**`int32 MaxPerTick=8`**  
Bounds contact resolution for one projectile within one fixed simulation step.

**`int32 MaxLifetime=64`**  
Bounds the cumulative number of contacts for one projectile.

**`int32 MaxBounces=0`**  
Maximum ricochet count for a single projectile. Zero disables ricochets.

**`int32 MaxLayers=0`**  
Maximum number of material layers this projectile may penetrate.

**`float MinimumBounceSpeed=0`**  
Minimum incoming world speed in centimetres per second for a ricochet.

**`float MinPlaneAngle=0`**  
Lower incidence limit in degrees measured from the surface plane. Zero is grazing.

**`float MaxPlaneAngle=60`**  
Upper incidence limit in degrees measured from the surface plane. Ninety is perpendicular.

**`float BounceRetention=1`**  
Projectile contribution to the fraction of gameplay energy retained after reflection.

**`float VariationDegrees=0`**  
Angular spread in degrees available to the seeded reflected direction.

**`float BounceDamageScale=1`**  
Multiplier applied to gameplay damage for the bounce response.

**`float MaxDepth=100`**  
Upper bound in centimetres on material depth considered for traversal.

**`float ResidualDamageExponent=1`**  
Exponent mapping the fraction of remaining energy to a damage multiplier.

**`int32 CooldownTicks=0`**  
Minimum simulated tick spacing between accepted damage events on the same target.

**`int32 MaxHitsPerTarget=0`**  
Per-projectile damage cap for a single target. Zero disables the cap.

**`bool bEntryDamage=true`**  
Permits damage on a penetration entry, subject to the other eligibility checks.

**`bool bExitDamage=false`**  
Permits a separate damage event on exit, subject to per-target hit limits.

**`float MinimumAdvance=.001f`**  
Minimum meaningful progress in world centimetres during contact continuation.

**`float MinimumSeconds=.000001f`**  
Smallest remaining fixed-step time considered for contact continuation.

**`EUMPAfterContact After=EUMPAfterContact::Coast`**  
Movement policy to apply after the projectile survives the contact.

**`float SuppressSeconds=.25f`**  
Simulation seconds for which guidance is suppressed under the suppression policy.

**`bool bReplicateCosmeticExits=true`**  
Allows optional penetration-exit presentation events on the network.

## Per-surface settings

**`TObjectPtr<UNiagaraSystem> Niagara`**  
General Niagara impact effect for this physical surface.

**`TObjectPtr<USoundBase> Sound`**  
Optional sound played at the resolved impact position.

**`TObjectPtr<UMaterialInterface> Decal`**  
Optional material used for a projected impact decal.

**`float DamageMultiplier = 1`**  
Scales the gameplay damage of an eligible contact with this surface.

**`float Lifetime = 1`**  
Presentation lifetime in seconds for time-limited impact effects.

**`float Scale = 1`**  
Visual scale multiplier for effects on this surface.

**`EUMPContactChoice Priority=EUMPContactChoice::Stop`**  
Ordered preference for stopping, reflection, traversal or explicit pass-through.

**`float CostPerCm=1`**  
Dimensionless projectile energy spent per centimetre traversed inside this material.

**`float MaximumThickness=100`**  
Surface-specific thickness limit in centimetres for successful traversal.

**`float AuthoredThickness=0`**  
Explicit thickness in centimetres for surfaces whose collision geometry cannot supply reliable thickness.

**`float GrazingLimitDegrees=40`**  
Largest grazing angle in degrees from the surface plane eligible for reflection.

**`float Retention=.8f`**  
Surface contribution to the fraction of energy retained by a ricochet.

**`float Hardness=1`**  
Surface factor used when evaluating the ricochet response.

**`TObjectPtr<UNiagaraSystem> EntryEffect`**  
Optional Niagara system for the entry contact of a successful traversal.

**`TObjectPtr<UNiagaraSystem> ExitEffect`**  
Optional Niagara system at the resolved exit from this material.

**`TObjectPtr<UNiagaraSystem> BounceEffect`**  
Optional Niagara system for a reflected contact.

**`TObjectPtr<UNiagaraSystem> StopEffect`**  
Optional Niagara system for a terminating impact.
