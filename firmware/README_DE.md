# RTAL ESQ V1.0.0 FINAL — Firmware (Quellcode)

[English](README.md) · [Deutsch](README_DE.md) · [ESQ](../README_DE.md)

Der vollständige Quellcode einschließlich `assets/`, `legal/`, `tests/`, `tools/` und `validation/` befindet sich im unten verlinkten Firmware-Release-ZIP. Die Repository-READMEs dienen der Orientierung.

Die Firmware basiert auf der am 08.12.2026 auf Hardware geprüften V0.9C FIX1. V1.0.0 ändert die Versionskennungen und integriert das gewählte Startbild; die DSP-, Speicher- und MIDI-Algorithmen bleiben unverändert. RTAL bestätigte die Final-Fassung mit Startbild am 08.12.2026 auf Hardware. Die USB-Namensdeskriptoren und die CDC-Diagnose sind auf FIX1 bestätigt; Windows-Anzeige, bidirektionales USB-MIDI, physischer SysEx-Rundlauf und ein vollständiger stummer Live-Audit sind noch nicht separat belegt. Keine Garantie für beliebige Lastzustände.

## Release-Downloads — V1.0.0 FINAL

- [**RTAL_ESQ_V1_0_0_FINAL.zip**](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_V1_0_0_FINAL.zip) — vollständiger Quellcode, kein Flash-Binary.
- [**RTAL_ESQ_SD_CARD_V1_0_0.zip**](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_SD_CARD_V1_0_0.zip) — SD-Karteninhalt und eigene Klangbibliothek.
- [Offizielles Release](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/tag/V1.0.0)

> [!IMPORTANT]
> Private ROM-Dateien und `ORIGINAL.RLB` sind nicht enthalten. Gültiges ROM B und SINGLE sind für die erweiterten Library-Funktionen erforderlich. Siehe [SD-Karten-Anleitung](../sdcard_content/README_DE.md).

## Systemarchitektur

Die Echtzeitarchitektur trennt Audioverarbeitung und nicht zeitkritische Funktionen. Die von Joakim Eriksson veröffentlichte Engine ist die Grundlage; die RTAL-Arbeit integriert und erweitert sie auf der ESP32-S3-Plattform.

### Audio-Core 1

Audio-Task verarbeitet MIDI-/GUI-Kommandos an Blockgrenzen, berechnet Stimmen, Resampling, Effektbus und Output-Konvertierung. 256 Stereo-Frames bei 44.100 Hz ergeben 256 / 44.100 s = 5,80499 ms. Die Diagnose verwendet 5.804 µs als Budget. I2S-DMA ist separat; write_peak_us ist nicht als zusätzlicher Render-Peak zu addieren.

### Core 0

GUI/MIDI-Tasks, Touch, SD- und Library-Operationen. Queues und Snapshots bilden die Übergabe zwischen den Tasks. Audio besitzt die Synthesezustände. PSRAM hält umfangreiche Bibliotheks- und Bankdaten; keine SD-Dateioperationen im Samplepfad.

### Signalfluss

MIDI/Touch → blockbezogene Kommandos → Stimmenzuordnung → drei Oszillatoren → DCA/Modulation → resonanter Filter → Ausgangs-DCA/PAN → Stereo-Summe → Resampling → parallele Sends → Master/Headroom/Clipping → I2S. Kontrolldaten werden an definierten Stellen übernommen, nicht über unkontrollierte GUI-Zugriffe auf die Audiostimme.

### Schutz

Frühe RAM-Reservierung, CRC-validierte SD-Dateien, Audio-Deadline-Erkennung, I2S- und Queue-Zähler, priorisierte Displaybus-Nutzung. Bei Release-Profil bleiben die Fehlerzähler aktiv. Detaillierte Stufentimer sind optional.

## Plattform, Installation und Update

Die Firmware ist ein Arduino-Quellcodeprojekt. Ein fertiges Flash-Binary wird nicht mitgeliefert. Die folgende Konfiguration entspricht der erprobten Zielplattform.

### Installation

Arduino IDE 2.3.10 mit ESP32 Core 3.3.11 installieren. Die Bibliotheken LVGL 8.4.0, Arduino_GFX 1.6.7 und TAMC_GT911 1.0.2 verwenden. Den inneren, gleichnamigen Sketch-Ordner öffnen. Bestehende SD- und NVS-Daten nicht löschen; insbesondere keine vollständige Flash-Löschung für ein normales Update auswählen.

### Startbild

Das eingebettete 480 × 272 Pixel große RGB565-Motiv zeigt „RealTimeAudioLab 2026 ESQ“ ohne Versionsnummer. Es wird nach der LCD-Initialisierung vor dem Einschalten der Hintergrundbeleuchtung ausgegeben und bleibt bis zur ersten normalen LVGL-Aktualisierung sichtbar. Die Bilddaten belegen 261.120 Byte Flash; es wird kein zusätzlicher Vollbildpuffer im SRAM/PSRAM, keine SD-Datei und keine künstliche Startverzögerung benötigt. Das Originalmotiv liegt unter `assets/RTAL_ESQ_Startbild.png`. Die Startbildfassung wurde am 08.12.2026 auf Hardware bestätigt; eine separate Messung der gesamten Flash-Belegung liegt nicht vor.

### USB-Start

USB Mode = USB-OTG (TinyUSB). USB CDC On Boot, MSC On Boot und DFU On Boot jeweils Disabled. Die Firmware registriert CDC und MIDI selbst vor USB.begin(). Bei falschen Boot-Einstellungen greift ein Compile-Schutz. Core Debug Level = None. Nach Upload kann sich der COM-Port ändern; falls nötig BOOT halten, RESET kurz betätigen und BOOT loslassen, sofern die Hardware diese Tasten besitzt.

### SD-Karte

Das [SD-Karten-ZIP](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_SD_CARD_V1_0_0.zip) entpacken und nur `RTAL_ESQ/` in die Kartenwurzel kopieren; bestehende Dateien erhalten. Rechtmäßig vorhandene ROM-Dateien separat bereitstellen; `ORIGINAL.RLB` ist optional für die ORIGINAL-Bibliothek. Siehe [SD-Karten-Anleitung](../sdcard_content/README_DE.md). Eine Bibliotheksdatei muss vollständig validierbar sein; eine unvollständige Kopie wird nicht als fertiger Cache veröffentlicht.

| Einstellung | Wert |
| --- | --- |
| Board | ESP32S3 Dev Module / JC4827W543 |
| CPU / Flash / PSRAM | 240 MHz / 4 MB / OPI 8 MB |
| Partition | Huge APP |
| Audio | 44.100 Hz, 256 Frames, 32-bit Stereo I2S |
| USB | OTG; alle automatischen USB-Boot-Klassen aus |

## Anschlüsse und Sicherheit

Die Pinbelegung stammt aus dem Firmware-Quellcode, nicht aus einem neu erstellten Schaltplan. Vor dem Verdrahten Versorgung trennen. 3,3-V-Logikpegel beachten; die MIDI-DIN-Beschaltung benötigt geeignete Empfangs- und Sendeschaltungen.

### Audio

BCLK, LRCK und DOUT verbinden; gemeinsame Masse und geeignete Versorgung des DAC sicherstellen. Kein MCLK aus dieser Firmware. Stereo-I2S arbeitet im Philips-Format mit 32 Bit je Kanal. Audioausgang nicht mit einem Lautsprecherausgang verwechseln.

### Display und SD

GPIO5 dient der deterministischen Display-Reset-Sequenz. Der Code setzt einen vorhandenen 10-kΩ-Pull-up nach 3,3 V, 1 µF nach GND und eine optionale 220-Ω-Verbindung zum Resetknoten voraus. Nicht ohne Prüfung der Board-Revision nachrüsten. Schaltpläne siehe `schematic/` im Repository.

### USB und DIN

USB ist ein Device, kein Host. USB-MIDI und der Diagnoseport teilen einen USB-Anschluss. DIN-MIDI arbeitet mit 31.250 Baud. Der Hardware-CDC/JTAG-Build ist eine DIN-only-Alternative.

| Funktion | GPIO |
| --- | --- |
| I2S BCLK / LRCK / DOUT | 16 / 15 / 7 |
| DIN MIDI RX / TX | 17 / 18 |
| QSPI CS / SCK / D0–D3 | 45 / 47 / 21, 48, 40, 39 |
| Backlight / Display Reset | 1 / 5 |
| Touch SDA / SCL / INT / RES | 8 / 4 / 3 / 38 |
| SD SCK / MISO / MOSI / CS | 12 / 13 / 11 / 10 |

## Speicher, Persistenz und Library

Die Release-Architektur priorisiert deterministische Audio-Ressourcen. Große Datenobjekte werden gezielt in PSRAM verschoben, nicht die schnellen FX-Puffer.

### Frühe Reservierung

FX und Benchmark-Engine werden nach ROM/Waves/Morph/Banken, vor weiteren Queue-/GUI-/I2S-Initialisierungen reserviert. Abschlussprüfung nach Cacheaufbau: mindestens 57.344 B interner Heap vor Task-Erstellung. Fehlende Reservierungen werden erneut versucht; bei knappen Ressourcen wird zuerst optionaler Benchmark-Speicher freigegeben.

### PSRAM

USER-Bankpaare 26.368 B + 14.336 B FXE = 40.704 B; Datei-Arbeitspuffer 20.372 B + 8.166 B = 28.538 B. Insgesamt 69.242 B Nutzdaten verlagert. Ein USER-Recall kopiert 102+56 B; kein Zugriff auf gesamte USER-Bänke je Audiosample.

### Bibliotheken

Private RLB: 32-B-Header, 40-B-Verzeichnis/BANK, 112-B-Records; gemessene Datei 508.328 B für 113 Bänke und 4.498 Programme. Eigene RSL: 16-B-Header und 128 × 164 B = 21.008 B. Cache zusammen 529.336 B. CRC- und Strukturvalidierung vor READY, SD-Fallback bei fehlendem Cache; beschädigter Cache-Record wird nicht stillschweigend ersetzt.

### Index und Storage

Indexaufbau inkrementell auf GUI-Core; Sortierung und Filter im PSRAM. A/B-Generation mit CRC und Readback für USER, Performance und Favoriten. Native SysEx-Dumps enthalten lediglich 102-B-Basisprogramme; FXE und Morphing gehören in die SD-Sicherung. NVS speichert globale Einstellungen und letzte stabile Auswahl.

## Fehlerdiagnose und Release-Betrieb

Die Release-Firmware startet ohne serielle Anwendungsausgaben und ohne detailliertes Profiling. Audio-Schutzmechanismen bleiben aktiv. Die serielle CDC-Schnittstelle bleibt für gezielt aktivierte Diagnosen und MIDI-unabhängige Wartung vorhanden.

### Typische Probleme

Kein Ton: ROM-Modus, Audioverkabelung, Kanal, MAIN/PANIC und Pegel prüfen. FX NO RAM: Boot-RAM-Diagnose abrufen, nicht durch Absenken der Sicherheitsreserve umgehen. Keine Bibliothek: korrekten SD-Pfad, ROM B, SINGLE und Dateiintegrität prüfen. Kein USB-MIDI: OTG-Modus und deaktivierte Boot-Klassen prüfen. Bei Firmware-Update keine privaten ROM-Dateien überschreiben.

### Diagnose bewusst einschalten

Im Monitor 115200 Baud, LF oder CR/LF: SERIAL ON, PROFILE STATUS, BOOT RAM STATUS, AUDIT STATUS. PROFILE DEVELOPMENT aktiviert Detailzeiten; PROFILE RELEASE schaltet diese ab. SERIAL OFF beendet Anwendungsausgaben. Neustart stellt die Build-Defaults wieder her. Bootloader- oder externe Core-Meldungen sind davon unabhängig.

### Stabilitätsprüfung

Für Live-Audit PROFILE RELEASE, AUDIT START, SERIAL OFF, 30–60 s spielen, ohne Neustart SERIAL ON, AUDIT STOP, AUDIT STATUS. Die Fehlerzähler müssen weiterlaufen. Nicht gemessene Detailwerte sind im Release null, nicht die tatsächliche DSP-Zeit.

### Dank und Lizenz

Ein besonderer Dank gilt Joakim Eriksson. Seine veröffentlichte Arbeit ist die zentrale Grundlage der Synthese-Engine und hat diese Weiterentwicklung erst ermöglicht. Seine präzise Modellierung der digitalen Oszillatoren, der Modulationsarchitektur und des Filters sowie sein offener C-Quellcode verdienen ausdrücklich Anerkennung. RTAL ESQ baut darauf auf und erweitert die Plattform, die Bedienung und die musikalischen Möglichkeiten. Die ursprüngliche Autorenschaft wird nicht durch die Portierung ersetzt. Quellprojekt: https://github.com/joakimeriksson/fm1-esq. Lizenz: GNU General Public License, Version 3.0 (GPL-3.0-only). Der vollständige unveränderte Lizenztext und die vorhandenen Herkunfts- und Rechtshinweise liegen bei. Historische Bezeichnungen in diesen Hinweisen, der Quellen-URL und technischen Dateipfaden sind keine Produktnamen des Releases. Fremde ROM- und private Programmdaten sind nicht Bestandteil der öffentlichen Auslieferung.

## Build

`RTAL_ESQ_V1_0_0_FINAL/RTAL_ESQ_V1_0_0_FINAL.ino`

```cpp
#define RTAL_SERIAL_DEBUG 0
#define RTAL_DSP_PROFILING 0
#define RTAL_GUI_PROFILING 0
#define RTAL_LIBRARY_PROFILING 0
```

Das Diagnoseinterface bleibt absichtlich vorhanden. SERIAL ON wird nur bei ausdrücklicher Wartung verwendet. Kein USB-Host. Keine SD-Formatmigration. Tests in `tests/`, PC-Konverter in `tools/`; für Tests mit privaten Fixtures siehe Tests-README.

Ein besonderer Dank gilt Joakim Eriksson. Seine veröffentlichte Arbeit ist die zentrale Grundlage der Synthese-Engine und hat diese Weiterentwicklung erst ermöglicht. Seine präzise Modellierung der digitalen Oszillatoren, der Modulationsarchitektur und des Filters sowie sein offener C-Quellcode verdienen ausdrücklich Anerkennung. RTAL ESQ baut darauf auf und erweitert die Plattform, die Bedienung und die musikalischen Möglichkeiten. Die ursprüngliche Autorenschaft wird nicht durch die Portierung ersetzt. Quellprojekt: https://github.com/joakimeriksson/fm1-esq.

Lizenz: GNU General Public License, Version 3.0 (GPL-3.0-only). Der vollständige unveränderte Lizenztext und die vorhandenen Herkunfts- und Rechtshinweise liegen bei. Historische Bezeichnungen in diesen Hinweisen, der Quellen-URL und technischen Dateipfaden sind keine Produktnamen des Releases. Fremde ROM- und private Programmdaten sind nicht Bestandteil der öffentlichen Auslieferung.

## Quellstruktur und Erweiterungen

| File | Aufgabe |
|---|---|
| `esq_engine.c` | Integer-Synthese, Stimmen, Filter und Modulation |
| `Board.cpp`, `rtal_splash_rgb565.h` | Display, Touch, SD, startup artwork |
| `rtal_app.cpp`, `rtal_midi.h` | GUI, MIDI, task control |
| `rtal_fx.h`, `rtal_arp.h`, `rtal_morph.h` | FX, clock, morphing |
| `rtal_library_*`, `rtal_presets.h`, `rtal_performance.h` | Library, preset and performance storage |
| `rtal_boot_memory.h`, `rtal_audit.h`, `rtal_usb_brand.h` | Boot safety, audit and USB |

Beim Update zuerst SD-Backup anlegen und den Sketch-Ordner vollständig übernehmen; einzelne Header nicht aus älteren Ständen mischen. Die Startbildfassung wurde am 08.12.2026 auf Zielhardware bestätigt. Die Firmware-ZIP enthält keine privaten ROMs und keine ausführbare Flash-Datei.
