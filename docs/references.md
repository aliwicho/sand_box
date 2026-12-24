# Technical References

Only promote a source to “verified” after opening it and confirming that it supports the stated claim.

## Core project
- UC Davis SARndbox project: https://web.cs.ucdavis.edu/~okreylos/ResDev/SARndbox/
- Project GitHub repository: https://github.com/aliwicho/sand_box

## Candidate Windows implementation
- Magic-Sand upstream repository and release: **not yet verified in this project**. Locate the original maintainer's repository, inspect source and release history, and record the exact URL/tag/commit before downloading.
- Do not rely on unofficial repackaged installers unless their provenance and contents are verified.

## Kinect
- Microsoft Kinect for Windows SDK 1.8 documentation/archive: https://learn.microsoft.com/en-us/previous-versions/windows/kinect/dn782025(v=ieb.10)
- The user's Kinect Explorer WPF depth test is recorded in HANDOFF.md; it confirms a working depth stream in that test application only, not compatibility with Magic-Sand.

## Verification checklist for every dependency
Record: product name, exact version, official source URL, download date, install path, required runtime/toolchain, supported OS, Kinect API/driver model, and test result.
