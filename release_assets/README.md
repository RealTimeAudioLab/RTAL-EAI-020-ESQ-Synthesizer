# RealTimeAudioLab ESQ — Release Assets

**V1.0.0 FINAL · 2026-12-08 · Hardware-confirmed startup artwork · GNU GPL v3.0**

[English](#english) · [Deutsch](#deutsch)

## Release packages / Veröffentlichungspakete

| File / Datei | Contents / Inhalt |
| --- | --- |
| [RTAL_ESQ_V1_0_0_FINAL.zip](RTAL_ESQ_V1_0_0_FINAL.zip) | Arduino firmware source, embedded startup artwork, tools, tests, license and provenance / Firmware-Quellcode mit Startbild, Werkzeugen, Tests, Lizenz und Herkunftshinweisen |
| [RTAL_ESQ_SD_CARD_V1_0_0.zip](RTAL_ESQ_SD_CARD_V1_0_0.zip) | SD card directory, 128 in-house sounds, sound catalog, optional wave and morph-table examples, DE/EN instructions / SD-Kartenstruktur, 128 eigene Sounds, Klangkatalog, optionale Wellen- und Morphing-Beispiele, DE/EN-Anleitungen |

## English

### Firmware

The source release targets the JC4827W543 ESP32-S3 platform (240 MHz, 4 MB flash, 8 MB PSRAM). It includes the integrated 480 × 272 startup artwork and uses 44.1 kHz, 256-frame, 32-bit stereo I²S audio. The archive is an Arduino source package, **not a precompiled flash binary**. Follow the [firmware instructions](../firmware/README.md) for libraries, partition configuration and native USB MIDI Device setup. Reference build: Arduino IDE 2.3.10, Arduino-ESP32 3.3.11.

### SD card installation

1. Back up the entire existing SD card and switch off ESQ.
2. Extract the SD archive on a computer. Copy the `RTAL_ESQ/` directory to the root of a compatible FAT-formatted card; do not copy the outer archive directory.
3. Preserve existing USER programs, performance files, favorites and custom waves. Install optional examples selectively after backing up.
4. Supply legally acquired private ROM and original library files separately if required. They are not included in the public package. Do not change the required technical filenames or paths.
5. Insert the card and restart ESQ. Follow the [SD card instructions](../sdcard_content/README.md) to check the library and available sounds.

### Release status

The final build with embedded startup artwork was confirmed on hardware on 8 December 2026. DSP, storage and MIDI algorithms remain unchanged from the preceding tested code. This confirmation does not establish additional benchmark results, independent bidirectional USB MIDI or physical SysEx round-trip validation. See [release notes](../RELEASE_NOTES.md) for the scope of validation and remaining checks.

### Publishing on GitHub

Create a release with tag `v1.0.0` and title `RealTimeAudioLab ESQ V1.0.0 FINAL`. Use the release notes and attach the two ZIP files as downloadable release assets. The uncompressed source and SD files remain available in the repository. The staging folder `release_assets/` need not itself be committed if the ZIP files are published exclusively via GitHub Releases. In that case the relative ZIP links in this staging README are local links, not permanent public release URLs.

## Deutsch

### Firmware

Die Quellcode-Veröffentlichung richtet sich an die JC4827W543-Plattform mit ESP32-S3 (240 MHz, 4 MB Flash, 8 MB PSRAM). Enthalten sind das integrierte Startbild mit 480 × 272 Pixeln und die Audioausgabe mit 44,1 kHz, 256 Frames und 32-Bit-Stereo-I²S. Das Archiv ist ein Arduino-Quellcodepaket, **keine vorkompilierte Flash-BIN-Datei**. Bibliotheken, Partitionierung und natives USB-MIDI Device sind gemäß [Firmware-Anleitung](../firmware/README_DE.md) einzurichten. Referenz: Arduino IDE 2.3.10, Arduino-ESP32 3.3.11.

### Installation der SD-Karte

1. Vollständige Sicherung der vorhandenen SD-Karte erstellen und ESQ ausschalten.
2. SD-Archiv auf dem PC entpacken. Nur den Ordner `RTAL_ESQ/` in das Stammverzeichnis einer kompatiblen FAT-formatierten SD-Karte kopieren.
3. Vorhandene USER-Programme, Performances, Favoriten und eigene Wellenformen erhalten. Optionale Beispiele nur gezielt nach einer Datensicherung installieren.
4. Rechtmäßig beschaffte private ROM- und Originalbibliotheksdateien bei Bedarf separat ergänzen. Diese sind nicht Bestandteil des öffentlichen Pakets. Technisch notwendige Dateinamen und Pfade unverändert lassen.
5. SD-Karte einsetzen und ESQ starten. Bibliothek und verfügbare Sounds gemäß [SD-Karten-Anleitung](../sdcard_content/README_DE.md) prüfen.

### Freigabestatus

Die Final-Fassung mit integriertem Startbild wurde am 08.12.2026 auf Hardware bestätigt. DSP-, Speicher- und MIDI-Algorithmen sind gegenüber dem vorhergehenden getesteten Quellstand unverändert. Aus dieser Bestätigung werden keine zusätzlichen Benchmarks, keine unabhängige bidirektionale USB-MIDI-Prüfung und kein physischer SysEx-Rundlauftest abgeleitet. Einzelheiten und verbleibende Prüfungen stehen in den [Release Notes](../RELEASE_NOTES.md).

### Veröffentlichung auf GitHub

Ein Release mit dem Tag `v1.0.0` und dem Titel `RealTimeAudioLab ESQ V1.0.0 FINAL` erstellen. Die Release Notes übernehmen und beide ZIP-Dateien als herunterladbare Release Assets anhängen. Die entpackten Quellcode- und SD-Dateien bleiben im Repository verfügbar. Der Vorbereitungsordner `release_assets/` muss nicht zusätzlich eingecheckt werden, wenn die ZIP-Dateien ausschließlich über GitHub Releases veröffentlicht werden. Die relativen ZIP-Links dieser README sind dann lokale Verweise, keine dauerhaften öffentlichen Release-URLs.

## Documentation / Dokumentation

- [Project / Projekt](../README.md) · [Deutsch](../README_DE.md)
- [Hardware & schematic / Hardware & Schaltplan](../schematic/README.md)
- [Release notes / Versionshinweise](../RELEASE_NOTES.md)

## Credits and license / Danksagung und Lizenz

Special thanks to Joakim Eriksson for publishing the synthesis engine that forms the foundation of ESQ. / Besonderer Dank gilt Joakim Eriksson für die Veröffentlichung der Synthese-Engine, die die Grundlage von ESQ bildet.

[Original source / Ursprünglicher Quellcode](https://github.com/joakimeriksson/fm1-esq)

The firmware is licensed under the [GNU General Public License, version 3](../LICENSE). Original copyright and provenance notices remain intact. Private ROM and third-party library data are excluded from the public packages. / Die Firmware steht unter der GNU General Public License v3.0. Ursprüngliche Urheber- und Herkunftshinweise bleiben erhalten. Private ROM- und fremde Bibliotheksdaten sind nicht Bestandteil der öffentlichen Pakete.

**RealTimeAudioLab · 2026 · Embedded Audio Engineering**
