# Airframe Excelence

Modular aircraft systems, propulsion, procedural wing devices and graphical controllers for **Flyout**.

**Current release 0.11.21** · **Flyout 0.2504** · **MelonLoader 0.7.3 Open-Beta** · Windows x64 / .NET 6

[Download release](https://github.com/Radio-Active1991/Airframe-excelence/releases/tag/v0.11.21) · [English Wiki](https://github.com/Radio-Active1991/Airframe-excelence/wiki) · [Report an issue](https://github.com/Radio-Active1991/Airframe-excelence/issues)

## New in 0.11.21

**[Advanced Wings](WINGS.md)** adds multi-element flaps, automatic slats, droop noses, split drag rudders and working spoilers to the stock wing editor. Select **Helper â†’ Wings â†’ Advanced Wings** in the Manager. Wings still provides the original seven devices on its own.

![Moving slat and curved wing nose at three positions](Images/Slat-C.png)

**[Fuel Links valves](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Fuel-and-Tanks)** now keep their size-based flow in flight and accept a stock or custom control axis. The three controllers have new housings, connector panels and metal handles. Your saved settings carry over.

![Logic Processor, Sequence Controller and Stability Assist](Images/Controllers.png)

Tank lookup, slat motion and controller updates do less work. See the [performance measurements](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Performance-and-Compatibility) and [full change history](CHANGELOG.md).

## Install or update

**[Manager package](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.21/Airframe-Excelence-0.11.21-Manager-2.1.zip)** for selected components · **[Manual ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.21/Airframe-Excelence-0.11.21-Manual.zip)** for all modules and add-ons

Close Flyout and choose one installation method. For a manual installation, extract the ZIP and follow `READ-ME-FIRST.txt`. Copy the contents of `1-Game` beside `Flyout.exe` and the contents of `2-LocalLow` into the Flyout user folder. See the [two destination folders](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Installation#manual-installation).

Already have **Helper and Wings 0.11.21** in the Manager? You can add just the [Advanced Wings module](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.21/Airframe-Excelence-0.11.21-Advanced-Wings.zip). Use the full package for a version upgrade.

## Nozzle update in 0.11.19

The TF30 now opens and closes without a step in the outer panels. The RB199 and Olympus 593 have visible mechanisms that move with their reverser buckets. Twelve designs have revised exteriors and thinner edges.

![TF30 before and after the update at three openings](Images/TF30-Comparison.png)

[See the animated reversers](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Engines-and-Nozzles#thrust-reversers) · [View all twelve revised nozzles](Images/NozzlePreview.png)

[Modules and Add-ons](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Modules-and-Add-ons) · [Engines and Nozzles](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Engines-and-Nozzles) · [Release Notes](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Release-Notes)

## Installation with Flyout Mod Manager 2.1.0

Choose **one** installer edition. Both run the same manager.

| Download | Description |
| --- | --- |
| [Portable ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.21/Flyout-Mod-Manager-2.1.0-Portable.zip) | Extract the ZIP and run `FlyoutModInstaller.exe` with its `.config` file beside it. |
| [Setup EXE](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.21/Flyout-Mod-Manager-2.1.0-Setup.exe) | Install or repair the manager for the current Windows user. |
| [Airframe Excelence runtime ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.21/Airframe-Excelence-0.11.21-Manager-2.1.zip) | Open this ZIP in the manager to install the mod and selected components. |

Close Flyout, open the runtime ZIP in the manager, confirm the game and user-data folders and select the components you want. The manager uses the included `flyout-mod.json` manifest. The Manager requires Windows 10/11 and .NET Framework 4.8. Install MelonLoader separately.

**Updating from 0.11.18, 0.11.19, 0.11.20 or a 0.11.21 test build?** Open the full runtime ZIP directly. Update the Helper, all installed modules and your enabled add-ons together. For the Linear Servo, Spring Bearing and Spring Damper, select **Mechanical Parts**. To use the TF30, Olympus or RB199, enable **Turbines, Bleed, Hydraulics and Stability Assist** and **NATO Nozzle Pack**.

**Updating from 0.11.17 or an older managed single-package release?** First install the `Helper-Migration` ZIP inside the full runtime ZIP's `Migration` folder, then install the full ZIP while Flyout remains closed. See the [installation guide](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Installation) and [Manager guide](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Flyout-Mod-Manager).

## Components

| Component | Content |
| --- | --- |
| Helper | Required shared mod and resources |
| Motors | Piston layouts and engine options |
| Propulsion | Turbine, bleed, hydraulic and stability systems, including base nozzle designs |
| Gearboxes | CVT and two-motor gearbox |
| Wings | Seven leading- and trailing-edge devices |
| [Advanced Wings](WINGS.md) | Optional extension for Wings with eight additional device families |
| Logic | Logic Processor and Sequence Controller |
| Guns | Existing in-game gun and magazine options |
| Blimps | Lift cells and gas storage |
| Fuel Tanks | Editable tanks, pumps and valves |
| Mechanical Parts (Structures) | Spring bearings, dampers and linear servos |
| Rockets | Existing in-game rocket and RCS parts |
| Surface Finishes | Optional material finishes |
| NATO / Non-NATO Nozzle Packs | Optional cosmetic nozzle packs, both require Propulsion |

The [Parts catalog](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Parts) lists the placeable parts. Use the Manager for selective installs so dependent components are retained. The [installation instructions](INSTALL.txt) cover both packages.

## License and corresponding source

**GPL-3.0** — see [LICENSE](LICENSE). The repository contains finished component files and documentation. The separate matching [Source ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.21/Airframe-Excelence-0.11.21-Source.zip) includes mod source, build scripts, tests and original asset tools. Do not install the Source ZIP as a mod. Flyout, MelonLoader and native game assets are not redistributed.

These models and animations are artwork for Flyout. The [release notes](https://github.com/Radio-Active1991/Airframe-excelence/releases/tag/v0.11.21) describe the offline checks and tested game version.

Created by **Radio-Active1991**, with development, debugging and documentation assistance from **OpenAI ChatGPT / Codex**. Previously named Flyout Systems.
