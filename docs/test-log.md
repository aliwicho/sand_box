# Test Log

Record date/time, exact software version, steps, expected result, observed result, and pass/fail. Never infer a pass from device enumeration alone.

## Initial Kinect V1 checks
- OS: Windows 11 25H2, Build 26200.10251 (user-reported).
- Sensor: Kinect V1 for Xbox 360 (user-confirmed).
- Power + USB adapter: available (user-confirmed).
- Device Manager: user reports these entries:
  - Kinect for Windows
  - Kinect for Windows Audio Array Control
  - Kinect for Windows Camera
  - Kinect for Windows Device
  - Kinect for Windows Security Control
- Kinect Explorer WPF: launched successfully (user-reported).
- Depth stream: user confirms image changes as hand moves (user-reported).
- Kinect Studio v1.8: Kinect Explorer WPF appeared after Refresh; user confirms Connect succeeded.
- Magic-Sand: not yet tested.
- Projector: not yet tested.
- Full sand-box calibration: not yet tested.

## Next tests
1. Confirm exact Kinect SDK and Developer Toolkit versions in Windows installed apps.
2. Verify official Magic-Sand source, Windows project files and legacy dependency requirements.
3. Build/launch without changing Kinect USB drivers.
4. Test live depth input inside Magic-Sand.
5. Test projector output and calibration.
