# Fire a seven shot cone


Use **Spawn Cone** on **UMP World Subsystem** for a standalone shotgun.

1. Get the weapon socket’s **world transform**. Use its location for **Position** and its forward vector for **Direction**.
2. Make **UMP Spawn Request**. Set **Definition** to the pellet asset, **Owner Actor** and **Instigator Pawn** to the firing pawn, and **Team Id** to its team.
3. Connect the request to **Spawn Cone**. Set **Count** to 7 and **Half Angle Degrees** to 10. The spread extends up to 10° from the aim axis.
4. Check the returned array of local projectile IDs. World admission limits can shorten a volley.

If every pellet appears to miss nearby geometry, enable collision on the pellet definition and check the target component’s response to the selected channel.

[All spawn functions](../reference/spawning-and-cleanup.md) · [Networked firing](multiplayer-muzzle.md)
