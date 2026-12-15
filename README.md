<h1 align="center">Reallusion Skingen - Skin Texturing and Pore Detail Tool on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1f6feb?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Reallusion Skingen - skin texturing, texture layering, pore detail editing, material export</i></p>

<p align="center"><img src="./assets/cover.png" alt="Reallusion Skingen on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup Assistant</h2>

<p align="center">
  <a href="https://ribeiroartem.github.io/reallusion-skingen/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a pore detail brush with adjustable radius and depth falloff inside the Pore Detail panel.
* Added FBX and glTF material export that carries base color, roughness, and normal layers as separate texture maps.
* Fixed layer masks losing their feathered edges after reopening a project saved in 2026.1.
* Improved texture layer compositing speed on large 8K skin maps by roughly 30 percent during brush strokes.
* Removed the legacy 2025.x project converter from the File menu. Existing projects open directly after import.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-03-11 | Pore detail brush, FBX and glTF material export, layer mask fix |
| 2026.1 | 2026-01-27 | Layer stack reorder, 8K map support, blend mode presets |
| 2025.4.1 | 2025-11-18 | Color picker accuracy fix, Undo history depth, Wacom pressure curve |
| 2025.4 | 2025-10-02 | Normal layer editing, skin tone swatches, PNG export with alpha |
| 2025.3 | 2025-08-14 | Multi-layer mask import, project autosave interval control |

## Core features
​
* Texture layering with per-layer masks, blend modes, and opacity controls.
* Pore detail editing on separate layers, with brush falloff and density settings.
* Material export to FBX, glTF, and PNG texture sets for downstream 3D pipelines.
* 8K skin map support with tiled preview during brush work.
* Skin tone swatches and color matching across character projects.
* Non-destructive layer stack with reordering and per-layer visibility toggles.
* Wacom tablet pressure support with adjustable brush response curves.
* Project autosave with a configurable interval and restore history.

## Migration from previous versions

Version 2026.2 drops the legacy 2025.x project converter and changes the internal layer mask format to store feathering as a separate channel. Projects created in 2025.4 or earlier open normally, but masks with hard edges may need a re-feather pass after conversion. Presets saved under `%APPDATA%\Reallusion\Skingen\presets` from before 2026.1 use the old brush schema and are not loaded automatically.

Back up your `Skingen` folder under `%APPDATA%\Reallusion\` before upgrading. After installing 2026.2, open the Brush Presets panel and use Import Legacy Presets to convert old brush files. Projects saved in 2026.1 or newer need no action.

## FAQ
​
### Can I export pore detail layers into an existing character material?

Yes. Use File, Export Material and pick FBX or glTF. Pore detail layers export as a normal map and a roughness map alongside the base color, so they slot into your existing character shader.

### Does the pore detail brush work on 8K skin maps without lag?

On machines with 16 GB of RAM or more, brush strokes update in the tiled preview while the full 8K map recomposites in the background. You can lower the preview tile resolution in Preferences if strokes feel slow.

### Are projects from 2025.3 still openable in 2026.2?
​
Yes. They open directly. Layer masks with hard edges may need re-feathering, and old brush presets require one manual import from the Brush Presets panel.

### Where are my brush presets and autosave files stored on Windows?

Presets and autosave history live under `%APPDATA%\Reallusion\Skingen\`. Autosave interval is set in Preferences, General.
​
## Notes

Reallusion Skingen is a product of Reallusion Inc. Windows is a trademark of Microsoft Corporation. FBX is a trademark of Autodesk, Inc. glTF is a trademark of The Khronos Group Inc. All other product names are trademarks of their respective owners.

<!-- m:1e8003f66c -->

