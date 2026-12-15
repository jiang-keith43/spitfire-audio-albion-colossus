<h1 align="center">Spitfire Audio Albion Colossus - Cinematic Orchestra Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-1f6feb?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><i>Spitfire Audio Albion Colossus - orchestral sample library, hybrid synth textures, articulation browser</i></p>

<p align="center"><img src="./assets/cover.png" alt="Spitfire Audio Albion Colossus on Windows, reference page banner" width="100%"></p>

<h2 align="center">Install Wizard for Windows</h2>

<p align="center">
  <a href="https://jiang-keith43.github.io/spitfire-audio-albion-colossus/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a resizable articulation browser dock with filter persistence across sessions, saved to `colossus_prefs.json` in `%APPDATA%\SpitfireAudio\Colossus`.
* Fixed note-off dropouts on 120-piece string ensembles when switching articulations mid-phrase under 64-sample buffer sizes.
* Improved hybrid synth pad load times by roughly 40 percent through lazy streaming of texture layers in the Kontakt-based player.
* Removed the legacy 32-bit VST2 wrapper from the installer, leaving VST3, AAX and standalone builds only.
* Added batch patch migration so older `.spitcol` multi-instruments open with articulation mappings remapped to the new browser.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-02-18 | Resizable articulation dock, note-off fix, faster synth loads |
| 2026.2 | 2026-01-07 | Hybrid texture layer controls, MIDI learn fixes |
| 2025.4.1 | 2025-11-21 | Brass tuning corrections, installer cleanup |
| 2025.4 | 2025-10-30 | New epic percussion patches, browser search |
| 2025.3.2 | 2025-09-12 | Sample path repair, crash fix on project reload |
​
## Core features
​
* Ships 120-piece orchestral sections covering strings, brass, woodwinds and percussion.
* Includes hybrid synth textures layered alongside acoustic recordings for scoring.
* Provides a unified articulation browser with per-section filtering and search.
* Supports VST3, AAX and standalone Windows builds.
* Maps dynamics and expression to CC1, CC11 and velocity by default.
* Offers round-robin and legato scripting for sustained ensemble playing.
* Keeps multi-instruments in `.spitcol` format for reuse across projects.
* Includes mic position mixing with per-position level and pan controls.

## Migration from previous versions

Version 2026.3 drops the 32-bit VST2 wrapper, so projects that reference `AlbionColossus.dll` in a 32-bit host will need to be re-pointed at the VST3 build. The articulation browser now stores its state in `%APPDATA%\SpitfireAudio\Colossus\colossus_prefs.json` rather than the old registry keys, and existing `.spitcol` files are converted on first open; the originals are left untouched.

Before upgrading, back up `%APPDATA%\SpitfireAudio\Colossus` and your project `.spitcol` files to a separate folder. Run the 2026.3 installer over the existing install, launch the standalone build once so the preference import runs, then reopen your DAW projects and confirm each instance loads the VST3 plugin. If a legacy multi-instrument reports missing articulations, delete it and re-add the patch from the browser.

## FAQ
​
### Can I keep the 2025.4 install alongside 2026.3?

No, the installer replaces the plugin binaries in the shared Spitfire Audio folder. Keep a system restore point or an installer copy if you need to roll back.

### Where does the articulation browser save my filter presets?

They live in `colossus_prefs.json` under `%APPDATA%\SpitfireAudio\Colossus`. Copy that file to move presets between machines.

### Why do my old projects show a missing plugin after updating?

They point at the removed 32-bit VST2 wrapper. Swap the instance for the VST3 version and re-call the articulation you were using.

### Do the hybrid synth textures still stream from the original sample drive?

Yes. The lazy-streaming change in 2026.3 only alters when layers load, not where they are read from, so existing library paths remain valid.

## Notes

Spitfire Audio, Albion Colossus and related marks are trademarks of Spitfire Audio Holdings Ltd. Windows is a trademark of Microsoft Corporation. This page describes software behavior for the listed releases only; consult the vendor for licensing and support terms.

<!-- m:b245a91438 -->
