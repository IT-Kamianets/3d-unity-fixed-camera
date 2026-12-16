# Unity Fixed Camera

Fixed cinematic shots for third-person games (the classic survival-horror look). Game-neutral: no story, puzzle or character code.

- `CameraShotVolume` (a box): while the subject is inside, the camera sits at its `Anchor` and looks at the subject. It has a `ShotId`, `Fov`, `Priority` and `Cut` (jump instead of blend).
- `FixedViewCamera` (on the camera): set `Subject`; it chooses the shot each frame. Leaving a shot needs the subject to be `Hysteresis` metres outside its box, unless another volume has a higher priority, so standing on a border never flickers.
- `PushOverride(anchor, look, fov)` / `PopOverride()` take a dedicated close-up shot (a puzzle, an inspection) and restore the previous one.
- `MovementYaw`: the yaw to move relative to. It is frozen while a movement key is held across a cut, so a cut never reverses held input (call `HoldBasis(true)` while input is held).

```csharp
var camera = Camera.main.gameObject.AddComponent<FixedViewCamera>();
camera.Subject = player.transform;
```

Selection is a pure function, `CameraShotVolume.Select(volumes, point, current, hysteresis)`, so it can be tested without physics.

## Install

In Unity open Window > Package Manager > + > Add package from git URL and enter the URL with the version tag:

```text
https://github.com/IT-Kamianets/3d-unity-fixed-camera.git#v<version>
```

or add it to `Packages/manifest.json` of the game (pin a tag, never a branch):

```json
{
  "dependencies": {
    "com.itkamianets.3d-unity-fixed-camera": "https://github.com/IT-Kamianets/3d-unity-fixed-camera.git#v0.1.0"
  }
}
```

The versions are the tags `v0.1.0`, `v0.2.0` and so on, listed on the [releases page](https://github.com/IT-Kamianets/3d-unity-fixed-camera/releases) with their changelog. Unity needs 6000.6 or newer.
