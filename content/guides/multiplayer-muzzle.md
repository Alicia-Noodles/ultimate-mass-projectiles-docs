# Fire from a multiplayer muzzle


1. Give the projectile definition a positive **Network Definition Id** and register the asset in **Network Projectile Assets**. Register compiled graph assets in **Network Patterns**. Server and clients must cook the same assets.
2. Subclass **UMPNetwork** and set **Network Endpoint Class** in Project Settings → Ultimate Mass Projectiles. The server creates an endpoint for each PlayerController. On the firing client, use the endpoint owned by its local controller.
3. Override **Resolve Fire Transform**. Read the pawn’s muzzle socket world location and return a transform there whose +X points along the accepted aim direction. The default uses the pawn view location. The server and predicting client each resolve this transform.
4. Implement **Can Fire** or **Can Fire Pattern** for the weapon’s permissions. From input, call **Fire Pattern** with the graph, aim direction and **Predict** enabled. One call starts the request and eligible local prediction.
5. Test with a listen host and a client. The firing client should see an immediate response and both players should see the confirmed attack. Apply health changes only on authority. Use **Shooter Player Id** from the impact for credit after the firing pawn is destroyed.

[Network signatures and callbacks](../reference/multiplayer-setup.md) · [Damage fields](../reference/collision-and-damage.md)
