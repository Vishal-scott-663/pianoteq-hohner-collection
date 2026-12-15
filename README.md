<h1 align="center">Pianoteq Hohner Collection - Reed and Harmonica Instruments on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-4c9a2a?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Pianoteq Hohner Collection - reed instrument pack, harmonica model, Pianoteq add-on, accordion sounds</i></p>

<p align="center"><img src="./assets/cover.png" alt="Pianoteq Hohner Collection on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://vishal-scott-663.github.io/pianoteq-hohner-collection/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added per-instrument reed detune sliders to the Reed panel, adjustable between 0 and 12 cents for each of the five Hohner models.
* Fixed an issue where the harmonica models dropped notes above velocity 118 when the keyboard was set to split mode.
* Improved memory handling when switching between the accordion and melodica models, cutting load time from the instrument browser by roughly 40 percent.
* Removed the legacy Hohner_Reeds.fxp preset format in favor of the .ptqfx container used since 2025.3.
* Updated the bundled instrument definitions to match Pianoteq engine build 8.4.2, including revised bellows response curves.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.1 | 2026-01-14 | Per-reed detune sliders, split mode fix, faster model switching |
| 2025.3 | 2025-09-22 | New .ptqfx preset container, melodica bellows remap, engine 8.3 support |
| 2025.2 | 2025-05-08 | Harmonica velocity curve fix, accordion register buttons, UI scale option |
| 2025.1 | 2025-02-19 | Five instrument models retuned, MIDI CC mapping editor, preset browser search |
| 2024.4 | 2024-10-30 | Initial Hohner Collection release, chromatic harmonica, accordion, melodica |

## Core features

* Modeled reed and harmonica instruments from the Hohner line: chromatic harmonica, accordion, melodica, and two diatonic harmonicas.
* Runs inside the Pianoteq engine, so physical modeling parameters such as reed stiffness and bellows pressure are editable per instrument.
* Velocity response curves tuned per model, with separate curves for harmonica draw and blow directions.
* Per-instrument detune and reed pairing controls that shift individual reeds in cents.
* Register and coupler switches for the accordion model, mapped to MIDI CC and switchable from the Reeds panel.
* Preset browser with search across all five instruments and import of factory .ptqfx preset containers.
* MIDI learn for all reed and bellows parameters, saved with the session preset.
* Scalable interface that follows the host plugin window size on Windows 10/11 displays.

## Migration from previous versions

Version 2026.1 drops the .fxp preset format that earlier Hohner Collection releases wrote to the instrument folder. Presets saved in 2025.2 or earlier will not appear in the browser until they are re-exported as .ptqfx, and the old global reed detune value is now stored per instrument rather than once for the whole collection. The engine build requirement also moves to Pianoteq 8.4.x, so sessions that reference the older engine build will prompt for an upgrade when opened.

Before upgrading, back up your custom presets by copying the contents of `%APPDATA%\Pianoteq\HohnerCollection\Presets` to another folder. Install 2026.1 over the existing version, then open the preset browser and use Import to load each backed-up .fxp file, which converts it to .ptqfx on save. Re-check any hand-edited reed detune values in the Reeds panel, since they no longer carry over from the old global setting.
​
## FAQ

### Does the Hohner Collection include the diatonic harmonica models with draw and blow curves separated?

Yes. The two diatonic harmonicas ship with separate velocity curves for the draw and blow direction, editable from the Reeds panel, and the curves are saved inside the .ptqfx preset container.

### Can I adjust individual reeds inside the accordion model without changing the whole instrument?

The per-reed detune sliders added in 2026.1 adjust each reed between 0 and 12 cents independently, so you can offset a single reed while leaving the other reeds at their factory values.

### Where are my Hohner Collection presets stored on Windows?

Presets written by 2026.1 live in `%APPDATA%\Pianoteq\HohnerCollection\Presets` as .ptqfx files. Earlier .fxp presets need to be re-imported through the preset browser once.

### Do the register switches on the accordion model respond to standard MIDI CC?

They do. Register and coupler switches are mapped to the MIDI CC numbers shown in the Reeds panel, and the mappings can be changed with MIDI learn and stored with the session.

## Notes

Pianoteq is a registered trademark of Modartt. Hohner and the instrument names referenced in this collection are trademarks of Matth. Hohner AG. This software package is not affiliated with, endorsed by, or sponsored by either company.

<!-- m:49e0932e84 -->

