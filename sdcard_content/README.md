# RTAL ESQ V1.0.0 — SD Card

[English](README.md) · [Deutsch](README_DE.md) · [ESQ](../README.md)

**[Download the SD-card ZIP](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_SD_CARD_V1_0_0.zip)** — The paths below refer to the extracted release ZIP. This repository folder contains only the guides and sound catalog.

## Installation

1. Back up the entire existing card.
2. Power off. Open the card on a computer. Use a compatible FAT-formatted card.
3. Copy only `RTAL_ESQ/` to the card root, not the outer package folder. Preserve existing USER, performance and favorite files.
4. Add lawfully acquired private ROM and library files separately.
5. Insert card, reboot, select ROM B/SINGLE and check LIBRARY → RTAL.

The public distribution contains 128 in-house programs, no private ROM or original patches. Optional waves and tables are deliberately kept outside the active card folder to avoid overwriting USER slots.

## File structure

| Path relative to `/RTAL_ESQ/` | Contents |
| --- | --- |
| `ROM/SQ80/2202.bin … 2205.bin` | 4 × 65,536 B; separately supplied, not distributed |
| `LIBRARY/ORIGINAL.RLB` | private indexed library; not distributed |
| `LIBRARY/RTAL.RSL` | 128 in-house programs; included (21,008 B) |
| `LIBRARY/*FAV*.RLF` | separate A/B favorites; generated |
| `PRESETS/USER_FXE_A.RTB / USER_FXE_B.RTB` | USER A/B storage; generated |
| `PERFORM/Pnnn_FXE_A.RTP / Pnnn_FXE_B.RTP` | performance A/B storage; generated |
| `WAVES/W00.RTW … W15.RTW` | optional user waves, 4,108 B each |
| `WAVETABLES/T00.RTM … T03.RTM` | optional morph tables, 2–16 frames |
| `SYSEX/IMPORT.SYX` | single 210 B or bank 8,166 B; user-provided |
| `SYSEX/OUT_SINGLE.SYX / OUT_BANK.SYX` | exports; existing files not overwritten |

## ROM CRC32

| File | Bytes | CRC32 |
| --- | ---: | --- |
| 2202.bin | 65536 | DFFD538C |
| 2203.bin | 65536 | 9BE8CCEB |
| 2204.bin | 65536 | 4937C6F7 |
| 2205.bin | 65536 | 0F917D40 |

Historical technical paths must be retained exactly. Do not rename ROM files. No further OS files are required. Extended library features are restricted without valid ROM B.

## Sound library

| Slots | Category |
| --- | --- |
| R000–R015 | Analog Bass |
| R016–R031 | Leads |
| R032–R047 | Pads & Strings |
| R048–R063 | Digital Keys |
| R064–R079 | Wavetable Morph |
| R080–R095 | Atmospheres & Shimmer |
| R096–R111 | Arpeggiator & Sequences |
| R112–R127 | Experimental & FX |

[Sound catalog](Sound_Catalog.csv). R064 PULSMO: OSC1 morphing. COPY USER preserves FXE.

## Waves and tables

Optional `W00.RTW`–`W03.RTW` and `T00.RTM`–`T01.RTM` are under `optional_examples/`. Copy only selected files into active folders after backing up. WAV examples are source data, not directly playable USER waves. PC converters in firmware/tools:

```bash
python wave_import.py cycle.wav W04.RTW
python morph_import.py T02.RTM frame1.wav frame2.wav
```

Input: uncompressed PCM16 mono WAV, exactly one cycle, 32–8192 samples. RTM accepts 2–16 frames. Converters do not overwrite existing files unless `--overwrite` is passed. Restart after changes. ORIGINAL.RLB may be generated from an existing compatible private archive using `library_prepare.py`; consult `--help`.

## Backup, SysEx and recovery

Both libraries are validated and cached in PSRAM at startup. Replace library files only with power off, or through an intentional cache reload in diagnostic mode. Back up PRESETS, PERFORM, WAVES, WAVETABLES and LIBRARY including favorites. A corrupt active generation is replaced by the other valid generation when possible. OUT 1 SD writes OUT_SINGLE.SYX (210 B); OUT 40 SD from FACTORY slot 0 writes OUT_BANK.SYX (8,166 B). Existing exports are not overwritten. Put the import file at SYSEX/IMPORT.SYX, READ SD loads the inbox, IMPORT writes starting at the selected USER slot; a 40-program bank requires start slot 0–88. Back up before import. DIN/USB dumps are also supported. SysEx contains base programs only, not FXE, morphing, performance or USER-wave extensions. Incompatible waves or morphing are rejected on export. Copy SD files for complete backups. The separate MIDI reference lists all 185 targets, standard messages and 119 page assignments.

Cache snapshots are refreshed only after restart or deliberate `LIB CACHE RELOAD`. Never manually edit favorite or USER/performance bank files. Restore original backup on CRC failure. The validated 128-record RSL is included. No pre-filled USER slots; existing user data are not replaced.

License: GNU General Public License, version 3.0 (GPL-3.0-only). The [license](../LICENSE) and retained provenance notices are available in the repository and firmware ZIP respectively. Historical identifiers in those notices, the source URL and technical paths are not release branding. Third-party ROM and private program data are not included in the public distribution.
