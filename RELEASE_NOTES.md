# RTAL ESQ V1.0.0 FINAL

**Release date:** 2026-12-08. Source release; V1.0.0 FINAL with startup artwork confirmed on hardware. Benchmark reference: V0.9C FIX1.

The firmware is based on V0.9C FIX1 tested on hardware on 8 December 2026. V1.0.0 updates the version identifiers and embeds the selected startup artwork; DSP, storage and MIDI algorithms remain unchanged. RTAL confirmed the final startup-artwork build on hardware on 8 December 2026. FIX1 confirms USB name descriptors and CDC diagnostics; Windows naming, bidirectional USB MIDI, physical SysEx round-trip and a complete muted live audit are not yet independently demonstrated. No guarantee is made for arbitrary workloads.

Die Firmware basiert auf der am 08.12.2026 auf Hardware geprüften V0.9C FIX1. V1.0.0 aktualisiert die Versionskennungen und integriert das ausgewählte Startmotiv; DSP-, Speicher- und MIDI-Algorithmen bleiben unverändert. RTAL bestätigte die Final-Fassung mit Startbild am 08.12.2026 auf Hardware. Die USB-Namensdeskriptoren und die CDC-Diagnose sind auf FIX1 bestätigt; Windows-Anzeige, bidirektionales USB-MIDI, physischer SysEx-Rundlauf und ein vollständiger stummer Live-Audit sind noch nicht separat belegt. Keine Garantie für beliebige Lastzustände.

## Downloads

- [Firmware source ZIP](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_V1_0_0_FINAL.zip)
- [SD-card ZIP](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_SD_CARD_V1_0_0.zip)
- [Official release](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/tag/V1.0.0)
- [Firmware instructions](firmware/README.md) · [SD guide](sdcard_content/README.md) · [Validation](docs/validation/README.md)

## Highlights

- Eight voices, three oscillators per voice, extensive modulation and wavetable morphing.
- Parallel stereo effects, arpeggiator, four performance modes and SD sound management.
- DIN/USB MIDI Device, MIDI Learn and nine controller pages.
- Hardware-confirmed startup artwork; 128 in-house sound programs in the separate SD package.

## Development and validation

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

## Installation and final acceptance

Use the firmware README and the SD package. Keep automatic USB boot classes disabled. Serial output and all detailed profiling default to off.

Remaining physical checks: confirm Windows MIDI name, send a Note On/Off and CC from USB and verify return/clock or SysEx output; perform a muted release audit with no reboot; perform physical single/bulk SysEx export/import into backed-up slots. No repeat of the full 32-case benchmark is required unless a new problem is observed.

Special thanks and sincere appreciation go to Joakim Eriksson. His published work provides the central synthesis engine and made this development possible. His careful modelling of digital oscillators, modulation and filtering, and his decision to share the C source deserve explicit recognition. RTAL ESQ builds on that foundation with a new platform, interface and musical extensions. The port does not replace the original authorship. Source project: https://github.com/joakimeriksson/fm1-esq.

License: GNU General Public License, version 3.0 (GPL-3.0-only). The full unmodified license and retained provenance and legal notices are included. Historical identifiers in those notices, the source URL and technical paths are not release branding. Third-party ROM and private program data are not included in the public distribution.
