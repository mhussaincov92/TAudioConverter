# Windows on ARM dependency inventory

**Status:** preliminary source audit  
**Audit basis:** repository source and `Release/Win32/components.txt` on `master`  
**Important:** a version in the manifest is not proof of the architecture of the corresponding executable or DLL. The manifest is under `Release/Win32`, but every binary's PE machine type and full dependency chain still need to be inspected.

## 1. Project/build structure

| Item | Finding | ARM64EC implication |
|---|---|---|
| `TAudioConverter.dproj` | `ProjectVersion=18.1`; project declares Win32 and Win64 configurations. | No ARM64EC target is currently declared. The exact original IDE/toolchain must be established before migration. |
| `TACProjectGroup.groupproj` | Group includes `TTagger.dproj`, `TAudioConverter.dproj`, `TArtworkExtractor.dproj`, and `renametool.dproj`. | All helper projects used by the shipped application need a build/package strategy. |
| `TArtworkExtractor.dproj` | Referenced by the group but absent from the tracked source tree at audit time. | Restore the project file or establish whether it is obsolete before claiming a reproducible full build. |
| Helper executables | Application invokes tagger, artwork and rename helpers. | Prefer ARM64EC helper executables for Delphi helpers; external non-Delphi tools can be ARM64 or x64-emulated. |
| Output directories | Project uses configuration/platform-specific output folders. | Keep ARM64EC output isolated from existing Win32/Win64 outputs. |

The value `ProjectVersion=18.1` is old project metadata; it should not be treated as the installed Delphi product version. Confirm the actual compiler and IDE using a known-good build environment.

## 2. Dependencies loaded inside the application

These are the high-risk dependencies because they run in the same process or are compiled into the Delphi application.

| Dependency | Evidence / recorded version | Loading model | Architecture status | Next action |
|---|---|---|---|---|
| MediaInfo | `MediaInfo.dll`, version `0.7.97` in the manifest; source dynamically loads it. | In-process DLL | Actual shipped DLL architecture not yet inspected. | Obtain a current supported ARM64EC/ARM64X-compatible DLL or prove x64 DLL loading and all transitive dependencies. Check API compatibility before upgrading. |
| BASS core | Wrapper/API units in `BassUnits` and player code. Exact DLL version not recorded in the manifest. | In-process DLL/API | Exact DLL/add-on versions and architectures unknown. | Inventory every DLL, version, licence and architecture. Check ARM64EC/ARM64X availability per add-on; do not assume the core DLL and all add-ons have identical support. |
| BASS add-ons | AAC, AC3, ALAC, APE, MPC, OFR, SPX, TTA, FLAC, Opus, WMA and WavPack wrapper units. | In-process DLL/API | Exact binary set unknown. | Build a per-add-on matrix and test load, playback and error handling. Retain only add-ons that can be licensed and supplied safely. |
| CDRip | `CDRip.dll`, version `1.22` in the manifest. | Runtime relationship needs confirmation; likely part of the CD-ripping path. | Unknown. | Trace its loader/caller and establish whether it is a user-mode DLL, driver component or unused legacy file. |
| AlphaControls | `sSkin*` and `ac*` units referenced by the application. Version/source not recorded in the manifest. | Delphi compile-time/VCL component and possibly package dependency. | Unknown. | Identify exact version, source/installer, licence, and ARM64EC package support. Confirm whether runtime BPLs are used. |
| JEDI JVCL | `Jv*` units referenced by the application. Version/source not recorded in the manifest. | Delphi compile-time/VCL component and possibly package dependency. | Unknown. | Identify exact version and rebuildability with the intended Delphi release. |
| Audio Components Suite (ACS) | `ACS_Classes`, `ACS_Wave`, `ACS_CDROM` dependencies found in source. | Delphi compile-time and audio/CD subsystem. | Unknown. | Identify exact source/version and whether optical-drive capture uses additional DLLs or drivers. |
| madExcept | `madExcept`, `madLinkDisAsm`, `madListHardware`, `madListProcesses`, `madListModules` units. | Delphi compile-time/runtime exception and diagnostic integration. | Unknown; third-party package is not included in the repository. | Confirm licence, source/package access and support for the intended Delphi/ARM64EC release. If unavailable, plan a replacement logging path rather than silently dropping diagnostics. |

**Rule:** an ARM64EC process can use compatible x64 DLLs under emulation, but not ordinary ARM64-only DLLs. ARM64X supports both x64 and ARM64 environments. Delphi runtime packages are a separate case: x64 BPLs cannot simply be reused by an ARM64EC Delphi application; rebuild required packages for ARM64EC.

## 3. External command-line tools

The versions below are recorded in `Release/Win32/components.txt`. The actual binary files were not present in the tracked source tree during the source audit, so their PE architecture, hashes, licences and redistributability remain to be verified.

| Tool | Recorded version | Role / boundary | ARM port action |
|---|---:|---|---|
| AACGain | 1.9.0 | External executable | Inspect binary; replace or retain verified x64 fallback. |
| FDKAAC | 0.6.3 | External executable | Check current source, build availability and licence obligations; inspect binary. |
| FFmpeg | 20170724-03a9e6f | External executable; ffmpeg and ffprobe are launched as child processes. | Replace the 2017 build with a maintained Windows ARM64 build where feasible; keep x64 fallback only after command regression tests. |
| FHGAACEnc | 20120624 | External executable | Very old; verify source, licence, architecture and continued need. |
| CUETools.FLACCL | 2.1.5 | External executable | Verify GPU/runtime requirements and ARM support; likely optional. |
| lossyWAV | 1.4.2 | External executable | Inspect binary and source/licence; test under emulation before deciding whether a native build is worthwhile. |
| MPCEnc | 1.30.0 | External executable | Verify architecture and whether format remains supported/needed. |
| MPCGain | 0.9.3 | External executable | Verify architecture and whether feature remains needed. |
| QAAC | 2.64 | External executable | Verify architecture, licensing and required Apple components; likely keep optional. |
| SoX | 14.4.2 | External executable | Replace with maintained compatible build if needed; regression-test filters and command syntax. |
| TTAEnc | 3.4.1 | External executable | Verify architecture, source and feature need. |
| WavPack | 5.1.0 | External executable | Prefer a current native ARM64 build if available; update encoder and gain tools together. |
| WVGain | 5.1.0 | External executable | Pair with the selected WavPack version and test metadata/gain behaviour. |
| WMAEncode | 0.2.9c | External executable | Verify architecture and Windows Media dependencies; likely optional. |
| DcaEnc | 2 | External executable | Verify architecture, licence and actual use. |
| FLAC | 1.3.2 | External executable | Prefer current native ARM64 build; test encoder, decoder and metadata tools as a coherent set. |
| LAME | 3.99.5 | External executable | Prefer a current native ARM64 build; test all emitted command variants. |
| MAC | 4.25 | External executable | Verify architecture and current redistribution terms. |
| OggEnc2 | 2.88 (libvorbis 1.3.5) | External executable | Prefer current compatible build; test options and metadata. |
| OpusEnc | 0.1.10-9-gbd65450 (libopus 1.2) | External executable | Replace with a maintained compatible build; test options and tagging. |
| TAKc | 2.3.0 | External executable | Verify source/redistribution and architecture; likely x64 fallback or optional feature. |
| VorbisGain | 0.37 (libvorbis 1.1.2) | External executable | Verify architecture and whether it can be updated alongside Ogg/Vorbis. |
| MP3Gain | 1.5.2 | External executable | Verify architecture and supported formats; keep optional if necessary. |
| MetaFlac | 1.3.2 | External executable | Keep version aligned with selected FLAC tools; test metadata changes. |
| TArtworkExtractor | 0.1.2 | Application companion executable | Build from its own Delphi project; resolve the missing project-file problem. |
| TTagger | 0.1.4 | Application companion executable | Build from source for ARM64EC and test all tag operations. |
| NewAC | Latest Git | Source/dependency marker; exact commit not pinned. | Pin an exact commit/release and record licence and architecture/build requirements. |

Other paths referenced by the application startup code, including `renametool.exe`, must be added to this manifest even if they are absent from `components.txt`.

## 4. Architecture policy by boundary

| Boundary | Acceptable first ARM strategy | Do not do |
|---|---|---|
| Delphi main application | ARM64EC build from a supported Delphi 64-bit IDE. | Do not edit platform identifiers by guesswork or overwrite Win32/Win64 settings. |
| Delphi runtime packages / VCL components | Rebuild as ARM64EC using compatible package source and compiler. | Do not copy x64 BPL files into the ARM64EC deployment. |
| In-process native DLLs | ARM64EC or ARM64X preferred; verified x64 DLLs may be a temporary emulated fallback. | Do not load ordinary ARM64-only or 32-bit DLLs into the ARM64EC process. |
| External command-line tools | Native ARM64 preferred; verified x64 child process as fallback on Windows 11 ARM. | Do not treat a folder name or manifest entry as proof of binary architecture. |
| Kernel drivers | Windows ARM64-native driver required. | Do not assume x64 emulation applies to kernel drivers. |
| Optional codec tools | Missing/unavailable tool should be reported clearly and not block application startup. | Do not make the entire application fail because an optional encoder is absent. |

## 5. First verification tasks

- [ ] Reproduce the current Win32 build and record exact Delphi/third-party package versions.
- [ ] Obtain the actual contents of the `Release/Win32` deployment and identify every PE architecture with a PE-header inspection tool.
- [ ] Record SHA-256 hashes and licence/redistribution terms for each binary.
- [ ] Search all project/source paths for `LoadLibrary`, external process launch, DLL imports and hard-coded executable paths; reconcile every result with this inventory.
- [ ] Confirm which tools are genuinely used, which are optional, and which can be retired.
- [ ] Trace the CD-ripping path through ACS and CDRip before deciding whether a driver is involved.
- [ ] Confirm Delphi 13.2 availability and package-source access before creating any ARM64EC project configuration.

## 6. Evidence and limitations

Source files inspected include:

- `TAudioConverter.dproj`
- `TACProjectGroup.groupproj`
- `TAudioConverter.dpr`
- `Forms/UnitMain.pas`
- `Player/Player.pas`
- `Units/MediaInfoDLL.pas`
- `BassUnits/*.pas`
- `Release/Win32/components.txt`

This is a preliminary dependency inventory, not a claim that every listed binary has been located or architecture-tested. The missing vendor packages and binaries must be obtained from the project's legitimate distribution/source locations before final decisions about rebuilding, replacement or redistribution.
