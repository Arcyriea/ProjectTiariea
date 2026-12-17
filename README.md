# ProjectTiariea

This is the first game project of my own that I started, in which I began to understands common mechanics development practices, and how they works.

Artworks from my DeviantArt may be delivered to this project. I also help drawing spritesheets for the characters as well as units

Some sound assets are borrowed from Realspace 3, Battleship Forever.

----

I would just try to find ways to port this over to Godot or Unreal if this were to be developed and published to be an actual game, since it's currently developed in Unity atm.

Update: Just recently found out about the existence of Stride, in which it looks promising and many of its aspects works like Unity, however I would need to find a tool to convert Unity codes to Stride codebase.

---

## Controls

The following controls are documented from the project's Unity scripts. Some controls depend on the camera being in **Orthographic** mode. These are code-documented input bindings and have not yet been re-verified in a freshly launched build.

### Character selection

| Input | Action | Notes |
|---|---|---|
| Left mouse button | Select an individual character | Click a character that has the `MoveToMouse` component. |
| Left mouse button + drag | Draw a rectangular selection box | Multi-selection is implemented for Orthographic camera mode. |
| `1`–`6` | Select a party member by slot | Selects the corresponding entry in the party's spawned-member list, when it has a `MoveToMouse` component. |

### Character movement

| Input | Action | Notes |
|---|---|---|
| `W` / `A` / `S` / `D` | Move the selected character up, left, down, or right | Applies to player-tagged characters handled by `MoveToMouse`. |
| Right mouse button (hold) | Move the selected character toward the mouse cursor | Implemented only while the camera is Orthographic. |

### Camera

| Input | Action | Notes |
|---|---|---|
| Mouse scroll wheel | Zoom in or out | Uses orthographic-size limits in Orthographic mode and field-of-view limits in Perspective mode. |
| `M` | Toggle camera projection | Switches between Orthographic and Perspective modes. |

### Combat

Character attack behaviour is handled by the character combat and AI scripts. The controls documented above do not include a dedicated manual attack key.

### Implementation notes

- Drag selection and right-click movement are restricted to Orthographic camera mode in the relevant scripts.
- `PartyMarchCommand()` contains horizontal-axis movement and Space-to-stop logic, but its call in `PartyController.Update()` is commented out. It is therefore not listed as an active control.
- Actual behaviour can depend on the active scene, object tags, colliders, component setup, and Inspector configuration. Verify these controls in the running build before treating this as the final player-facing control guide.
