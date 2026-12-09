# RealTimeAudioLab ESQ

**V1.0.0 FINAL · GPL-3.0-only**

[![Release](https://img.shields.io/badge/Release-V1.0.0_FINAL-blue)](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/tag/V1.0.0) [![License](https://img.shields.io/badge/License-GPL--3.0-green)](LICENSE) ![Platform](https://img.shields.io/badge/Platform-ESP32--S3-orange) ![Polyphony](https://img.shields.io/badge/Polyphony-8_voices-blueviolet) ![Audio](https://img.shields.io/badge/Audio-44.1_kHz-blue) ![MIDI](https://img.shields.io/badge/MIDI-DIN_%2F_USB-orange) ![Startup](https://img.shields.io/badge/Startup-Hardware_confirmed-success)

[English](README.md) · [Deutsch](README_DE.md)

An independent eight-voice digital synthesizer with touch control, extensive modulation, wavetable morphing, stereo send effects and expanded SD sound management.

![ESQ – enclosure visualization with startup artwork](images/34_RTAL_ESQ_Enclosure.png)

*Fig. 34 — ESQ – enclosure visualization with startup artwork.*


## Downloads — V1.0.0 FINAL

| File | Contents |
| --- | --- |
| [**RTAL_ESQ_V1_0_0_FINAL.zip**](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_V1_0_0_FINAL.zip) | Complete Arduino source with hardware-confirmed startup artwork; not a flash binary. |
| [**RTAL_ESQ_SD_CARD_V1_0_0.zip**](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_SD_CARD_V1_0_0.zip) | SD layout, 128 in-house ESQ programs, optional examples and instructions. |

[**Official release and release notes**](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/tag/V1.0.0)

> [!IMPORTANT]
> Private ROM files are not included. Valid ROM B is required for extended library functions and dynamic wavetable morphing (SINGLE). The private `ORIGINAL.RLB` library is separate and needed only for ORIGINAL. Read the [SD-card guide](sdcard_content/README.md) before installation.

## Highlights and RealTimeAudioLab engineering

| Area | ESQ |
| --- | --- |
| Synthesis | 8 voices, 3 oscillators per voice, 4 envelopes and 3 LFOs |
| Sound design | USER waves, wavetable morphing, resonant filter, DCA/PAN |
| Effects | Chorus, flanger, phaser, delay, FDN and shimmer; parallel stereo sends |
| Performance | SINGLE, SPLIT, LAYER, MULTI; arpeggiator and clock sync |
| MIDI | DIN and USB Device, MIDI Learn, 9 CC pages, 185 parameter targets |
| Sound management | 128 in-house programs, search, favorites, UNIQUE and USER storage |
| Platform | Dual-core ESP32-S3, 480 × 272 touch, PSRAM, 44.1 kHz I²S |

Our engineering work covers platform integration, real-time architecture, touch GUI, effects, performance management, MIDI extensions, memory optimization and sound library development. The [DSP documentation](docs/DSP_Architecture_EN.md) details architecture and measurements. The V0.9C FIX1 reference benchmark completed 32/32 cases with no reported deadline misses; maximum 5,420 µs against a 5,804 µs block budget. The startup-artwork build was confirmed on hardware on 8 December 2026, without a new separate benchmark run.

## Acknowledgments and origin

Our special thanks go to **Joakim Eriksson**. His published synthesis engine and meticulous oscillator, modulation and filter modelling made this development possible. His work is the foundation; RealTimeAudioLab is responsible for platform integration, interface and extensions. [Source project](https://github.com/joakimeriksson/fm1-esq).

## Documentation

| Document | PDF | Markdown |
| --- | --- | --- |
| User manual EN | [PDF](docs/RTAL_ESQ_Manual_EN_V1_0_0.pdf) | [Markdown](docs/User_Guide_EN.md) |
| DSP EN | [PDF](docs/RTAL_ESQ_DSP_Architecture_EN_V1_0_0.pdf) | [Markdown](docs/DSP_Architecture_EN.md) |
| User manual DE | [PDF](docs/RTAL_ESQ_Manual_DE_V1_0_0.pdf) | [Markdown](docs/User_Guide_DE.md) |
| DSP DE | [PDF](docs/RTAL_ESQ_DSP_Architecture_DE_V1_0_0.pdf) | [Markdown](docs/DSP_Architecture_DE.md) |

[MIDI XLSX](docs/midi/RTAL_ESQ_MIDI_V1_0_0.xlsx) · [MIDI PDF](docs/midi/RTAL_ESQ_MIDI_V1_0_0.pdf) · [MIDI CSV](docs/midi/MIDI_IMPLEMENTATION_CHART.csv) · [Firmware](firmware/README.md) · [SD](sdcard_content/README.md) · [Hardware](schematic/README.md#english) · [Release Notes](RELEASE_NOTES.md) · [Validation](docs/validation/README.md)

## Contents

- [01 | Overview and first steps](#01--overview-and-first-steps)
- [02 | Platform, installation and updates](#02--platform-installation-and-updates)
- [03 | Connections and safety](#03--connections-and-safety)
- [04 | Navigation and sound design](#04--navigation-and-sound-design)
- [05 | Modulation, waves and morphing](#05--modulation-waves-and-morphing)
- [06 | Stereo effects and gain structure](#06--stereo-effects-and-gain-structure)
- [07 | Arpeggiator, clock and performances](#07--arpeggiator-clock-and-performances)
- [08 | Presets, libraries and backup](#08--presets-libraries-and-backup)
- [09 | MIDI control and SysEx](#09--midi-control-and-sysex)
- [10 | Troubleshooting and release operation](#10--troubleshooting-and-release-operation)
- [11 | Development and validation](#11--development-and-validation)

## 01 | Overview and first steps

RTAL ESQ is an eight-voice digital synthesizer with three oscillators per voice, extensive modulation, wavetable morphing, stereo send effects, performance modes and SD-based sound management. Its touch interface is designed for direct instrument control.

### Quick start

Back up the SD card and existing USER data. Connect the appropriate audio and MIDI inputs and outputs. On MAIN check the ROM mode and SINGLE. Load F032 as a reference sound, play on MIDI channel 1, and begin with a low monitoring level. 8 NOTE TEST generates an internal test; PANIC stops active notes.

![MAIN – primary navigation](images/32_RTAL_ESQ_MAIN.png)

*Fig. 32 — MAIN – primary navigation.*

![MAIN – operating status](images/11_RTAL_ESQ_Main.png)

*Fig. 11 — MAIN – operating status.*

### Sound sources

FACTORY F000–F039 and USER U000–U127 can be addressed directly. R000–R127 are the in-house sound library. A separately prepared private library can provide up to 4,498 compatible programs. ROM A offers 32 native waves; ROM B 75 native waves and up to 99 with extensions. The extended library requires valid ROM B and SINGLE.

### Reading this manual

The supplied photos show the development build immediately before V1.0.0. Visible version numbers and example parameter values are not final defaults. Controls may be restricted according to mode and selection.

### Startup artwork and enclosure

The approved “RealTimeAudioLab 2026 ESQ” artwork is embedded as a 480 × 272 RGB565 image (261,120 bytes). It is drawn after LCD initialization and before enabling the backlight; no extra full-screen buffer or SD file is required. The transition to the GUI introduces no artificial delay. The enclosure image is a visualization, not evidence of physical testing.
![ESQ – embedded startup artwork](images/33_RTAL_ESQ_Startbild.png)

*Fig. 33 — ESQ – embedded startup artwork.*


### Acceptance

The firmware is based on V0.9C FIX1 tested on hardware on 8 December 2026. V1.0.0 updates the version identifiers and embeds the selected startup artwork; DSP, storage and MIDI algorithms remain unchanged. RTAL confirmed the final startup-artwork build on hardware on 8 December 2026. FIX1 confirms USB name descriptors and CDC diagnostics; Windows naming, bidirectional USB MIDI, physical SysEx round-trip and a complete muted live audit are not yet independently demonstrated. No guarantee is made for arbitrary workloads.

## 02 | Platform, installation and updates

The firmware is an Arduino source project, not a precompiled flash binary. Use the configuration below, which reflects the tested target platform.

### Installation

Install Arduino IDE 2.3.10 and ESP32 core 3.3.11. Use LVGL 8.4.0, Arduino_GFX 1.6.7 and TAMC_GT911 1.0.2. Open the inner sketch folder bearing the same name as its .ino file. Preserve SD and NVS data; do not select a full flash erase for normal updates.

### USB startup

USB Mode = USB-OTG (TinyUSB). Set USB CDC On Boot, MSC On Boot and DFU On Boot to Disabled. The firmware registers CDC and MIDI before USB.begin(). A compile guard rejects incompatible settings. Core Debug Level = None. The COM port may change after upload; if necessary, hold BOOT, briefly press RESET, release BOOT, provided the board has these buttons.

### SD card

Extract the [SD-card ZIP](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_SD_CARD_V1_0_0.zip) and copy only `RTAL_ESQ/` to the card root; preserve existing files. Provide legally obtained ROM files separately; `ORIGINAL.RLB` is optional for the ORIGINAL library. See the [SD-card guide](sdcard_content/README.md). The complete library must validate before it is published as a ready cache.

| Setting | Value |
| --- | --- |
| Board | ESP32S3 Dev Module / JC4827W543 |
| CPU / flash / PSRAM | 240 MHz / 4 MB / OPI 8 MB |
| Partition | Huge APP |
| Audio | 44,100 Hz, 256 frames, 32-bit stereo I2S |
| USB | OTG; all automatic USB boot classes off |

## 03 | Connections and safety

Pin assignments are taken from the firmware source, not a newly created schematic. Disconnect power before wiring. Observe 3.3 V logic levels; DIN MIDI requires appropriate receive and transmit circuitry.

### Audio

Connect BCLK, LRCK and DOUT, common ground and appropriate DAC power. This firmware does not output MCLK. Stereo I2S uses Philips format and 32 bits per channel. Do not confuse a line-level output with a speaker output.

### Display and SD

GPIO5 provides deterministic display reset. The code assumes an existing 10 kΩ pull-up to 3.3 V, 1 µF to ground and an optional 220 Ω link to the reset node. Do not modify the hardware without checking its revision. See the [hardware documentation](schematic/README.md#english).

### Deterministic display reset

The supplied platform note describes removing R25 and connecting GPIO5 through 220 Ω to RSTI (R10/C35); retain 10 kΩ and 1 µF. Firmware pulls GPIO5 LOW in open-drain mode for 50 ms, releases it and waits 150 ms. R20–R23 removal is an independent expansion option, not necessary for display reset. Verify board revision and connections before applying power. Original references are in `schematic/`.

### USB and DIN

USB is a device, not a host. USB MIDI and the diagnostic port share one USB connection. DIN MIDI operates at 31,250 baud. The hardware CDC/JTAG build is a DIN-only alternative.

| Function | GPIO |
| --- | --- |
| I2S BCLK / LRCK / DOUT | 16 / 15 / 7 |
| DIN MIDI RX / TX | 17 / 18 |
| QSPI CS / SCK / D0–D3 | 45 / 47 / 21, 48, 40, 39 |
| Backlight / display reset | 1 / 5 |
| Touch SDA / SCL / INT / RES | 8 / 4 / 3 / 38 |
| SD SCK / MISO / MOSI / CS | 12 / 13 / 11 / 10 |

## 04 | Navigation and sound design

The main navigation offers MAIN, OSC, DCA, FILTER, ENV, LFO and MODES. Arrows step through subpages. MAIN opens PRESETS, GLOBAL, PERFORMANCE, FX, ARP, WT and LIBRARY. The status area displays selection, MIDI page and operating state.

### OSC 1–3

COARSE sets semitone tuning, FINE fine tuning, and WAVE selects a wave ID. Two pitch modulation inputs per oscillator provide source and signed depth. The waveform preview and ROM information provide orientation. Start with one oscillator and add intervals or detuning as required.

OSC 1 is a useful starting point: choose WAVE, set COARSE/FINE, and initially disable the two pitch modulation routes.

![OSC 1 – wave and pitch](images/31_RTAL_ESQ_OSC_1.png)

*Fig. 31 — OSC 1 – wave and pitch.*

OSC 2 adds a second waveform, interval or subtle detuning. HARD SYNC and AM change the interaction between the two oscillators.

![OSC 2 – wave and pitch](images/30_RTAL_ESQ_OSC_2.png)

*Fig. 30 — OSC 2 – wave and pitch.*

OSC 3 can add another harmonic component; its DCA level determines its contribution to the mix.

![OSC 3 – wave and pitch](images/29_RTAL_ESQ_OSC_3.png)

*Fig. 29 — OSC 3 – wave and pitch.*

### DCA 1–4 and PAN

DCA 1–3 control level, OUTPUT and two amplitude modulation inputs per oscillator. DCA 4 controls final envelope influence; PAN and PAN MOD distribute the signal across stereo. For an isolated test, turn off the other oscillators and increase level gradually.

The DCA pages provide independent amplitude modulation. A bipolar modulation value can raise or lower the base level while the available level limits remain active.

![DCA 1 – level and modulation](images/28_RTAL_ESQ_DCA_1.png)

*Fig. 28 — DCA 1 – level and modulation.*

![DCA 2 – level and modulation](images/27_RTAL_ESQ_DCA_2.png)

*Fig. 27 — DCA 2 – level and modulation.*

![DCA 3 – level and modulation](images/26_RTAL_ESQ_DCA_3.png)

*Fig. 26 — DCA 3 – level and modulation.*

![DCA 4 – output level and pan](images/25_RTAL_ESQ_DCA_4_Pan.png)

*Fig. 25 — DCA 4 – output level and pan.*

### FILTER

CUTOFF, RESONANCE and KEY TRACK shape the sound. Two modulation sources and bipolar depths create dynamic filter movement. Allow headroom at high resonance and oscillator levels.

![FILTER – cutoff and modulation](images/24_RTAL_ESQ_Filter.png)

*Fig. 24 — FILTER – cutoff and modulation.*

### ENV 1–4

Each envelope provides three levels and four times. Its second subpage offers velocity and key influences, VEL EXP and REL 2. ENV4 is particularly important for final amplitude. The graph illustrates parameter shape, not a measured time axis.

ENV 1: set the three levels and four times, then choose ENV 1 at the destination parameter. The curve alone does not affect the sound until a destination is assigned.

![ENV 1 – levels and times](images/23_RTAL_ESQ_ENV_1_Level_Time.png)

*Fig. 23 — ENV 1 – levels and times.*

![ENV 1 – velocity and keyboard](images/22_RTAL_ESQ_ENV_1_Velocity_Key.png)

*Fig. 22 — ENV 1 – velocity and keyboard.*

ENV 2 can provide a second independent contour for a filter or oscillator. The velocity page controls how it responds to playing intensity.

![ENV 2 – levels and times](images/21_RTAL_ESQ_ENV_2_Level_Time.png)

*Fig. 21 — ENV 2 – levels and times.*

![ENV 2 – velocity and keyboard](images/20_RTAL_ESQ_ENV_2_Velocity_Key.png)

*Fig. 20 — ENV 2 – velocity and keyboard.*

ENV 3 can produce a level or pitch contour with different timing. KEY TIME modifies the timing response across the keyboard.

![ENV 3 – levels and times](images/19_RTAL_ESQ_ENV_3_Level_Time.png)

*Fig. 19 — ENV 3 – levels and times.*

![ENV 3 – velocity and keyboard](images/18_RTAL_ESQ_ENV_3_Velocity_Key.png)

*Fig. 18 — ENV 3 – velocity and keyboard.*

ENV 4 is especially important to final amplitude shaping. Sustain and release determine the held sound and decay after key release; long releases occupy voices until their envelopes finish.

![ENV 4 – levels and times](images/17_RTAL_ESQ_ENV_4_Level_Time.png)

*Fig. 17 — ENV 4 – levels and times.*

![ENV 4 – velocity and keyboard](images/16_RTAL_ESQ_ENV_4_Velocity_Key.png)

*Fig. 16 — ENV 4 – velocity and keyboard.*

## 05 | Modulation, waves and morphing

Three LFOs, four envelopes, keyboard, velocity and MIDI sources form an extensive synthesis system. Most sound parameters are discrete and stored in the original program layout.

### LFO and MODES

LFO 1–3 provide FREQUENCY, WAVE, LEVEL 1/2, DELAY, LEVEL MOD, RESET and HUMAN. MODES includes HARD SYNC, AM, MONO, GLIDE, VOICE REUSE, ENV RESET, OSC RESET and ENV CYCLE. HARD SYNC resets oscillator 2 from oscillator 1; AM uses its signal for amplitude modulation.

LFO 1 can be used for vibrato: assign it to pitch with a low depth and a slow frequency.

![LFO 1 – frequency and modulation](images/15_RTAL_ESQ_LFO_1.png)

*Fig. 15 — LFO 1 – frequency and modulation.*

LFO 2 can use an independent rate, waveform or delay, for example to move the filter.

![LFO 2 – frequency and modulation](images/14_RTAL_ESQ_LFO_2.png)

*Fig. 14 — LFO 2 – frequency and modulation.*

LFO 3 can modulate PAN or a DCA, for example. The three LFOs are not hard-wired effects; their destinations follow the modulation routing.

![LFO 3 – frequency and modulation](images/13_RTAL_ESQ_LFO_3.png)

*Fig. 13 — LFO 3 – frequency and modulation.*

![MODES – synthesis and voice options](images/12_RTAL_ESQ_Modes.png)

*Fig. 12 — MODES – synthesis and voice options.*

### USER waves

ROM B extends native waves: IDs 75–82 are internal additions, 83–98 correspond to W00–W15. Missing USER files are not automatically replaced by other waves. Convert a single-cycle PCM16 mono WAV (32–8192 samples) to RTW on a computer. Copy it, restart and select it through OSC WAVE.

### WT – wavetable morph

Open WT, select OSC, STATIC/WAVETABLE and TABLE 0–7, position 0–127, MOD SOURCE and DEPTH −63…+63. Four internal and up to four USER tables are available. Each USER table contains 2–16 source cycles; the firmware prepares 128 positions in PSRAM. Dynamic morphing is restricted to ROM B/SINGLE.

![WT – wavetable morphing](images/04_RTAL_ESQ_Wavetable_Morph.png)

*Fig. 04 — WT – wavetable morphing.*

### Example

Load R064 PULSMO with OSC1 morphing active. Slowly change POSITION, then assign a modulation source and a moderate positive depth. To retain edits, COPY USER and SAVE AS to a backed-up USER slot.

**Practice:** Establish the dry sound without effects. Assign one modulation source, raise its depth, and return it to zero. Add more sources only after identifying the contribution of the first.

## 06 | Stereo effects and gain structure

The effects operate in parallel after the voice mix. EFX SEND controls excitation of an effect; the original dry bus is not attenuated through a dry/wet crossfade. FX settings are global.

### MOD FX

ALGO selects chorus, flanger or phaser, with four or six phaser stages. RATE, DEPTH, BASE/CENTER, FEEDBACK, WIDTH and EFX SEND control the modulation effect. Start with low feedback.

ALGO selects modulation and reverb algorithms; the detail pages control the currently active parameters.

![FX – algorithm selection](images/06_RTAL_ESQ_FX_Algorithms.png)

*Fig. 06 — FX – algorithm selection.*

![FX – chorus](images/09_RTAL_ESQ_FX_Chorus.png)

*Fig. 09 — FX – chorus.*

### DELAY

Stereo or ping-pong; TIME, FEEDBACK, DAMPING, WIDTH and EFX SEND. DELAY SYNC follows the selected clock division, with fallback logic when external clock is unavailable. Very long sync times are limited by the delay buffer.

![FX – stereo delay](images/08_RTAL_ESQ_FX_Delay.png)

*Fig. 08 — FX – stereo delay.*

### REVERB

FDN or shimmer +12, +7, −12 and dual +12/+7. SIZE, DECAY, DAMPING, PRE DELAY, DIFFUSION, MODULATION, WIDTH and EFX SEND; SHIMMER FB on ALGO. Long tails and strong feedback with eight voices create demanding DSP workloads.

![FX – FDN reverb](images/07_RTAL_ESQ_FX_FDN_Reverb.png)

*Fig. 07 — FX – FDN reverb.*

### Headroom

On MAIN select 0/−1/−3/−6 dB headroom as appropriate. Multiple sends and high levels can increase the sum beyond the dry bus. BYPASS differs from SEND=0: a zero send stops excitation but existing tails can decay. If audible clipping occurs, adjust levels, sends or headroom first.

**Practice:** With held chords, enable one send at a time. Reduce HEADROOM for excessive peaks; if processing load becomes excessive, reduce shimmer/feedback and other effects first.

## 07 | Arpeggiator, clock and performances

Eight voices are a shared resource. Performance modes do not increase physical polyphony. Global FX act on the mixed output.

### ARP

ARP ON, clock source INT/DIN/USB, patterns UP/DOWN/UP-DOWN/PLAYED/RANDOM, seven divisions, 1–4 octaves, GATE 10–100%, SWING 50–75%, HOLD and internal tempo 40–300 BPM. CLOCK OUT OFF/DIN/USB/BOTH; internal clock transmits F8, FA, FC. External clock receives F8, FA, FB, FC. ARP operates in SINGLE.

![ARP – clock and delay sync](images/05_RTAL_ESQ_ARP_Clock_Delay_Sync.png)

*Fig. 05 — ARP – clock and delay sync.*

### Tempo-sync delay

Enable DELAY SYNC on the ARP/DELAY page, choose DIV. Ten divisions include dotted values and triplets. Provide stable MIDI clock or set INT BPM. START/STOP control transport; explore new chords and HOLD as needed.

### Performance

SINGLE plays one program. SPLIT distributes two parts around a split point. LAYER plays two parts together; eight total voices typically allow four held keys. MULTI supports up to eight parts with channel, level, transposition and key range. Assign FACTORY/USER programs; COPY USER first for library sounds.

![PERFORMANCE – parts](images/10_RTAL_ESQ_Performance_Parts.png)

*Fig. 10 — PERFORMANCE – parts.*

### Storage

Choose performance slot P000–P127, edit parts and SAVE. LOAD restores saved parts and global extensions. Unsaved edits are not guaranteed to survive restart. A/B storage protects against a damaged newer generation.

## 08 | Presets, libraries and backup

FACTORY and both library sources are read-only. USER and performances are editable workspaces. All addresses are zero-based.

### PRESETS

BANK selects FACTORY/USER, SLOT −/+ selects the destination. LOAD recalls; SAVE AS stores the active program with FXE in USER. NAME sets the six-character name. Observe confirmation for occupied destinations. The firmware stores the last stable selection in NVS after an idle period.

![PRESETS / SysEx – import and export](images/03_RTAL_ESQ_Preset_SysEx.png)

*Fig. 03 — PRESETS / SysEx – import and export.*

### LIBRARY

Select ORIGINAL/RTAL; navigate BANK and PREV/NEXT. ADV provides search (up to six characters), category, alphabetical or original order, UNIQUE, favorites and QUICK LOAD. Categories are name-based, not acoustic classification. UNIQUE compares all 102 base bytes including the name. Favorites are separate per library. Wait for index construction without held notes.

![RTAL Sound Library – browser and search](images/02_RTAL_ESQ_RTAL_Sound_Library.png)

*Fig. 02 — RTAL Sound Library – browser and search.*

### COPY USER

Copy the active library program to a free USER slot, then load that slot. R programs retain FXE/morphing when copied. MAIN arrows follow original address order rather than the current filtered search results.

### Cache and backup

Both libraries are validated and cached in PSRAM at startup. Replace library files only with power off, or through an intentional cache reload in diagnostic mode. Back up PRESETS, PERFORM, WAVES, WAVETABLES and LIBRARY including favorites. A corrupt active generation is replaced by the other valid generation when possible.

## 09 | MIDI control and SysEx

DIN and USB MIDI Device use the same musical implementation. Default channel 1, pitch-bend range two semitones. MULTI uses part channels. MIDI values are raw 0–127; controllers may show one-based program numbers.

### CC15 and CC32

CC15=0–8 selects MIDI pages exactly. 9–11 no action; 12 toggles B2 ORIGINAL/RTAL once on entering that value per port; 0–11 re-arm the toggle; 13–127 ignored. CC32 remains Bank Select. B2 target is global, bank latches are port-specific.

### MIDI Learn

Open GLOBAL, select TARGET, activate LEARN and move a non-reserved CC. An existing assignment can be replaced. Use CLEAR PAGE / RESET DEFAULT CC intentionally; mappings are stored. Nine pages have independent maps. Page 0 CC22/26 use input range 4–105; other defaults 0–127.

![GLOBAL / MIDI Learn](images/01_RTAL_ESQ_Global_MIDI_Learn.png)

*Fig. 01 — GLOBAL / MIDI Learn.*

### SysEx

OUT 1 SD writes OUT_SINGLE.SYX (210 B); OUT 40 SD from FACTORY slot 0 writes OUT_BANK.SYX (8,166 B). Existing exports are not overwritten. Put the import file at SYSEX/IMPORT.SYX, READ SD loads the inbox, IMPORT writes starting at the selected USER slot; a 40-program bank requires start slot 0–88. Back up before import. DIN/USB dumps are also supported.

### Limits

SysEx contains base programs only, not FXE, morphing, performance or USER-wave extensions. Incompatible waves or morphing are rejected on export. Copy SD files for complete backups. The separate MIDI reference lists all 185 targets, standard messages and 119 page assignments.

| CC32 | Program Change |
| --- | --- |
| 0 | FACTORY 0–39 |
| 1 | USER 0–127, occupied |
| 2 | B2: ORIGINAL 0–39 / RTAL 0–127 |
| 3–114 | L001–L112, occupied slot 0–39 |
| 115–127 | ignored |

## 10 | Troubleshooting and release operation

Release firmware boots with application serial output and detailed profiling disabled. Audio safety mechanisms remain active. CDC remains available for explicitly enabled diagnostics independent of MIDI.

### Common problems

No sound: check ROM mode, audio wiring, channel, MAIN/PANIC and level. FX NO RAM: retrieve boot memory diagnostics; do not bypass the safety floor. No library: check SD path, ROM B, SINGLE and file integrity. No USB MIDI: check OTG mode and disabled boot classes. Never overwrite private ROM files during a firmware update.

### Enable diagnostics deliberately

In the monitor use 115200 baud and LF or CR/LF: SERIAL ON, PROFILE STATUS, BOOT RAM STATUS, AUDIT STATUS. PROFILE DEVELOPMENT enables detailed timings; PROFILE RELEASE disables them. SERIAL OFF stops application output. Restart restores build defaults. Bootloader or external core messages are independent.

### Stability check

For a live audit: PROFILE RELEASE, AUDIT START, SERIAL OFF, play for 30–60 s, without restarting send SERIAL ON, AUDIT STOP, AUDIT STATUS. Error counters must continue working. Unmeasured detail values are zero in release mode, not actual DSP execution times.

### Credits and license

Special thanks and sincere appreciation go to Joakim Eriksson. His published work provides the central synthesis engine and made this development possible. His careful modelling of digital oscillators, modulation and filtering, and his decision to share the C source deserve explicit recognition. RTAL ESQ builds on that foundation with a new platform, interface and musical extensions. The port does not replace the original authorship. Source project: https://github.com/joakimeriksson/fm1-esq. License: GNU General Public License, version 3.0 (GPL-3.0-only). The full unmodified license and retained provenance and legal notices are included. Historical identifiers in those notices, the source URL and technical paths are not release branding. Third-party ROM and private program data are not included in the public distribution.

## 11 | Development and validation

The final source reflects incremental development and measurement rather than a single port. Functional changes, regression testing and hardware testing were separated.

### V0.1–V0.5

Port, touch board, I2S and task architecture; ROM integration; preset/SysEx manager; 30 default CCs and MIDI Learn; SINGLE/SPLIT/LAYER/MULTI and performance storage.

### V0.6–V0.8

Stereo send FX and efficient memory/bus architecture; chorus/flanger/phaser/delay/FDN/shimmer; ARP with clock and sync delay; USER waves, morphing, gain converter, nine MIDI pages and exact controller matrix.

### V0.9

Original library, live PC and last recall; search index, favorites, UNIQUE and in-house sound library; PSRAM caches and GUI/SRAM efficiency; release profiling, RAM recovery and controlled USB startup. Measurements showed sub-ms mean cache read times and 32/32 benchmarks in FIX1. A late FX reservation problem was resolved by early reservation and PSRAM bank management.

### Validation strategy

Host regression compared 128 in-house sounds in both profiles sample-exactly (7,864,320 stereo frames per comparison and USB configuration), library records, MIDI matrix, A/B storage and USB mocks. Hardware tests prove only the scope actually executed. V1.0.0 adopts the tested code with new version identifiers and embedded startup artwork, without new DSP features.


[LICENSE](LICENSE) · [Legal notices inside firmware ZIP](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_V1_0_0_FINAL.zip) (`legal/`)
