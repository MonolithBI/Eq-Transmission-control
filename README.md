# Manual Transmission (VISE plugin)

A drop-in manual gearbox for GTA VI (Xbox Series build **1.0.2.1**) on PC runners, played with a controller, with a
rev counter on screen.

This is a port of **[Manual-6](https://github.com/jackonick/Manual-6) by jackonick**: the same idea, behaviour and
game research, rebuilt as a standalone plugin. Manual-6 is a *source mod* compiled into a VIctory-family runner; this
is one `.asi` file you drop into **VISE**'s `plugins` folder, with no runner rebuild.

> **Status: early.** Tested on VODKA only, so far. LarpCity and CNF-Larp use the same input path and should work,
> but haven't been tried yet.

## What it does

It doesn't replace the game's gearbox, it *drives* it: the plugin tells the game's own gearbox which gear to hold,
and the game's own clutch, shift timing, torque cut and rev limiter do the rest. Only the player's car is affected;
traffic and on-foot controls are untouched.

| Button (controller, in a car) | Does |
|---|---|
| **X + B together** | Switch manual ⇄ automatic |
| **X (tap)** / **B (tap)** | Shift up / down (manual) |
| **LB (hold)** | Clutch (manual) |
| X / B (hold) | The game's own action, as normal |
| **Hold DPAD DOWN** | Every button is the game's again (the game's map and camera view) |
| **Hold DPAD DOWN, press B** | Hide or show the gauge; a "CAR GAUGE" row shows in that view |

A downshift that would over-rev the engine is refused. Every button can be changed in the ini.

**The gauge:** a rev counter beside the minimap with the gear (green in manual, yellow with the clutch in, white in
automatic) and the road speed. It shows only while you drive, and hides in menus, on loading screens and when the
screen fades out. Size and place are set in the ini; saving the ini with the game running moves it at once.

## Requirements

- A runner VISE supports, such as **VODKA**, **LarpCity** or **CNF-Larp**
  ([VISE's list](https://github.com/letilav0/VISE#install-30-seconds)).
- **[VISE](https://github.com/letilav0/VISE/releases/latest)**, the latest release, installed beside the runner exe.
  This plugin follows VISE's newest version; older ones aren't supported.
- Game build 1.0.2.1. On any other build the plugin logs a warning and does nothing.
- For the gauge: `enable_overlay = true` in `vise.ini`. Without it the gearbox works and there is no gauge.

> **Known issue: VISE's overlay with the Steam overlay.** With both on, the game can hang on the loading screen
> (VISE's and Steam's `Present` hooks call each other). Until VISE has a fix, turn the Steam overlay off for the game,
> or leave `enable_overlay = false` and play without the gauge.

## Install

Copy `ManualTransmission.asi` and `ManualTransmission.ini` into VISE's `plugins\` folder, next to your runner
(for VODKA: the folder holding `vodka.exe`). On VODKA you can turn it on and off in **Mods → VISE**.

Settings are in `ManualTransmission.ini`; each one is explained there. With `log = true` the plugin writes the
player's gearbox to `vise.log` twice a second, which helps with bug reports.

## Building

Needs Windows, Visual Studio 2022 (C++ desktop workload) and CMake 3.24+. The VISE SDK and MinHook are downloaded
at configure time.

```powershell
.\tools\doctor.ps1      # check tools, find runners and VISE
.\tools\build.ps1       # configure, build, run the unit tests
.\tools\deploy.ps1      # copy the plugin into your runner's VISE plugins folder
.\tools\package.ps1     # build a release zip into dist\
```

`src/core/` is pure C++20 and unit tested (`tests/`, doctest); `src/plugin/` is the Windows and VISE glue.

## License and credits

GPL-3.0-or-later, the same as Manual-6, whose design, game research and SPEC this project is based on.
See [CREDITS.md](CREDITS.md). No game files or game code are included.
