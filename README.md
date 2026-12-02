<h1 align="center">Kontakt 8 - Sampler and Instrument Host for Windows 10/11</h1>

<p align="center"><i>Kontakt 8 is a software sampler and instrument platform that loads sampled libraries, applies modulation and built-in effects, and hosts KSP and Lua scripting. The Windows build runs as a standalone application, a VST3/AU plugin, and an AAX plugin inside compatible DAWs on Windows 10 and 11.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-f59e0b?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Kontakt 8 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://forg3io.github.io/kontakt-8-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

Kontakt 8 is the current version of Native Instruments' sampler engine. It loads third-party and factory libraries from the Native Access database, provides per-instrument sample playback with multi-layer mapping, routes audio through its internal insert and send effects, and runs KSP and Lua scripts that control note handling, modulation, and UI panels. The Windows build ships as a 64-bit executable, a VST3 plugin, and an AAX plugin for Pro Tools, and it connects to Native Access for library authorization and updates.

On Windows the application installs into `C:\Program Files\Common Files\VST3` for plugin discovery and into `%LOCALAPPDATA%\Native Instruments` for user data. The user chooses library installation drives, the audio interface and buffer size, and whether the standalone or plugin instance handles a session; the product itself handles sample streaming from disk, plugin registration with the host, and authorization through Native Access.

## Capabilities

* Registers a VST3 plugin in `C:\Program Files\Common Files\VST3` and an AAX plugin under `C:\Program Files\Common Files\Avid\Audio\Plug-Ins` so DAWs enumerate Kontakt 8 on their next scan.
* Streams samples from disk through a background loading thread, with a configurable preload buffer per instrument set in the Memory tab of the options dialog.
* Runs KSP and Lua scripts inside a sandboxed script engine bound to the loaded instrument, with script errors reported to the host log file.
* Provides an internal effects rack with EQ, compression, reverb, and delay inserts routed per instrument bus and per output channel.
* Exposes MIDI input through WinMM and the host MIDI port, and supports multi-channel MIDI for multi-timbral instrument slots.
* Writes crash dumps and diagnostic logs to `%LOCALAPPDATA%\Native Instruments\Kontakt 8\Logs` when the standalone application closes unexpectedly.
* Handles NKS controller integration through the Komplete Kontrol driver, mapping eight rotary encoders and the browser to the loaded instrument.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit, version 1809 or later) | Windows 11 (64-bit, current release) |
| CPU | Intel Core i5 or AMD equivalent, SSE4.2 | Intel Core i7 or AMD Ryzen 7, AVX2 |
| RAM | 8 GB | 16 GB or more |
| GPU or network | DirectX 11 compatible display adapter | Dedicated GPU, 1920x1080 or higher |
| Storage | 20 GB free for application and factory content | SSD with 100 GB or more for libraries |
| Library format | Kontakt 5 or later library, authorized in Native Access | Kontakt 7 or 8 library content |

## Engine Comparison

| Engine mode | Voice limit | Disk streaming | Scripting | Best for |
|---|---|---|---|---|
| Standalone | 256 voices per instance | Background thread, adjustable preload | KSP and Lua | Practice, live performance, testing libraries |
| VST3 plugin | 256 voices, host dependent | Shared with host audio thread | KSP and Lua | Studio production in any VST3 DAW |
| AAX plugin | 256 voices, Pro Tools dependent | Shared with Pro Tools audio engine | KSP and Lua | Pro Tools sessions and post-production |
| Multi-timbral slot | 64 MIDI channels per instance | Loaded per slot | KSP and Lua per slot | Orchestral templates and large sessions |

Pick the standalone mode when you want to audition libraries without a DAW attached, and the VST3 or AAX plugin when the session already routes MIDI and audio through a host. Multi-timbral slots are the choice when one instance must cover several instruments across separate MIDI channels.

## Configuration Reference

Kontakt 8 writes user settings, database files, and logs to the following locations under the Windows user and program data profiles.

| Path | Purpose |
|---|---|
| `%LOCALAPPDATA%\Native Instruments\Kontakt 8` | User settings, browser database, and per-user preferences |
| `%LOCALAPPDATA%\Native Instruments\Kontakt 8\Logs` | Standalone and plugin diagnostic logs and crash dumps |
| `%APPDATA%\Native Instruments\Kontakt 8` | Roaming configuration copied between user profiles |
| `%PROGRAMDATA%\Native Instruments\Kontakt 8` | Shared library database and authorization cache |
| `C:\Program Files\Common Files\VST3` | Installed VST3 plugin binary scanned by DAWs |
| `C:\Program Files\Common Files\Avid\Audio\Plug-Ins` | Installed AAX plugin binary scanned by Pro Tools |

## Everyday Usage

* Launch the standalone application and open the Browser tab to load a library from the Libraries pane.
* Open Options and set the audio device, sample rate, and preload buffer size on the Audio and Memory tabs before loading large instruments.
* Right-click an empty slot in the multi-rack and choose Add Instrument to stack several libraries on separate MIDI channels.
* Open the Script Editor from the instrument header to paste a KSP script and watch the console panel for compile errors.

## FAQ

### Does Kontakt 8 run as a 64-bit application only?
Yes. The Windows build is 64-bit only and will not load into 32-bit hosts or run on 32-bit Windows.

### Can I use Kontakt 8 libraries without Native Access?
No. Library authorization, installation, and updates are handled through Native Access, and libraries must appear in its database before Kontakt 8 can load them.

### Why does my DAW not list Kontakt 8 after installation?
Most hosts cache the plugin list. Run the host's plugin rescan, confirm that `Kontakt 8.vst3` exists under `C:\Program Files\Common Files\VST3`, and check that the host's VST3 path includes that folder.

### How do I move libraries to a different drive?
Use the Native Access library relocation option to change the install path, then reopen Kontakt 8 so it rebuilds the browser database against the new location.

## Notes

Kontakt, Native Instruments, Komplete, and NKS are trademarks of Native Instruments GmbH. Windows, VST, and AAX are trademarks of their respective owners. This page is an independent reference and is not affiliated with Native Instruments.