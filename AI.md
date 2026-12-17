# AI.md: 3d-unity-fixed-camera (for coding agents)

`com.itkamianets.3d-unity-fixed-camera` gives third-person games fixed cinematic camera shots (the classic
survival-horror look): the camera sits at a fixed anchor and looks at the subject while it stands inside a shot
volume. It is game-neutral: no story, puzzle or character code. Namespace `ITKamianets.Engine.FixedCamera`,
assembly `ITKamianets.Engine.FixedCamera` (Runtime only). No dependencies, no Editor code, no tests yet.
Unity 6000.6. Version in `package.json`.

## Public API by file

| File | Public API |
| --- | --- |
| `Runtime/CameraShotVolume.cs` | `sealed class CameraShotVolume : MonoBehaviour`: fields `ShotId`, `Anchor` (where the camera sits), `Fov`, `Priority`, `Cut` (jump instead of glide), `Size` (box in metres, centred on the transform); static `All` (every enabled volume); `Contains(point, margin = 0)`; static `Select(volumes, point, current, hysteresis)` (the pure choice, usable in tests without physics). |
| `Runtime/FixedViewCamera.cs` | `sealed class FixedViewCamera : MonoBehaviour` (needs a `Camera`, one per object): fields `Subject`, `LookOffset`, `Hysteresis`, `BlendSeconds`, `Fallback`; read-only `Current`, `ShotId` (`"inspect"` during an override), `CutCount`, `Overriding`, `MovementYaw`; event `ShotChanged(string shotId)` (not raised for overrides); `HoldBasis(bool held)`, `PushOverride(anchor, look, fov = 40)`, `PopOverride()`, `Snap()`. |
| `Runtime/ITKamianets.Engine.FixedCamera.asmdef` | The Runtime assembly, no references. |

## Usage rules

- Put one `FixedViewCamera` on the game camera and set `Subject`. Shots are `CameraShotVolume` boxes with an
  `Anchor` transform; the camera looks at `Subject.position + LookOffset` from the anchor.
- Overlapping volumes: the higher `Priority` wins, among equals the nearest centre. The current shot is kept
  until the subject is `Hysteresis` metres outside its box, unless a volume of higher priority contains it.
- Movement relative to the camera must read `MovementYaw` and call `HoldBasis(true)` every frame a movement
  input is held, so a cut never reverses held input.
- Close-ups (a puzzle, an inspection) use `PushOverride` and `PopOverride`, always in pairs; overrides stack.
- Keep it game-neutral: a story or puzzle concept belongs in the game, not here. This package depends on nothing.

## Traps

- A volume without an `Anchor` is selected but does not move the camera (the fallback high-behind view is used
  until another shot applies). Always assign it.
- During an override, shot selection is paused: `Current` stays what it was and returns on `PopOverride`.
- The camera moves in `LateUpdate` and uses `Time.unscaledDeltaTime` for blends, so it keeps gliding at timeScale 0.
- `Fov` and `Cut` are per volume; there is no per-pair transition, only the destination volume's settings.
- Every visible file or folder in this package needs its `.meta` with a unique guid, committed. Create C# files
  in Unity (it writes the `.meta`), or copy the guid format by hand and check with
  `node .release/check-package.mjs`. Never rename a file without its `.meta`: references use the guid.

## Verification honesty

CI does not run Unity (no license): C# is not compiled and no tests run there. CI checks the changeset,
`package.json`, the `.meta` pairs and the release step. Compile and test in Unity 6000.6 before opening a pull
request and say so in it.

## Releasing

Not by hand. Add `.changeset/<topic>.md`; the owner merges; the "chore(release): publish" pull request bumps
`package.json` and writes `CHANGELOG.md`; merging it creates the tag `v<version>` and a GitHub release.
See `AGENTS.md` and `CONTRIBUTING.md`.
