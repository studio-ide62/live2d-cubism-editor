<h1 align="center">Live2d Cubism Editor - 2D Character Rigging Tool for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0891b2?style=flat" alt="Version 2026"></p>

<p align="center"><i>Live2d Cubism Editor - 2D rigging, mesh editing, motion keyframing, character animation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Live2d Cubism Editor on Windows, reference page banner" width="100%"></p>

<h2 align="center">One-Click Setup</h2>

<p align="center">
  <a href="https://studio-ide62.github.io/live2d-cubism-editor/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a per-deformer weight brush in the Model workspace so vertex influence on warp and rotation deformers can be painted directly on the mesh.
* Improved PSD import for layered files exported from Photoshop 2025, preserving layer groups, blend modes, and guide layer names instead of flattening them into a single art mesh set.
* Fixed a crash that occurred when opening .cmo3 projects containing more than 400 art meshes after switching between the Modeling and Animation workspaces.
* Reduced viewport redraw time by 35 percent on high density displays when realtime physics preview is enabled during keyframing.
* Removed the legacy .cmox export path; projects now export only to .moc3 and .cmo3 with the current SDK.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-01-20 | Weight brush, PSD 2025 import, physics preview performance |
| 2026.1 | 2025-10-07 | Curve editor rewrite, keyframe copy between tracks |
| 15.4.1 | 2025-07-15 | Deformer selection fix, updated moc3 SDK |
| 15.4 | 2025-05-28 | Glue deformer controls, motion track grouping |
| 15.3.2 | 2025-02-11 | Mesh triangulation fix, import dialog cleanup |

## Core features

* Build layered 2D character models and bind every part into a single rigged source file.
* Edit polygon meshes with subdivision, automatic triangulation, and vertex weight painting on deformers.
* Keyframe parameters on a timeline, with Bezier curve editing and motion tracks grouped per parameter.
* Apply physics settings to hair, clothing, and accessories that respond to body movement in realtime preview.
* Import layered PSD artwork directly and convert layers into art meshes while keeping names and hierarchy.
* Export runtime models to .moc3 and project sources to .cmo3 for use with the Cubism SDK on Windows.
* Preview animation playback at adjustable frame rates while editing deformers in the same viewport.
​
## Migration from previous versions

Version 2026.2 drops the legacy .cmox export format, so projects that still rely on .cmox output must be re-exported as .moc3 before upgrading. Physics setting files from 15.x are read on first launch and converted in place, and any custom keybindings stored under the old user profile folder are carried over automatically. The guide layer behavior for PSD import changed slightly: layers marked as guides in Photoshop now import as non-rendering reference layers instead of art meshes.

Before upgrading, open each active project in your current version and save a copy, then copy the Cubism Editor settings folder from %APPDATA%\Live2D\Cubism to a backup location. After installing 2026.2, the first launch asks whether to import settings from the previous version; accept to restore keybindings and toolbar layouts from the backup. Projects saved in 2026.2 cannot be reopened in 15.x, so keep the copies until your team has migrated.

## FAQ

### Can I open a 15.x .cmo3 project in version 2026.2?

Yes. Version 2026.2 converts older project files on open and keeps physics settings intact. Save a copy first, because the converted file will no longer open in 15.x once saved.

### Does the weight brush work on rotation deformers as well as warp deformers?

The brush affects any deformer that stores per-vertex weights, including rotation deformers, warp deformers, and glue parents. Weights are stored in the .cmo3 source and exported with the model.

### Why did my .cmox export disappear after updating?
​
The legacy .cmox format was removed in 2026.2. Use the export menu to write .moc3 files instead, which the current Cubism SDK loads on all supported targets.

### Can I keep editing a project while physics preview is running?
​
Yes. Realtime preview stays active while you move meshes, paint weights, or adjust parameter keys, and the viewport redraw changes in 2026.2 make this practical on high density displays.

## Notes

Live2D and Cubism Editor are trademarks of Live2D Inc. This page distributes the official Windows build of Cubism Editor and does not modify the installer. Version numbers and release dates reflect published releases from Live2D Inc.

<!-- m:d50bef2e05 -->

