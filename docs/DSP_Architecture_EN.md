# RTAL ESQ V1.0.0

## 01 | System architecture

The real-time architecture separates audio processing from non-time-critical functions. Joakim Eriksson’s published engine forms the foundation; the RTAL work integrates and extends it for the ESP32-S3 platform.

### Audio core 1

The audio task processes MIDI/UI commands at block boundaries, renders voices, resamples, processes effects and converts output. 256 stereo frames at 44,100 Hz give 256 / 44,100 s = 5.80499 ms. Diagnostics use 5,804 µs as the budget. I2S DMA is separate; write_peak_us must not be added as another render peak.

### Core 0

GUI/MIDI tasks, touch, SD and library operations. Queues and snapshots transfer information across tasks. Audio owns synthesis state. PSRAM holds larger library and bank objects; there are no SD file operations in the sample path.

### Signal flow

MIDI/touch → block commands → voice allocation → three oscillators → DCA/modulation → resonant filter → output DCA/pan → stereo mix → resampling → parallel sends → master/headroom/clipping → I2S. Control data are adopted at defined points, not through uncontrolled GUI access to audio voices.

### Protection

Early RAM reservation, CRC-validated SD files, audio deadline detection, I2S and queue counters, and prioritised display bus use. Safety counters remain enabled in release mode. Detailed stage timers are optional.

#### Startup artwork and enclosure

The approved “RealTimeAudioLab 2026 ESQ” artwork is embedded as a 480 × 272 RGB565 image (261,120 bytes). It is drawn after LCD initialization and before enabling the backlight; no extra full-screen buffer or SD file is required. The transition to the GUI introduces no artificial delay. The enclosure image is a visualization, not evidence of physical testing.

## 02 | Digital synthesis and modulation

The engine models discrete digital oscillators and subsequent sound-shaping stages in integer C. Its underlying tables and parameter layout come from the published foundation.

### Oscillators

24 oscillators across eight voices. A phase accumulator advances according to a quantised frequency register. High phase bits address an 8-bit waveform table without linear sample interpolation. Quantised volume values multiply the signal. Pitch modulation changes the phase increment rather than the I2S clock.

![OSC 1 – wave and pitch](../images/31_RTAL_ESQ_OSC_1.png)

*Fig. 31 — OSC 1 – wave and pitch.*

### Sync and AM

Hard sync resets oscillator 2 when oscillator 1 finishes a cycle. AM substitutes oscillator 1’s signal for a volume value of oscillator 2. Both create harmonic structures different from simple mixing.

### Filter

The linear reference model described in the source is H(s) = (1+r)/((1+s/G)^4+r). Four one-pole stages with algebraically prepared feedback form a resonant low-pass. The actual engine uses quantised coefficients and additional output/overdrive modelling; the equation describes a model, not a claim of exact analogue identity.

![FILTER – cutoff and modulation](../images/24_RTAL_ESQ_Filter.png)

*Fig. 24 — FILTER – cutoff and modulation.*

### Modulation

Four segmented envelopes and three LFOs per voice, scaled control sources and bipolar depths. Control values are updated discretely; lookup tables avoid unnecessary expensive calculations in inner loops. The code models the digital character, without a sample-exact guarantee against a physical historical instrument.

![ENV 4 – levels and times](../images/17_RTAL_ESQ_ENV_4_Level_Time.png)

*Fig. 17 — ENV 4 – levels and times.*

![LFO 1 – frequency and modulation](../images/15_RTAL_ESQ_LFO_1.png)

*Fig. 15 — LFO 1 – frequency and modulation.*

## 03 | Waves, morphing and resampling

ROM A supports 32 native waves. ROM B extends to 75 native waves, eight internal additions and 16 USER slots. The base program layout remains 102 bytes.

### RTW

A USER wave file contains eight magic bytes, 4096 sample bytes (16 pitch zones × 256 samples) and CRC32, total 4108 bytes. Offline conversion generates bandlimited tables for pitch zones. The synthesizer uses the zone appropriate to pitch.

### RTM

2–16 source frames per table: 8-byte magic, one-byte frame count, n × 4096 bytes, 4-byte CRC32. At boot the source frames are interpolated into 128 morph positions. One expanded table takes 128 × 4096 = 524,288 bytes. Four internal tables require 2 MiB; four USER tables increase capacity to up to 4 MiB. Actual free PSRAM limits combinations with other data.

### Morph modulation

Position is a clamped sum of base position and scaled modulation signal. Prepared position pointers are resolved at control rate, avoiding interpolation of complete wavetables in the sample path. Dynamic morphing is implemented for ROM B/SINGLE.

![WT – wavetable morphing](../images/04_RTAL_ESQ_Wavetable_Morph.png)

*Fig. 04 — WT – wavetable morphing.*

### Resampling

Native rate approximately 38,461.54 Hz (8 MHz / 8 / 26). FIR-based conversion to 44,100 Hz; coefficients preferably in internal RAM. 32-bit I2S output follows integer conversion, not an additional floating-point synthesis path. This preserves the native quantised architecture.

## 04 | Parallel FX architecture

All effect sections receive a shared dry stereo source. The original 32-bit mix remains unchanged; a separate bounded injection signal feeds the effects.

### Send and return

In simplified form y = dry + wet_mod + wet_delay + wet_reverb. Input SEND controls excitation. Q15 multiplication truncates towards zero; wet paths are bounded and apply stereo width and gating. Return gain was doubled relative to the first implementation (about +6 dB), outside feedback loops.

### Chorus / flanger / phaser

Modulated fractional delay taps with Q8 interpolation, LFO control and feedback implement chorus and flanger. A four/six-stage all-pass path provides frequency-dependent phase shift for the phaser. RATE/DEPTH/CENTER are smoothed; fixed controls avoid unnecessary updates.

![FX – algorithm selection](../images/06_RTAL_ESQ_FX_Algorithms.png)

*Fig. 06 — FX – algorithm selection.*

![FX – chorus](../images/09_RTAL_ESQ_FX_Chorus.png)

*Fig. 09 — FX – chorus.*

### Delay / reverb

Interleaved stereo delay in PSRAM, damped feedback paths, stereo/ping-pong. Reverb uses a four-channel feedback delay network, diffusion and pre-delay; shimmer adds transposed feedback signals through pitch taps. Kernels specialise according to state and decaying tails.

![FX – stereo delay](../images/08_RTAL_ESQ_FX_Delay.png)

*Fig. 08 — FX – stereo delay.*

![FX – FDN reverb](../images/07_RTAL_ESQ_FX_FDN_Reverb.png)

*Fig. 07 — FX – FDN reverb.*

### Gain and memory

47,104 B fast internal FX buffers, 262,144 B slow stereo delay buffers in PSRAM. The 56-byte state stores 28 FX, 13 rhythm and 15 morph bytes. Fixed Q15 gain plans and optimised conversion preserve prior clipping boundaries. Master gain/headroom are separate from EFX SEND.

## 05 | Memory, persistence and library

The release architecture prioritises deterministic audio resources. Large data objects move to PSRAM deliberately, rather than the fast FX buffers.

### Early reservation

FX and benchmark engine are reserved after ROM/waves/morph/banks, before further queue/GUI/I2S setup. Final check after cache build: at least 57,344 B internal heap before task creation. Missing allocations are retried; under pressure the optional benchmark allocation is released first.

### PSRAM

USER bank pairs 26,368 B + 14,336 B FXE = 40,704 B; file scratch 20,372 B + 8,166 B = 28,538 B. Total relocated payload 69,242 B. A USER recall copies 102+56 B; no full bank access per audio sample.

### Libraries

Private RLB: 32-B header, 40-B directory per bank, 112-B records; measured file 508,328 B for 113 banks and 4,498 programs. In-house RSL: 16-B header and 128 × 164 B = 21,008 B. Combined cache 529,336 B. CRC and structure validation precede READY; SD fallback if cache unavailable; a corrupt cached record is not silently replaced.

![RTAL Sound Library – browser and search](../images/02_RTAL_ESQ_RTAL_Sound_Library.png)

*Fig. 02 — RTAL Sound Library – browser and search.*

### Index and storage

Incremental GUI-core index build, sorting and filtering in PSRAM. A/B generation, CRC and readback for USER, performance and favorites. Native SysEx dumps contain only 102-B base programs; FXE and morphing belong in SD backups. NVS stores global settings and last stable selection.

## 06 | Hardware measurements and limits

Reference: V0.9C FIX1, log of 8 December 2026, 32 benchmark cases with 300 warm-up and 500 measured blocks each. DAC is muted during benchmarking; these are not 32 live chord tests.

### Scope

16,000 measured and 9,600 warm-up blocks = 25,600 blocks or 6,553,600 stereo frames. Eight voices in every case. No deadline misses, I2S errors, clipping or safety yields in benchmark results. Worst peak including warm-up 5,420 µs; reserve 384 µs or 6.62%. No guarantee for every patch/GUI combination.

### Comparison

DEVELOPMENT uses U002, RELEASE F032. These groups are not a direct profiling A/B comparison. Previous STAGE3 FIX1 hardware test with identical F032: DEV mean 3,088.5 µs, RELEASE 3,078.3 µs (−0.33%). RELEASE F032 compared with V0.9C FIX1: 3,085.2 µs (+0.22%). Single runs establish no material speed gain.

### Heap and live test

FIX1 boot: 41,060 B internal heap (minimum 40,264), 3,859,732 B PSRAM. Before tasks 72,772 B, 15,428 B above minimum. V0.9C with two indexes: minimum 31,852 B, below earlier 35,000 B goal, without observed allocation failure. Prior STAGE3 FIX1 live test U000: eight voices, three FX, peak 4,546 µs (21.7% reserve).

### Acceptance limits

The firmware is based on V0.9C FIX1 tested on hardware on 8 December 2026. V1.0.0 updates the version identifiers and embeds the selected startup artwork; DSP, storage and MIDI algorithms remain unchanged. RTAL confirmed the final startup-artwork build on hardware on 8 December 2026. FIX1 confirms USB name descriptors and CDC diagnostics; Windows naming, bidirectional USB MIDI, physical SysEx round-trip and a complete muted live audit are not yet independently demonstrated. No guarantee is made for arbitrary workloads.

| Benchmark | Peak incl. warm-up | Reserve |
| --- | --- | --- |
| DEV FX / U002 | 5,312 µs | 8.48% |
| DEV MORPH / U002 | 5,332 µs | 8.13% |
| REL FX / F032 | 4,971 µs | 14.35% |
| REL MORPH / F032 | 5,420 µs | 6.62% |

## 07 | Development and validation

The final source reflects incremental development and measurement rather than a single port. Functional changes, regression testing and hardware testing were separated.

### V0.1–V0.5

Port, touch board, I2S and task architecture; ROM integration; preset/SysEx manager; 30 default CCs and MIDI Learn; SINGLE/SPLIT/LAYER/MULTI and performance storage.

### V0.6–V0.8

Stereo send FX and efficient memory/bus architecture; chorus/flanger/phaser/delay/FDN/shimmer; ARP with clock and sync delay; USER waves, morphing, gain converter, nine MIDI pages and exact controller matrix.

### V0.9

Original library, live PC and last recall; search index, favorites, UNIQUE and in-house sound library; PSRAM caches and GUI/SRAM efficiency; release profiling, RAM recovery and controlled USB startup. Measurements showed sub-ms mean cache read times and 32/32 benchmarks in FIX1. A late FX reservation problem was resolved by early reservation and PSRAM bank management.

### Validation strategy

Host regression compared 128 in-house sounds in both profiles sample-exactly (7,864,320 stereo frames per comparison and USB configuration), library records, MIDI matrix, A/B storage and USB mocks. Hardware tests prove only the scope actually executed. V1.0.0 adopts the tested code with new version identifiers and embedded startup artwork, without new DSP features.

### Acknowledgments

Special thanks and sincere appreciation go to Joakim Eriksson. His published work provides the central synthesis engine and made this development possible. His careful modelling of digital oscillators, modulation and filtering, and his decision to share the C source deserve explicit recognition. RTAL ESQ builds on that foundation with a new platform, interface and musical extensions. The port does not replace the original authorship. Source project: https://github.com/joakimeriksson/fm1-esq. License: GNU General Public License, version 3.0 (GPL-3.0-only). The full unmodified license and retained provenance and legal notices are included. Historical identifiers in those notices, the source URL and technical paths are not release branding. Third-party ROM and private program data are not included in the public distribution.
