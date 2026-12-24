# AR Sandbox — Student Academic Project

## Project purpose
Build a working, interactive Augmented Reality Sandbox for a university student event. A real sand surface is scanned by a depth camera (target hardware: Microsoft Kinect V1 / Xbox 360); software converts the depth data into terrain information and a projector displays a registered visualization (elevation colors and contour lines) back onto the sand.

**Primary objective:** deliver a reliable minimum viable demonstration. Advanced features are optional and must not jeopardize the basic system.

## Project workspace
- Windows workspace: `C:\Users\GE75\Documents\sand box`
- GitHub repository: https://github.com/aliwicho/sand_box
- Editor: Visual Studio Code
- Current target OS: Windows 11 25H2 (Build 26200.10251)
- Target depth sensor: Kinect V1 for Xbox 360, with its power/USB adapter
- First software route: investigate and test Magic-Sand on Windows
- Fallback route: move to the original SARndbox stack on Linux if the Windows route is proven impractical.

Keep project downloads, source code, installers, configuration, logs, documentation and generated assets inside the workspace folder wherever the installer allows. Do not install system-wide components into the project folder if the vendor installer requires a system location; document that exception and the exact location.

## System architecture
```text
Kinect V1 depth sensor
        │ depth frames
        ▼
Kinect driver / runtime
        │ depth stream
        ▼
AR Sandbox application (Magic-Sand candidate)
        │ terrain model + visualization
        ▼
Projector calibration / mapping
        │ projected image
        ▼
Real sand surface
```

Kinect Studio is a diagnostic/recording utility, not the AR Sandbox application itself. A successful Kinect Explorer depth test is evidence that the sensor and at least one Kinect SDK application can receive depth data; it does not yet prove Magic-Sand compatibility.

## Minimum viable features
1. Acquire live depth data from Kinect V1.
2. Convert depth data into a usable terrain surface.
3. Visualize elevation with colors.
4. Render contour lines.
5. Calibrate camera-to-sand and projector-to-sand alignment.
6. Project the visualization onto the physical sand and verify live updates as the sand is reshaped.

Rain/water simulation, advanced interaction, custom UI and other enhancements are out of scope until all MVP items work.

## Seven-day delivery target
| Day | Focus | Exit condition |
|---|---|---|
| 1 | Inspect repository, machine, Kinect SDK/runtime and Magic-Sand requirements | Known versions, hardware state and documented install plan |
| 2 | Obtain and build/run Magic-Sand on Windows | Application launches, or a specific blocking incompatibility is documented |
| 3 | Test Kinect V1 depth input in the target application | Live depth input confirmed |
| 4 | Camera and projector calibration | Stable alignment on the sand box |
| 5 | Terrain colors and contour lines | Live terrain visualization updates |
| 6 | Reliability and performance fixes | Repeatable demonstration |
| 7 | Final test, backup, documentation and presentation | Demonstration checklist passed |

If the Magic-Sand path has a blocking issue that cannot be resolved promptly, stop spending the schedule on speculative fixes and evaluate the Linux SARndbox fallback.

## Mandatory AI / contributor instructions
At the beginning of every task:
1. Read this `README.md` first.
2. Read `HANDOFF.md` next.
3. Read `FILE_INDEX.md` before searching broadly or opening many files.
4. Inspect the existing repository/workspace before creating or downloading anything.
5. Do not recreate files, folders, dependencies or features that already exist.
6. Do not claim a command, installation, test, hardware connection or Git push succeeded unless its result was observed.
7. Keep changes minimal, explain why each change is needed, and preserve unrelated user work.
8. Keep downloads and project artifacts under the workspace path where practical. Never silently redirect project assets to another drive or folder.
9. After each meaningful task, update `HANDOFF.md`, `FILE_INDEX.md` when paths change, and relevant test logs.
10. Record failed attempts and exact error messages to avoid repeating them.
11. Separate verified facts from assumptions and proposed actions.
12. Do not add advanced features before the MVP works.
13. Use Windows + VS Code for the primary route. Do not switch to Linux unless the Magic-Sand route is demonstrably blocked or the user approves the fallback.

## Git workflow
The GitHub repository is the shared source of truth. The local folder is the working copy.
- Clone once only if the workspace is not already a Git repository.
- If it is already cloned, inspect `git status`, `git remote -v` and the current branch before changing anything.
- Never overwrite local changes with a fresh clone.
- Commit coherent, tested changes with descriptive messages.
- Push to `origin` only after reviewing the diff.
- Do not commit installers, large generated files, credentials, private data or machine-specific caches unless explicitly required.

Typical first-time clone command (run only if the folder does not already contain the repository):
```powershell
Set-Location "$env:USERPROFILE\Documents"
git clone https://github.com/aliwicho/sand_box.git "sand box"
code "$env:USERPROFILE\Documents\sand box"
```

If the folder already exists, do not run the clone command. Open it in VS Code and inspect its Git state first.

## Hardware safety and compatibility
- Target sensor is Kinect V1, not Kinect V2 or Azure Kinect.
- Keep the Kinect power adapter connected as required by the hardware.
- Do not replace USB drivers (for example using Zadig) without first documenting the current driver state and confirming the target application's exact driver requirements.
- Windows 11 compatibility of legacy Kinect SDK / Magic-Sand components must be tested, not assumed.
- Kinect Studio's “Connect to a Kinect App & Sensor” dialog expects a running Kinect-enabled application; it is not by itself a sensor test.
- A working Kinect Explorer depth stream is a useful preliminary test, not proof that Magic-Sand can consume the sensor.

## Key references
- Original SARndbox project: https://web.cs.ucdavis.edu/~okreylos/ResDev/SARndbox/
- Project repository: https://github.com/aliwicho/sand_box
- Magic-Sand candidate: verify the exact upstream repository/release and its Windows build requirements before downloading. Do not invent a source URL.
- Kinect SDK 1.8 / Developer Toolkit documentation: consult Microsoft's archived documentation and record the exact installer/version used in `docs/references.md`.

## Documentation map
- `HANDOFF.md`: current project state, decisions, blockers and next action.
- `FILE_INDEX.md`: concise file/path index to reduce repeated repository exploration.
- `docs/references.md`: verified upstream links and technical sources.
- `docs/test-log.md`: dated hardware/software test outcomes.
- `docs/installation.md`: exact setup steps and versions once verified.
