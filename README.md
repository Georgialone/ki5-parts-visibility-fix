# Viewpoint - KI5 Parts Visibility Fix [B42.23]

Unofficial compatibility port by **Anton** of astan's Project Viewpoint - KI5 Vehicle Parts Fix.
It restores the visibility of missing KI5 vehicle parts in Project Viewpoint, especially in first-person view and at problematic camera angles.

- [Steam Workshop release](https://steamcommunity.com/sharedfiles/filedetails/?id=3863452388)
- [Original Steam Workshop mod by astan](https://steamcommunity.com/sharedfiles/filedetails/?id=3815019204)
- [Original source by astan and contributors](https://github.com/astan05/ProjectViewpoint-KI5VehiclePartsFix)

## Compatibility

- Project Zomboid Build 42.23
- Project Viewpoint 0.1.7.2
- ZombieBuddy 2.3 or newer
- KI5 vehicles and their normal dependencies

The original visibility guard and optional Rolling Hills interoperability logic are preserved.
This port handles the current Viewpoint model data layout, retains the original model keys as the primary lookup, adds a fallback for valid submodel instances, and checks array bounds. It does not modify game files, vehicle scripts, textures or save data.

## Installation

Use the Steam Workshop release, or copy the folder mod/KI5PartsVisibilityFix into your Zomboid mods directory.
Enable the mod together with Viewpoint and ZombieBuddy. Disable the original KI5 Vehicle Parts Fix and overlapping fixes. Restart and approve the Java addon through ZombieBuddy's normal approval dialog.

Mod ID: ProjectViewpointKI5VehiclePartsFixB4223Local

## Source and build

The Java sources are in src/main/java/vpvparts4223; the compiled mod and metadata are in mod/KI5PartsVisibilityFix.
The three source files can be compiled with a Java 25 toolchain against your locally installed ZombieBuddy.jar (compile-only dependency). Package the resulting vpvparts4223 classes in ViewpointVehiclePartsGuard.jar under 42/media/java/client. Do not include the game JAR or any third-party proprietary assets in your distribution.

The tests in src/test/java use local installed game, Viewpoint and ZombieBuddy classes; the advice harness requires ByteBuddy. They do not launch the game or change game files. Offline layout and advice tests passed against B42.23 and Viewpoint 0.1.7.2. The first-person KI5 rendering issue was confirmed fixed in a player test; multiplayer and every vehicle model have not been exhaustively tested.

## License and credits

Original fix: **astan and contributors**, MIT License. Compatibility port: **Anton**. The original copyright and MIT permission notice remain in LICENSE. The MIT license permits reuse, modification, and redistribution provided its copyright and permission notices are retained. The game, Project Viewpoint, ZombieBuddy, KI5, and their assets are separate projects and are not distributed here.

This is not an official Project Viewpoint or KI5 release.

*Glory to the Eighth Miracle of Vibe Coding!*