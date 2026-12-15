<h1 align="center">Tracktion Dawesome Novum - Granular Synthesis Instrument for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-2b8a3e?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Tracktion Dawesome Novum - granular synth plugin, sample resynthesis, six-layer engine, modulation routing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Tracktion Dawesome Novum on Windows, reference page banner" width="100%"></p>

<h2 align="center">Download for Windows 10/11</h2>

<p align="center">
  <a href="https://elizabethn52.github.io/tracktion-dawesome-novum/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added per-layer grain density controls to the Layer Editor, so each of the six layers can run its own scatter amount without leaving the Sound panel.
* Fixed an audio dropout that occurred when loading large WAV sample sets from a network drive on first insert.
* Improved resynthesis performance for long source files, cutting the analysis pass on a 60 second sample by roughly 40 percent.
* Removed the legacy XML preset importer from the File menu; .novumpreset and .fxp files continue to load normally.
* Updated the bundled installer to ship the current VST3 and AAX builds in a single package.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.4 | 2026-05-19 | Per-layer grain density, faster resynthesis analysis, network drive load fix |
| 2026.3 | 2026-03-04 | Modulation matrix copy and paste, envelope curve redraw, UI scaling |
| 2026.2 | 2026-01-22 | Six-layer sound engine rebuild, MIDI learn for macro knobs |
| 2025.9 | 2025-10-08 | New spectral freeze mode, presets browser search, AAX stability fixes |
| 2025.8 | 2025-07-15 | Grain size modulation targets, dry/wet per layer, CPU usage reduction |

## Core features

* Sample-to-granular resynthesis turns any WAV or AIFF file into a playable grain source.
* Six-layer sound engine with independent tuning, level, pan and filter per layer.
* Modulation routing matrix with drag assignment from LFOs, envelopes and MIDI sources.
* Spectral grain editing for drawing and scrubbing through the resynthesis timeline.
* Factory preset library organized by sound category, with tag search in the browser.
* Macro controls that map multiple parameters and respond to both MIDI CC and automation.
* Multi-format plugin delivery as VST3, VST2 and AAX for Windows DAWs.
* Resizable interface that scales cleanly across high DPI displays.

## Migration from previous versions

Version 2026.4 keeps the .novumpreset format introduced in the 2026 line, so user presets saved there load unchanged. Users coming from 2025.x versions will notice that the old XML preset importer is gone and that global settings moved from the Registry into a JSON file under the Tracktion user data folder. Project sessions saved with 2025.x instances reopen with their grain and layer routings intact.

Before upgrading, export any presets created before 2026 into the current .novumpreset format and copy your existing preset folder to a backup location outside Program Files. After the install completes, open the plugin once so it can write the new settings JSON, then point the Preset Browser at your backed-up folder to restore your library. No reauthorization is needed for licenses issued in 2025 or later.

## FAQ

### Does Novum resynthesize samples in real time or on load?

Analysis runs on load or when you drop a new sample onto a layer. Once a source file has been analyzed, the resulting grain data is cached in the project so subsequent playback does not repeat the analysis pass.

### Can I run two Novum instances on the same track?

Yes. Grain caches are stored per instance, so stacking two instances works normally. Watch overall CPU if both instances use long source samples with high grain counts.

### Where are my presets and analysis caches kept?

Presets live in the preset folder configured in the Preset Browser. Analysis caches sit alongside the project file unless you have pointed the cache directory elsewhere in the plugin settings.

### Do macro assignments survive version updates?
​
Macro to parameter mappings are stored inside the preset and the session, so they carry forward across updates. MIDI CC bindings are stored per machine in the settings JSON and need to be rechecked after a major version change.

## Notes

Tracktion and Dawesome Novum are trademarks of Tracktion Corporation. Windows is a trademark of Microsoft Corporation. Plugin formats and DAW names are property of their respective owners. Version details and release dates are provided for reference.

<!-- m:2ed18913a1 -->

