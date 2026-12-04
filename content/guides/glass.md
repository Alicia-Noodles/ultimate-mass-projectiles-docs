# Split a shot after glass


Open **Showcases/Patterns/FPS/Keyhole** to inspect an authored three-way split. Duplicate the graph and its projectile definition into your project before editing.

1. Put a glass physical material on the panel’s queried collision geometry. On the definition, enable collision and **Contacts → Enabled**. Allow traversal in **Max Layers** and choose **Traverse** in the glass surface response.
2. Set the allowed depth and starting energy so the round can cross your test panel. A thick blocking wall behind it gives you a second contact to inspect.
3. Use **On Penetration Exit** as the split trigger. Allow three descendants and consume the parent if you want exactly three outgoing rounds. Triggering on entry changes what happens when traversal fails.
4. Test a thin and an impenetrable panel. Only a successful exit should produce the split. Check the contact ordinal to distinguish entry, exit and the next hit.

[Contact options and per-surface defaults](../reference/surface-responses.md) · [Pattern graph functions](../reference/pattern-graphs.md)
