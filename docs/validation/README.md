# ESQ — release validation

Benchmark hardware reference: V0.9C FIX1, 2026-12-08. V1.0.0 FINAL with startup artwork was confirmed on hardware by RTAL on 2026-12-08. This is an overall confirmation, not a new detailed benchmark report. 32 benchmark cases with eight voices, 300 warm-up and 500 measured blocks each; peak 5420 µs (384 µs margin against 5804 µs). Zero reported benchmark late/I2S/clipping/safety errors. DEVELOPMENT used U002; RELEASE used F032. These are not controlled A/B profile tests. See [measurements](Reference_Benchmarks_2026-12-08.csv).

## Source and packaging

- Previous V1.0.0 source and the selected splash build differ in Board.cpp and the new RGB565 header; source hashes for both are retained in `validation/` inside the [firmware release ZIP](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_V1_0_0_FINAL.zip). The synthesis, MIDI and storage files are identical.
- The supplied splash host regression log contains 45 PASS lines. Tests requiring private assets were not run in that pass. Earlier final focused tests and reference host logs are retained, not new hardware measurements.
- 34 supplied images are included; 01–32 illustrate pre-final UI, 33 is approved startup artwork, 34 is a visualization.
- MIDI reference and SD content are carried forward because the MIDI/storage source did not change.

## Remaining checks

1. Verify Windows naming and actual USB MIDI IN/OUT.
2. Check physical single/bulk SysEx import/export in backed-up USER slots and perform a muted live audit without reboot.
3. If detailed startup acceptance is needed, document orientation, colors, transition, cold/warm reset and task/FX readiness separately.

No new individual timing measurements or detailed test logs were supplied with the hardware confirmation.

The German and English manuals and DSP documents were rendered to PDF and reviewed for pagination and figure placement. Original images are preserved in `images/`; the embedded document copies are compressed for practical distribution. All three original schematic PDFs are copied without changes.
