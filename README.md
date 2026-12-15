<h1 align="center">Chaos V Ray 7 For Maya - Photoreal Rendering Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-4c9a2a?style=flat&labelColor=161b22" alt="Release 2026"></p>

<p align="center"><i>Chaos V Ray 7 For Maya - Maya rendering plugin, V-Ray 7, photoreal shading, GPU rendering</i></p>

<p align="center"><img src="./assets/cover.png" alt="Chaos V Ray 7 For Maya on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Click to Install</h2>

<p align="center">
  <a href="https://theresarogers.github.io/chaos-v-ray-7-for-maya/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added V-Ray Frame Buffer 2 light mix controls directly to the Render View, so exposure and light balance can be tuned without a round trip through the VFB.
* Improved GPU acceleration for displacement and proxy geometry on RTX workstations, with lower first-frame build time on heavy scenes.
* Fixed a crash when opening scenes saved with a V-Ray 6 material that used the legacy SSS2 subsurface model.
* Updated the Chaos License Server integration to report node availability to the new license banner in the Maya shelf.
* Removed the deprecated Maya Software renderer bridge from the plug-in preferences so only V-Ray and Arnold coexist cleanly.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 7.1.2 | 2026-02-18 | VFB light mix controls, faster GPU displacement, SSS2 crash fix |
| 7.1.1 | 2026-01-09 | License banner refresh, proxy load speedup, shelf cleanup |
| 7.1.0 | 2025-11-26 | V-Ray 7 material library, Caustics panel, denoiser updates |
| 7.0.3 | 2025-09-14 | Render View stability, log verbosity toggle, color management fix |
| 7.0.2 | 2025-07-30 | First V-Ray 7 feature set, new scatter tool, GPU light cache |

## Core features

* Integrates V-Ray lighting, shading, and sampling nodes into the Maya hypershade and Render Setup.
* Renders with the V-Ray Frame Buffer 2, including light mix, bloom, glare, and film grain post controls.
* Delivers CPU and GPU rendering paths that share materials and geometry between both modes.
* Ships the V-Ray Material Library with ready-to-use shaders for skin, metal, plastic, and architectural glass.
* Provides V-Ray Proxy and V-Ray Scene export for loading heavy geometry without keeping it in the Maya scene.
* Supports ACEScg and OCIO color management for consistent output across discipline pipelines.
* Includes the V-Ray Switch and Render Mask tools for per-object and per-attribute render overrides.
* Exports to EXR, PNG, TIFF, and JPEG with multi-layer, multi-channel output for compositor handoff.

## Migration from previous versions

Scenes and material libraries authored in V-Ray 6 load in V-Ray 7 with their materials intact, but the legacy SSS2 subsurface model and the Maya Software renderer bridge are no longer available. The light mix and post controls have moved from the old VFB tabs into the new VFP 2 dock, and V-Ray 6 render presets must be re-saved after opening a scene in 7.0 or later.
​
Upgrade by installing V-Ray 7 over the existing V-Ray 6 install, then relaunch Maya. Before overwriting, copy your V-Ray 6 preset folder from `C:\ProgramData\Chaos\V-Ray\Maya\presets` to a backup location and re-import those presets through the V-Ray rollout after the first launch. The license server connection is picked up from the previous install, so no reactivation is needed on the same machine.
​
## FAQ
​
### Does V-Ray 7 for Maya render scenes without a Chaos license server?
Yes, for local single-machine sessions the plug-in runs in demo mode with a watermark. Network render nodes and production output still require an active Chaos License Server connection.

### Can I keep V-Ray 6 installed alongside V-Ray 7 for Maya?
Only one V-Ray version per Maya year can be active at a time. Separate installs for different Maya versions, such as 2024 and 2026, can coexist on the same Windows machine.

### Which Maya versions does the V-Ray 7 plug-in build load into?
The plug-in loads into Maya 2024 through 2026 on Windows 10 and 11. Maya 2023 and earlier are not supported by the 7.x builds and need a separate V-Ray 6 install.

### Where do V-Ray render settings live in a Maya scene file?
V-Ray render settings are stored inside the `.ma` or `.mb` scene file and are also written to the render settings node. Moving a scene between machines carries the settings with it automatically.

## Notes

Chaos V-Ray and Maya are trademarks of their respective owners, Chaos Software and Autodesk. V-Ray 7 for Maya is a third-party plug-in distributed on this page for Windows 10 and 11 workstations only.

<!-- m:570db2a88c -->
