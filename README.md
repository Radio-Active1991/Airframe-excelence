# Airframe Excelence

Modular aircraft systems, propulsion, procedural wing devices and graphical controllers for **Flyout**.

**Current release: 0.11.18** · **Flyout 0.2504** · **MelonLoader 0.7.3 Open-Beta** · Windows x64 / .NET 6

[Download release](https://github.com/Radio-Active1991/Airframe-excelence/releases/tag/v0.11.18) · [English Wiki](https://github.com/Radio-Active1991/Airframe-excelence/wiki) · [Report an issue](https://github.com/Radio-Active1991/Airframe-excelence/issues)

## New in 0.11.18

- Modular installation: one required Helper, ten selectable modules and three optional add-ons. The complete installation retains all 29 placeable parts.
- 19 authored nozzle designs in total, divided between the Propulsion base and two optional nozzle packs. New individual game meshes, material maps, openings and animations; the Olympus and RB199 display buckets now animate and reuse the game's exhaust graphics.
- 90-degree and T-Bullhorn exhaust models, plus individual nozzle texture options and compatibility with the Surface Finishes add-on.
- Stable part paths and existing craft selection IDs. Add-ons can be enabled and disabled independently in the Manager, with dependency checks.

![Nozzle catalog](Images/NozzlePreview.png)

[Modules and Add-ons](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Modules-and-Add-ons) · [Engines and Nozzles](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Engines-and-Nozzles) · [Release Notes](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Release-Notes)

## Installation with Flyout Mod Manager 2.1

Choose **one** installer edition. Both run the same manager.

| Download | Description |
| --- | --- |
| [Portable ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.18/Flyout-Mod-Manager-2.1.0-Portable.zip) | Extract, keep the `.config` beside the EXE, and run it. |
| [Setup EXE](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.18/Flyout-Mod-Manager-2.1.0-Setup.exe) | Install or repair the manager for the current Windows user. |
| [Airframe Excelence runtime ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.18/Airframe-Excelence-0.11.18-Manager-2.1.zip) | Open this ZIP in the manager to install the mod and selected components. |

Close Flyout, open the runtime ZIP in the manager, confirm the game and user-data folders and select the components you want. The manager uses the included `flyout-mod.json` manifest. Windows 10/11 and .NET Framework 4.8 are required for the manager; MelonLoader is installed separately.

**Updating from 0.11.17 or an older managed single-package release?** First install the `Helper-Migration` ZIP inside the full runtime ZIP's `Migration` folder, then install the full ZIP while Flyout remains closed. An existing modular test.3–test.11 installation can update directly. See the [installation guide](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Installation) and [Manager guide](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Flyout-Mod-Manager).

## Components

| Component | Content |
| --- | --- |
| Helper | Required shared mod and resources |
| Motors | Piston layouts and engine options |
| Propulsion | Turbine, bleed, hydraulic and stability systems; base nozzle designs |
| Gearboxes | CVT and two-motor gearbox |
| Wings | Procedural wing devices |
| Logic | Logic Processor and Sequence Controller |
| Guns | Existing in-game gun and magazine options |
| Blimps | Lift cells and gas storage |
| Fuel Tanks | Editable tanks, pumps and valves |
| Structures | Spring bearings, dampers and linear servos |
| Rockets | Existing in-game rocket and RCS parts |
| Surface Finishes | Optional material finishes |
| NATO / Non-NATO Nozzle Packs | Optional cosmetic nozzle packs, both require Propulsion |

The [Parts catalog](https://github.com/Radio-Active1991/Airframe-excelence/wiki/Parts) lists the placeable parts. Use the Manager for selective installs so dependent components are retained. For manual installs, follow the [folder mapping](flyout-mod.json) and [installation instructions](INSTALL.txt).

## License and corresponding source

**GPL-3.0** — see [LICENSE](LICENSE). The repository contains finished component files and documentation. The separate matching [Source ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.18/Airframe-Excelence-0.11.18-Source.zip) includes mod source, build scripts, tests and original asset tools. Do not install the Source ZIP as a mod. Flyout, MelonLoader and native game assets are not redistributed.

The project adds features to the Flyout game; its artwork and controls are not engineering designs for real aircraft. Compatibility is stated for the tested version, with no universal FPS guarantee.

Created by **Radio-Active1991**, with development, debugging and documentation assistance from **OpenAI ChatGPT / Codex**. Previously named Flyout Systems.
