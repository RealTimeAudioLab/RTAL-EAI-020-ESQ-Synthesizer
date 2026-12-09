# RTAL ESQ V1.0.0 — SD Card

[English](README.md) · [Deutsch](README_DE.md) · [ESQ](../README_DE.md)

**[SD-Karten-ZIP herunterladen](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_SD_CARD_V1_0_0.zip)** — Die folgenden Dateipfade beziehen sich auf das entpackte Release-ZIP. Hier im Repository liegen nur die Anleitungen und der Klangkatalog.

## Installation

1. Vollständiges Backup der bestehenden Karte erstellen.
2. Gerät ausschalten. Karte am PC öffnen. Eine kompatible FAT-formatierte Karte verwenden.
3. Nur den Ordner `RTAL_ESQ/` in die Kartenwurzel kopieren, nicht den äußeren Paketordner. Bereits vorhandene USER-/Performance-/Favoriten-Dateien behalten.
4. Eigene rechtmäßig vorhandene ROM- und Bibliotheksdateien separat einfügen.
5. Karte einsetzen, neu starten, ROM B/SINGLE wählen und LIBRARY → RTAL prüfen.

Die öffentliche Auslieferung enthält 128 eigene Programme, keine privaten ROMs oder Original-Presets. Die optionalen Wellen und Tabellen sind bewusst nicht in den aktiven Kartenordner kopiert, um vorhandene USER-Slots nicht zu überschreiben.

## Dateistruktur

| Pfad relativ zu `/RTAL_ESQ/` | Inhalt |
| --- | --- |
| `ROM/SQ80/2202.bin … 2205.bin` | 4 × 65.536 B; separat bereitzustellen, nicht enthalten |
| `LIBRARY/ORIGINAL.RLB` | private indizierte Bibliothek; nicht enthalten |
| `LIBRARY/RTAL.RSL` | 128 eigene Programme; enthalten (21.008 B) |
| `LIBRARY/*FAV*.RLF` | separate A/B-Favoriten; automatisch erzeugt |
| `PRESETS/USER_FXE_A.RTB / USER_FXE_B.RTB` | USER A/B-Speicher; automatisch erzeugt |
| `PERFORM/Pnnn_FXE_A.RTP / Pnnn_FXE_B.RTP` | Performance A/B-Speicher; automatisch erzeugt |
| `WAVES/W00.RTW … W15.RTW` | optionale USER-Wellen, je 4.108 B |
| `WAVETABLES/T00.RTM … T03.RTM` | optionale Morph-Tabellen, 2–16 Quellframes |
| `SYSEX/IMPORT.SYX` | Single 210 B oder Bank 8.166 B; eigene Importdatei |
| `SYSEX/OUT_SINGLE.SYX / OUT_BANK.SYX` | Exporte; bestehende Dateien werden nicht überschrieben |

## ROM CRC32

| File | Bytes | CRC32 |
| --- | ---: | --- |
| 2202.bin | 65536 | DFFD538C |
| 2203.bin | 65536 | 9BE8CCEB |
| 2204.bin | 65536 | 4937C6F7 |
| 2205.bin | 65536 | 0F917D40 |

Die historischen technischen Pfade bleiben exakt erhalten; keine ROM-Dateien umbenennen. Keine weiteren OS-Dateien nötig. Ohne gültiges ROM B sind die erweiterten Library-Funktionen eingeschränkt.

## Sound Library

| Slots | Kategorie |
| --- | --- |
| R000–R015 | Analog Bass |
| R016–R031 | Leads |
| R032–R047 | Pads & Strings |
| R048–R063 | Digital Keys |
| R064–R079 | Wavetable Morph |
| R080–R095 | Atmospheres & Shimmer |
| R096–R111 | Arpeggiator & Sequences |
| R112–R127 | Experimental & FX |

[Klangkatalog](Sound_Catalog.csv). R064 PULSMO: OSC1-Morphing. COPY USER erhält FXE.

## Wellen und Tabellen

Optionale `W00.RTW`–`W03.RTW` und `T00.RTM`–`T01.RTM` liegen unter `optional_examples/`. Nur gewünschte Dateien in die jeweiligen aktiven Ordner kopieren, vorher sichern. WAV-Beispiele sind Quelldaten, nicht direkt abspielbare USER-Wellen. PC-Konverter im [Firmware-ZIP](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_V1_0_0_FINAL.zip) unter `tools/`:

```bash
python wave_import.py cycle.wav W04.RTW
python morph_import.py T02.RTM frame1.wav frame2.wav
```

Eingang: unkomprimierte PCM16 mono WAV, genau eine Periode, 32–8192 Samples. RTM akzeptiert 2–16 Frames. Konverter schreiben nicht über vorhandene Dateien ohne `--overwrite`. Nach Änderung neu starten. ORIGINAL.RLB kann aus einer eigenen kompatiblen privaten Archivstruktur mit `library_prepare.py` erstellt werden; `--help` beachten.

## Sicherung, SysEx und Fehlerbehandlung

Vorhandene Bibliotheken werden beim Start validiert und in PSRAM zwischengespeichert. Bibliotheksdateien nur bei ausgeschaltetem Gerät ersetzen oder bewusst im Diagnosemodus neu laden. PRESETS, PERFORM, WAVES, WAVETABLES und LIBRARY einschließlich Favoriten sichern. Eine beschädigte aktive Generation wird nach Möglichkeit durch die andere gültige Generation ersetzt. OUT 1 SD schreibt OUT_SINGLE.SYX (210 B); OUT 40 SD ab FACTORY-Slot 0 schreibt OUT_BANK.SYX (8.166 B). Vorhandene Exporte werden nicht überschrieben. Importdatei unter SYSEX/IMPORT.SYX ablegen, mit READ SD einlesen und mit IMPORT ab gewähltem USER-Slot schreiben; eine 40er-Bank benötigt Startslot 0–88. Vor dem Import sichern. DIN-/USB-Dumps werden unterstützt. SysEx enthält nur Basisprogramme, keine FXE-, Morph-, Performance- oder USER-Wave-Erweiterungen. Inkompatible Wellen oder Morphing werden beim Export abgelehnt. Für vollständige Sicherungen SD-Dateien kopieren. Die [MIDI-Referenz](../docs/midi/RTAL_ESQ_MIDI_V1_0_0.pdf) dokumentiert 185 Targets, Standardnachrichten und 119 Page-Zuordnungen.

Cache-Snapshots werden erst nach Neustart oder bewusstem `LIB CACHE RELOAD` aktualisiert. FAVORITES und USER-/Performance-Bankdateien niemals von Hand bearbeiten. Bei CRC-Fehler Original-Backup verwenden. Ein gültiges RSL ist mit 128 Datensätzen bereits enthalten. Kein vorbefüllter USER-Slot; bestehende Nutzerdaten werden nicht ersetzt.

Lizenz: GNU General Public License, Version 3.0 (GPL-3.0-only). Der [Lizenztext](../LICENSE) liegt im Repository; die Herkunfts- und Rechtshinweise im Firmware-ZIP. Historische Bezeichnungen in diesen Hinweisen, der Quellen-URL und technischen Dateipfaden sind keine Produktnamen des Releases. Fremde ROM- und private Programmdaten sind nicht Bestandteil der öffentlichen Auslieferung.
