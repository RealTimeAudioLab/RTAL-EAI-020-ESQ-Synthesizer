# RTAL ESQ V1.0.0 FINAL — Firmware (source)

[English](README.md) · [Deutsch](README_DE.md) · [ESQ](../README.md)

The complete source, including `assets/`, `legal/`, `tests/`, `tools/` and `validation/`, is distributed in the firmware release ZIP below. Repository READMEs provide online guidance.

The firmware is based on V0.9C FIX1 tested on hardware on 8 December 2026. V1.0.0 changes version identifiers and adds the selected splash artwork; DSP, storage and MIDI algorithms remain unchanged. RTAL confirmed the final startup-artwork build on hardware on 8 December 2026. FIX1 confirms USB name descriptors and CDC diagnostics; Windows naming, bidirectional USB MIDI, physical SysEx round-trip and a complete muted live audit are not yet independently demonstrated. No guarantee is made for arbitrary workloads.

## Release downloads — V1.0.0 FINAL

Download the official hardware-confirmed firmware source package and the corresponding SD-card content directly from GitHub Releases:

| Download | Description |
| --- | --- |
| [**RTAL_ESQ_V1_0_0_FINAL.zip**](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_V1_0_0_FINAL.zip) | Complete Arduino firmware source package with integrated ESQ startup artwork. |
| [**RTAL_ESQ_SD_CARD_V1_0_0.zip**](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_SD_CARD_V1_0_0.zip) | SD-card directory structure, ESQ sound library and installation instructions. |

[**View the official V1.0.0 release and release notes**](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/tag/V1.0.0)

### Quick installation

1. Download and extract the firmware ZIP. Open the included `.ino` file in Arduino IDE and follow the build settings below.
2. Download and extract the SD-card ZIP. Copy the `RTAL_ESQ` folder to the root of your microSD card, preserving existing user data.
3. Provide legally obtained ROM files separately for ROM B; the private ORIGINAL library is optional and not included. See the [SD-card guide](../sdcard_content/README.md).

The firmware ZIP contains source code, not a precompiled flash binary.

## System architecture

The real-time architecture separates audio processing from non-time-critical functions. Joakim Eriksson’s published engine forms the foundation; the RTAL work integrates and extends it for the ESP32-S3 platform.

### Audio core 1

The audio task processes MIDI/UI commands at block boundaries, renders voices, resamples, processes effects and converts output. 256 stereo frames at 44,100 Hz give 256 / 44,100 s = 5.80499 ms. Diagnostics use 5,804 µs as the budget. I2S DMA is separate; write_peak_us must not be added as another render peak.

### Core 0

GUI/MIDI tasks, touch, SD and library operations. Queues and snapshots transfer information across tasks. Audio owns synthesis state. PSRAM holds larger library and bank objects; there are no SD file operations in the sample path.

### Signal flow

MIDI/touch → block commands → voice allocation → three oscillators → DCA/modulation → resonant filter → output DCA/pan → stereo mix → resampling → parallel sends → master/headroom/clipping → I2S. Control data are adopted at defined points, not through uncontrolled GUI access to audio voices.

### Protection

Early RAM reservation, CRC-validated SD files, audio deadline detection, I2S and queue counters, and prioritised display bus use. Safety counters remain enabled in release mode. Detailed stage timers are optional.

## Platform, installation and updates

The firmware is an Arduino source project, not a precompiled flash binary. Use the configuration below, which reflects the tested target platform.

### Installation

Install Arduino IDE 2.3.10 and ESP32 core 3.3.11. Use LVGL 8.4.0, Arduino_GFX 1.6.7 and TAMC_GT911 1.0.2. Open the inner sketch folder bearing the same name as its .ino file. Preserve SD and NVS data; do not select a full flash erase for normal updates.

### Startup artwork

The embedded 480 × 272 RGB565 image reads “RealTimeAudioLab 2026 ESQ” without a firmware version number. It is drawn after LCD initialization, before the backlight is enabled, and stays visible until LVGL starts refreshing the normal UI. It requires 261,120 bytes of image data in flash, no additional full-screen SRAM/PSRAM buffer, no SD file and no artificial boot delay. The original artwork is in `assets/RTAL_ESQ_Startbild.png`. The startup-artwork build was confirmed on hardware on 8 December 2026; no separate flash-usage measurement was supplied.

### USB startup

USB Mode = USB-OTG (TinyUSB). Set USB CDC On Boot, MSC On Boot and DFU On Boot to Disabled. The firmware registers CDC and MIDI before USB.begin(). A compile guard rejects incompatible settings. Core Debug Level = None. The COM port may change after upload; if necessary, hold BOOT, briefly press RESET, release BOOT, provided the board has these buttons.

### SD card

Extract the [SD-card ZIP](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_SD_CARD_V1_0_0.zip) and copy only `RTAL_ESQ/` to the card root; preserve existing files. Provide legally obtained ROM files separately; `ORIGINAL.RLB` is optional for the ORIGINAL library. See the [SD-card guide](../sdcard_content/README.md). The complete library must validate before it is published as a ready cache.

| Setting | Value |
| --- | --- |
| Board | ESP32S3 Dev Module / JC4827W543 |
| CPU / flash / PSRAM | 240 MHz / 4 MB / OPI 8 MB |
| Partition | Huge APP |
| Audio | 44,100 Hz, 256 frames, 32-bit stereo I2S |
| USB | OTG; all automatic USB boot classes off |

## Connections and safety

Pin assignments are taken from the firmware source, not a newly created schematic. Disconnect power before wiring. Observe 3.3 V logic levels; DIN MIDI requires appropriate receive and transmit circuitry.

### Audio

Connect BCLK, LRCK and DOUT, common ground and appropriate DAC power. This firmware does not output MCLK. Stereo I2S uses Philips format and 32 bits per channel. Do not confuse a line-level output with a speaker output.

### Display and SD

GPIO5 provides deterministic display reset. The code assumes an existing 10 kΩ pull-up to 3.3 V, 1 µF to ground and an optional 220 Ω link to the reset node. Do not modify the hardware without checking its revision. See `schematic/` in the repository for the supplied hardware references.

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

## Memory, persistence and library

The release architecture prioritises deterministic audio resources. Large data objects move to PSRAM deliberately, rather than the fast FX buffers.

### Early reservation

FX and benchmark engine are reserved after ROM/waves/morph/banks, before further queue/GUI/I2S setup. Final check after cache build: at least 57,344 B internal heap before task creation. Missing allocations are retried; under pressure the optional benchmark allocation is released first.

### PSRAM

USER bank pairs 26,368 B + 14,336 B FXE = 40,704 B; file scratch 20,372 B + 8,166 B = 28,538 B. Total relocated payload 69,242 B. A USER recall copies 102+56 B; no full bank access per audio sample.

### Libraries

Private RLB: 32-B header, 40-B directory per bank, 112-B records; measured file 508,328 B for 113 banks and 4,498 programs. In-house RSL: 16-B header and 128 × 164 B = 21,008 B. Combined cache 529,336 B. CRC and structure validation precede READY; SD fallback if cache unavailable; a corrupt cached record is not silently replaced.

### Index and storage

Incremental GUI-core index build, sorting and filtering in PSRAM. A/B generation, CRC and readback for USER, performance and favorites. Native SysEx dumps contain only 102-B base programs; FXE and morphing belong in SD backups. NVS stores global settings and last stable selection.

## Troubleshooting and release operation

Release firmware boots with application serial output and detailed profiling disabled. Audio safety mechanisms remain active. CDC remains available for explicitly enabled diagnostics independent of MIDI.

### Common problems

No sound: check ROM mode, audio wiring, channel, MAIN/PANIC and level. FX NO RAM: retrieve boot memory diagnostics; do not bypass the safety floor. No library: check SD path, ROM B, SINGLE and file integrity. No USB MIDI: check OTG mode and disabled boot classes. Never overwrite private ROM files during a firmware update.

### Enable diagnostics deliberately

In the monitor use 115200 baud and LF or CR/LF: SERIAL ON, PROFILE STATUS, BOOT RAM STATUS, AUDIT STATUS. PROFILE DEVELOPMENT enables detailed timings; PROFILE RELEASE disables them. SERIAL OFF stops application output. Restart restores build defaults. Bootloader or external core messages are independent.

### Stability check

For a live audit: PROFILE RELEASE, AUDIT START, SERIAL OFF, play for 30–60 s, without restarting send SERIAL ON, AUDIT STOP, AUDIT STATUS. Error counters must continue working. Unmeasured detail values are zero in release mode, not actual DSP execution times.

### Credits and license

Special thanks and sincere appreciation go to Joakim Eriksson. His published work provides the central synthesis engine and made this development possible. His careful modelling of digital oscillators, modulation and filtering, and his decision to share the C source deserve explicit recognition. RTAL ESQ builds on that foundation with a new platform, interface and musical extensions. The port does not replace the original authorship. Source project: https://github.com/joakimeriksson/fm1-esq. License: GNU General Public License, version 3.0 (GPL-3.0-only). The full unmodified license and retained provenance and legal notices are included. Historical identifiers in those notices, the source URL and technical paths are not release branding. Third-party ROM and private program data are not included in the public distribution.

## Build

`RTAL_ESQ_V1_0_0_FINAL/RTAL_ESQ_V1_0_0_FINAL.ino`

```cpp
#define RTAL_SERIAL_DEBUG 0
#define RTAL_DSP_PROFILING 0
#define RTAL_GUI_PROFILING 0
#define RTAL_LIBRARY_PROFILING 0
```

The diagnostic interface is intentionally retained. SERIAL ON is only used for explicit maintenance. No USB host. No SD format migration. Tests are in `tests/`, conversion utilities in `tools/`; see test README for private fixtures.

Special thanks and sincere appreciation go to Joakim Eriksson. His published work provides the central synthesis engine and made this development possible. His careful modelling of digital oscillators, modulation and filtering, and his decision to share the C source deserve explicit recognition. RTAL ESQ builds on that foundation with a new platform, interface and musical extensions. The port does not replace the original authorship. Source project: https://github.com/joakimeriksson/fm1-esq.

License: GNU General Public License, version 3.0 (GPL-3.0-only). The full unmodified license and retained provenance and legal notices are included. Historical identifiers in those notices, the source URL and technical paths are not release branding. Third-party ROM and private program data are not included in the public distribution.

## Source layout and extensions

| File | Role |
|---|---|
| `esq_engine.c` | Integer synthesis, voices, filter and modulation |
| `Board.cpp`, `rtal_splash_rgb565.h` | Display, Touch, SD, startup artwork |
| `rtal_app.cpp`, `rtal_midi.h` | GUI, MIDI, task control |
| `rtal_fx.h`, `rtal_arp.h`, `rtal_morph.h` | FX, clock, morphing |
| `rtal_library_*`, `rtal_presets.h`, `rtal_performance.h` | Library, preset and performance storage |
| `rtal_boot_memory.h`, `rtal_audit.h`, `rtal_usb_brand.h` | Boot safety, audit and USB |

Back up the SD card and replace the entire sketch folder; do not mix individual headers from older builds. The startup-artwork build was confirmed on target hardware on 8 December 2026. The source ZIP contains no private ROM or compiled flash image.
