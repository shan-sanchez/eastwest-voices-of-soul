<h1 align="center">Eastwest Voices Of Soul - Gospel Vocal Sample Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0891b2?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Eastwest Voices Of Soul - soul vocal samples, gospel phrases, harmony multisamples, word-building patches</i></p>

<p align="center"><img src="./assets/cover.png" alt="Eastwest Voices Of Soul on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Get It for Windows 10/11</h2>

<p align="center">
  <a href="https://shan-sanchez.github.io/eastwest-voices-of-soul/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added 120 new lead vocal phrases in the Word Builder browser, tagged by syllable count and key.
* Fixed a bug where harmony multisamples failed to load after switching sample rate in the standalone player.
* Improved disk streaming for ad-lib multisamples, reducing first-note latency by roughly 40 percent.
* Removed the legacy 32-bit VST2 wrapper from the installer package.
* Updated the patch browser to remember the last opened folder per library tab across sessions.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Word Builder phrase tags, streaming fix, 32-bit wrapper removed |
| 2026.1 | 2026-01-14 | Harmony multisample retune, browser folder memory, installer cleanup |
| 2025.6 | 2025-11-19 | Ad-lib velocity layers, phrase search, crash on close fixed |
| 2025.5 | 2025-10-07 | Lead phrase expansion, patch rename, license check speedup |
| 2025.4 | 2025-08-22 | Word Builder syllable editor, stereo width control, path fixes |

## Core features

* Lead vocal phrases recorded across soul and gospel styles, mapped to tempo-synced keyswitches.
* Ad-lib and harmony multisamples with round-robin variation and velocity layers.
* Word-building patches that assemble sung syllables into custom phrases.
* Patch browser with search, tagging, and per-tab folder memory.
* Standalone Windows player plus VST3 and AAX plugin formats.
* Stereo width and reverb sends adjustable per patch from the mixer panel.
* Sample library stored in a single relocatable content folder.

## Migration from previous versions

Version 2026.2 drops the 32-bit VST2 wrapper and moves patch metadata from the old `voicesofsoul.ini` file into the per-user `Patches.json` index under `%APPDATA%\Eastwest\VoicesOfSoul`. Existing projects that reference the 32-bit plugin will prompt for a plugin replacement on load. Multisample content files are unchanged and remain compatible.

Before upgrading, back up `%APPDATA%\Eastwest\VoicesOfSoul` and note your current content folder path. Run the 2026.2 installer, point it at the existing content folder so samples are not re-downloaded, then open the patch browser once to let it rebuild `Patches.json`. Re-save any project that used the 32-bit wrapper with the VST3 version selected.

## FAQ

### Do the word-building patches work without a MIDI keyboard?

Yes. The Word Builder panel accepts text input and maps syllables to keys automatically, so phrases can be typed and auditioned from the on-screen keyboard.

### Can I keep my old content folder when upgrading to 2026.2?

Yes. The installer detects an existing content folder and reuses it. Only the patch index is rebuilt, and the audio content is not modified.

### Why did my project ask for a missing plugin after updating?

The 32-bit VST2 wrapper was removed in 2026.2. Load the project, choose VST3 when prompted, and re-save it.
​
### Does the harmony multisample retune affect existing patches?
​
No. Patch files store their own tuning offsets, so saved patches sound the same. Only newly loaded default multisamples use the retuned base.

## Notes
​
Eastwest Voices Of Soul is a product of EastWest Sounds. Windows, VST, and AAX are trademarks of their respective owners. Sample content and patch formats are subject to the EastWest license agreement included with the installer.

<!-- m:ad9439b7c2 -->
