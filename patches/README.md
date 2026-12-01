# Fork-specific LoopWorkspace customizations

The build workflow applies every patch in this directory after checking out recursive submodules.

## Active build fix

`glooko-framework-short-version.patch` sets `MARKETING_VERSION = 1.0` on the GlookoService project configurations so generated `GlookoServiceKit` and `GlookoServiceKitUI` framework Info.plists include the required `CFBundleShortVersionString`. This carries the fix from upstream GlookoService PR #1 (`3020cda`) until that PR is merged and the workspace pins it. It addresses Apple upload error 90057; remove this patch only after the pinned GlookoService revision contains the fix and has been verified.

## Retired customization

`loopandlearn-meal_days.patch` has been removed. It extended Carb Absorption history to include the previous day's meals and label entries with relative dates. The requested build will use upstream behavior and no longer apply that patch.

The former `loopandlearn-now_line.patch` was separately retired when upstream added native **Settings → Display → Now Line** support. Enable that setting in Loop if you want the now-line visible.

## Fork safeguards

The fork-specific bundle identifiers and active compilation settings are maintained in `LoopConfigOverride.xcconfig` and `fastlane/Fastfile`; review them before every upstream sync/build. Keep build-workflow-specific security and synchronization checks intact.
