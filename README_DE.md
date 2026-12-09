# RealTimeAudioLab ESQ

**V1.0.0 FINAL · GPL-3.0-only**

[![Release](https://img.shields.io/badge/Release-V1.0.0_FINAL-blue)](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/tag/V1.0.0) [![License](https://img.shields.io/badge/License-GPL--3.0-green)](LICENSE) ![Platform](https://img.shields.io/badge/Platform-ESP32--S3-orange) ![Polyphony](https://img.shields.io/badge/Polyphony-8_voices-blueviolet) ![Audio](https://img.shields.io/badge/Audio-44.1_kHz-blue) ![MIDI](https://img.shields.io/badge/MIDI-DIN_%2F_USB-orange) ![Startup](https://img.shields.io/badge/Startup-Hardware_confirmed-success)

[English](README.md) · [Deutsch](README_DE.md)

Eigenständiger achtstimmiger digitaler Synthesizer mit Touch-Bedienung, umfangreicher Modulation, Wavetable-Morphing, Stereo-SEND-Effekten und einer ausgebauten SD-Klangverwaltung.

![ESQ – Gehäusevisualisierung mit Startbild](images/34_RTAL_ESQ_Enclosure.png)

*Abb. 34 — ESQ – Gehäusevisualisierung mit Startbild.*


## Downloads — V1.0.0 FINAL

| Datei | Inhalt |
| --- | --- |
| [**RTAL_ESQ_V1_0_0_FINAL.zip**](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_V1_0_0_FINAL.zip) | Vollständiger Arduino-Quellcode mit hardwarebestätigtem Startbild; kein Flash-Binary. |
| [**RTAL_ESQ_SD_CARD_V1_0_0.zip**](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_SD_CARD_V1_0_0.zip) | SD-Struktur, 128 eigene ESQ-Programme, optionale Beispiele und Anleitungen. |

[**Offizielles Release und Release Notes**](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/tag/V1.0.0)

> [!IMPORTANT]
> Private ROM-Dateien sind nicht enthalten. Gültiges ROM B ist für die erweiterten Library-Funktionen und dynamisches Wavetable-Morphing erforderlich (SINGLE). Die private Bibliothek `ORIGINAL.RLB` ist separat und nur für ORIGINAL erforderlich. Siehe [SD-Karten-Anleitung](sdcard_content/README_DE.md) vor der Installation.

## Highlights und RealTimeAudioLab-Entwicklung

| Bereich | ESQ |
| --- | --- |
| Synthese | 8 Stimmen, 3 Oszillatoren pro Stimme, 4 Hüllkurven und 3 LFOs |
| Klanggestaltung | USER-Wellen, Wavetable-Morphing, resonantes Filter, DCA/PAN |
| Effekte | Chorus, Flanger, Phaser, Delay, FDN und Shimmer; parallele Stereo-Sends |
| Performance | SINGLE, SPLIT, LAYER, MULTI; Arpeggiator und Clock-Sync |
| MIDI | DIN und USB Device, MIDI Learn, 9 CC-Pages, 185 Parameterziele |
| Klangverwaltung | 128 eigene Programme, Suche, Favoriten, UNIQUE und USER-Speicher |
| Plattform | Dual-Core ESP32-S3, 480 × 272 Touch, PSRAM, I²S mit 44,1 kHz |

Unsere Entwicklungsarbeit umfasst die Plattformintegration, Echtzeitarchitektur, Touch-GUI, Effekte, Performance-Verwaltung, MIDI-Erweiterungen, Speicheroptimierung und Klangbibliothek. Die [DSP-Dokumentation](docs/DSP_Architecture_DE.md) beschreibt Architektur und Messungen. Der Referenzbenchmark V0.9C FIX1 erreichte 32/32 Fälle ohne gemeldete Deadline-Verletzung; maximal 5.420 µs bei 5.804 µs Blockbudget. Die Startbildfassung wurde am 08.12.2026 auf Hardware bestätigt, ohne neue separate Benchmarkmessung.

## Dank und Herkunft

Ein besonderer Dank gilt **Joakim Eriksson**. Ohne seine veröffentlichte Synthese-Engine und die sorgfältige Modellierung von Oszillatoren, Modulation und Filter wäre ESQ in dieser Form nicht möglich gewesen. Seine Arbeit bildet die Grundlage; RealTimeAudioLab verantwortet die Plattformintegration, Bedienung und Erweiterungen. [Quellprojekt](https://github.com/joakimeriksson/fm1-esq).

## Dokumentation

| Dokument | PDF | Markdown |
| --- | --- | --- |
| Benutzerhandbuch DE | [PDF](docs/RTAL_ESQ_Manual_DE_V1_0_0.pdf) | [Markdown](docs/User_Guide_DE.md) |
| DSP DE | [PDF](docs/RTAL_ESQ_DSP_Architecture_DE_V1_0_0.pdf) | [Markdown](docs/DSP_Architecture_DE.md) |
| Benutzerhandbuch EN | [PDF](docs/RTAL_ESQ_Manual_EN_V1_0_0.pdf) | [Markdown](docs/User_Guide_EN.md) |
| DSP EN | [PDF](docs/RTAL_ESQ_DSP_Architecture_EN_V1_0_0.pdf) | [Markdown](docs/DSP_Architecture_EN.md) |

[MIDI XLSX](docs/midi/RTAL_ESQ_MIDI_V1_0_0.xlsx) · [MIDI PDF](docs/midi/RTAL_ESQ_MIDI_V1_0_0.pdf) · [MIDI CSV](docs/midi/MIDI_IMPLEMENTATION_CHART.csv) · [Firmware](firmware/README_DE.md) · [SD](sdcard_content/README_DE.md) · [Hardware](schematic/README.md#deutsch) · [Release Notes](RELEASE_NOTES.md) · [Validation](docs/validation/README.md)

## Inhaltsverzeichnis

- [01 | Überblick und Einstieg](#01--überblick-und-einstieg)
- [02 | Plattform, Installation und Update](#02--plattform-installation-und-update)
- [03 | Anschlüsse und Sicherheit](#03--anschlüsse-und-sicherheit)
- [04 | Navigation und Klanggestaltung](#04--navigation-und-klanggestaltung)
- [05 | Modulation, Wellen und Morphing](#05--modulation-wellen-und-morphing)
- [06 | Stereo-Effekte und Pegelstruktur](#06--stereo-effekte-und-pegelstruktur)
- [07 | Arpeggiator, Clock und Performances](#07--arpeggiator-clock-und-performances)
- [08 | Presets, Bibliotheken und Backup](#08--presets-bibliotheken-und-backup)
- [09 | MIDI-Steuerung und SysEx](#09--midi-steuerung-und-sysex)
- [10 | Fehlerdiagnose und Release-Betrieb](#10--fehlerdiagnose-und-release-betrieb)
- [11 | Entwicklung und Validierung](#11--entwicklung-und-validierung)

## 01 | Überblick und Einstieg

RTAL ESQ ist ein achtstimmiger digitaler Synthesizer mit drei Oszillatoren je Stimme, komplexer Modulation, Wavetable-Morphing, Stereo-SEND-Effekten, Performance-Modi und SD-gestützter Klangverwaltung. Die Oberfläche ist auf unmittelbare Bedienung am Touchdisplay ausgelegt.

### Schnellstart

SD-Karte und bestehende USER-Daten sichern. Gerät mit dem passenden Audioausgang und MIDI-Eingang verbinden. Nach dem Start auf MAIN den ROM-Modus und SINGLE prüfen. F032 als Referenzklang laden, mit MIDI-Kanal 1 anspielen und die Lautstärke am Abhörsystem zunächst niedrig einstellen. Der 8 NOTE TEST erzeugt einen internen Test; PANIC beendet aktive Noten.

![MAIN – zentrale Navigation](images/32_RTAL_ESQ_MAIN.png)

*Abb. 32 — MAIN – zentrale Navigation.*

![MAIN – Betriebszustand](images/11_RTAL_ESQ_Main.png)

*Abb. 11 — MAIN – Betriebszustand.*

### Klangquellen

FACTORY F000–F039 und USER U000–U127 sind direkt adressierbar. R000–R127 bilden die eigene Klangbibliothek. Eine separat vorbereitete private Bibliothek kann bis zu 4.498 kompatible Programme bereitstellen. ROM A umfasst 32 native Wellen; ROM B 75 native und mit Erweiterungen bis zu 99 Wellen. Die erweiterte Bibliothek benötigt gültiges ROM B und SINGLE.

### Lesehinweis

Die Fotos sind Aufnahmen des Entwicklungsstands unmittelbar vor V1.0.0. Ihre sichtbaren Versionsnummern und beispielhaften Parameterwerte sind keine Final-Voreinstellungen. Bedienelemente können abhängig von Modus und Auswahl eingeschränkt sein.

### Startbild und Gehäuse

Das freigegebene Motiv „RealTimeAudioLab 2026 ESQ“ wird als 480 × 272 Pixel großes RGB565-Bild in der Firmware gespeichert (261.120 Byte Bilddaten). Die Ausgabe erfolgt nach der LCD-Initialisierung vor dem Einschalten der Hintergrundbeleuchtung; ein zusätzlicher Vollbildpuffer oder eine SD-Datei ist nicht erforderlich. Der Übergang zur GUI erfolgt ohne künstliche Wartezeit. Das Gehäusebild ist eine Visualisierung, kein Nachweis eines Hardwaretests.
![ESQ – eingebettetes Startmotiv](images/33_RTAL_ESQ_Startbild.png)

*Abb. 33 — ESQ – eingebettetes Startmotiv.*


### Abnahme

Die Firmware basiert auf der am 08.12.2026 auf Hardware geprüften V0.9C FIX1. V1.0.0 aktualisiert die Versionskennungen und integriert das ausgewählte Startmotiv; DSP-, Speicher- und MIDI-Algorithmen bleiben unverändert. RTAL bestätigte die Final-Fassung mit Startbild am 08.12.2026 auf Hardware. Die USB-Namensdeskriptoren und die CDC-Diagnose sind auf FIX1 bestätigt; Windows-Anzeige, bidirektionales USB-MIDI, physischer SysEx-Rundlauf und ein vollständiger stummer Live-Audit sind noch nicht separat belegt. Keine Garantie für beliebige Lastzustände.

## 02 | Plattform, Installation und Update

Die Firmware ist ein Arduino-Quellcodeprojekt. Ein fertiges Flash-Binary wird nicht mitgeliefert. Die folgende Konfiguration entspricht der erprobten Zielplattform.

### Installation

Arduino IDE 2.3.10 mit ESP32 Core 3.3.11 installieren. Die Bibliotheken LVGL 8.4.0, Arduino_GFX 1.6.7 und TAMC_GT911 1.0.2 verwenden. Den inneren, gleichnamigen Sketch-Ordner öffnen. Bestehende SD- und NVS-Daten nicht löschen; insbesondere keine vollständige Flash-Löschung für ein normales Update auswählen.

### USB-Start

USB Mode = USB-OTG (TinyUSB). USB CDC On Boot, MSC On Boot und DFU On Boot jeweils Disabled. Die Firmware registriert CDC und MIDI selbst vor USB.begin(). Bei falschen Boot-Einstellungen greift ein Compile-Schutz. Core Debug Level = None. Nach Upload kann sich der COM-Port ändern; falls nötig BOOT halten, RESET kurz betätigen und BOOT loslassen, sofern die Hardware diese Tasten besitzt.

### SD-Karte

Das [SD-Karten-ZIP](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_SD_CARD_V1_0_0.zip) entpacken und nur `RTAL_ESQ/` in die Kartenwurzel kopieren; bestehende Dateien erhalten. Rechtmäßig vorhandene ROM-Dateien separat bereitstellen; `ORIGINAL.RLB` ist optional für die ORIGINAL-Bibliothek. Siehe [SD-Karten-Anleitung](sdcard_content/README_DE.md). Eine Bibliotheksdatei muss vollständig validierbar sein; eine unvollständige Kopie wird nicht als fertiger Cache veröffentlicht.

| Einstellung | Wert |
| --- | --- |
| Board | ESP32S3 Dev Module / JC4827W543 |
| CPU / Flash / PSRAM | 240 MHz / 4 MB / OPI 8 MB |
| Partition | Huge APP |
| Audio | 44.100 Hz, 256 Frames, 32-bit Stereo I2S |
| USB | OTG; alle automatischen USB-Boot-Klassen aus |

## 03 | Anschlüsse und Sicherheit

Die Pinbelegung stammt aus dem Firmware-Quellcode, nicht aus einem neu erstellten Schaltplan. Vor dem Verdrahten Versorgung trennen. 3,3-V-Logikpegel beachten; die MIDI-DIN-Beschaltung benötigt geeignete Empfangs- und Sendeschaltungen.

### Audio

BCLK, LRCK und DOUT verbinden; gemeinsame Masse und geeignete Versorgung des DAC sicherstellen. Kein MCLK aus dieser Firmware. Stereo-I2S arbeitet im Philips-Format mit 32 Bit je Kanal. Audioausgang nicht mit einem Lautsprecherausgang verwechseln.

### Display und SD

GPIO5 dient der deterministischen Display-Reset-Sequenz. Der Code setzt einen vorhandenen 10-kΩ-Pull-up nach 3,3 V, 1 µF nach GND und eine optionale 220-Ω-Verbindung zum Resetknoten voraus. Nicht ohne Prüfung der Board-Revision nachrüsten. Siehe [Hardware-Dokumentation](schematic/README.md#deutsch).

### Definierter Display-Reset

Die bereitgestellte Plattformnotiz beschreibt R25 entfernen, GPIO5 über 220 Ω mit RSTI (R10/C35) verbinden; 10 kΩ und 1 µF bleiben bestückt. Die Firmware zieht GPIO5 als Open-Drain 50 ms auf LOW, gibt ihn frei und wartet 150 ms. R20–R23 sind eine separate Erweiterungsoption und nicht für den Reset erforderlich. Platinenrevision und Verbindungen vor dem Einschalten prüfen. Die Originalunterlagen liegen in `schematic/`.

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

## 04 | Navigation und Klanggestaltung

Die Hauptnavigation enthält MAIN, OSC, DCA, FILTER, ENV, LFO und MODES. Die Pfeile führen durch Unterseiten. MAIN öffnet PRESETS, GLOBAL, PERFORMANCE, FX, ARP, WT und LIBRARY. Der Statusbereich zeigt aktuelle Auswahl, MIDI-Page und Betriebszustand.

### OSC 1–3

COARSE bestimmt die Tonhöhe in Halbtonschritten, FINE die Feinabstimmung, WAVE die Wellen-ID. Zwei Tonhöhenmodulationen pro Oszillator besitzen Quelle und vorzeichenbehaftete Tiefe. Wellenanzeige und ROM-Information geben Orientierung. Für einen Grundklang einen Oszillator aktivieren, weitere bei Bedarf mit Intervallen oder Verstimmung ergänzen.

OSC 1 ist ein sinnvoller Ausgangspunkt: WAVE wählen, COARSE/FINE einstellen und die beiden Tonhöhenmodulationen zunächst deaktivieren.

![OSC 1 – Welle und Tonhöhe](images/31_RTAL_ESQ_OSC_1.png)

*Abb. 31 — OSC 1 – Welle und Tonhöhe.*

OSC 2 ergänzt den ersten Oszillator mit einer zweiten Welle, Intervall oder leichter Verstimmung. HARD SYNC und AM ändern die Interaktion der beiden Oszillatoren.

![OSC 2 – Welle und Tonhöhe](images/30_RTAL_ESQ_OSC_2.png)

*Abb. 30 — OSC 2 – Welle und Tonhöhe.*

OSC 3 kann eine weitere harmonische Komponente hinzufügen. Sein DCA-Pegel entscheidet, wie stark diese Komponente im Mix erscheint.

![OSC 3 – Welle und Tonhöhe](images/29_RTAL_ESQ_OSC_3.png)

*Abb. 29 — OSC 3 – Welle und Tonhöhe.*

### DCA 1–4 und PAN

DCA 1–3 kontrollieren Pegel, OUTPUT und zwei Amplitudenmodulationen je Oszillator. DCA 4 bestimmt den abschließenden Hüllkurveneinfluss; PAN und PAN MOD verteilen das Signal im Stereobild. Für einen klaren Test zunächst die übrigen Oszillatoren ausblenden und Pegel langsam erhöhen.

Die DCA-Seiten erlauben unabhängige Amplitudenmodulationen. Ein bipolarer Modulationswert kann den Grundpegel erhöhen oder reduzieren; die verfügbaren Pegelgrenzen bleiben wirksam.

![DCA 1 – Pegel und Modulation](images/28_RTAL_ESQ_DCA_1.png)

*Abb. 28 — DCA 1 – Pegel und Modulation.*

![DCA 2 – Pegel und Modulation](images/27_RTAL_ESQ_DCA_2.png)

*Abb. 27 — DCA 2 – Pegel und Modulation.*

![DCA 3 – Pegel und Modulation](images/26_RTAL_ESQ_DCA_3.png)

*Abb. 26 — DCA 3 – Pegel und Modulation.*

![DCA 4 – Ausgangspegel und Panorama](images/25_RTAL_ESQ_DCA_4_Pan.png)

*Abb. 25 — DCA 4 – Ausgangspegel und Panorama.*

### FILTER

CUTOFF, RESONANCE und KEY TRACK formen den Klang. Zwei Modulationsquellen und bipolare Tiefen ermöglichen dynamische Filterverläufe. Bei stärkerer Resonanz und hohen Oszillatorpegeln Headroom beachten.

![FILTER – Cutoff und Modulation](images/24_RTAL_ESQ_Filter.png)

*Abb. 24 — FILTER – Cutoff und Modulation.*

### ENV 1–4

Je Hüllkurve drei Levels und vier Zeiten; die zweite Unterseite enthält Velocity- und Key-Einflüsse, VEL EXP und REL 2. ENV4 ist insbesondere für den Ausgangspegel wichtig. Eine grafische Kurve dient als Parameterübersicht, nicht als gemessene Zeitachse.

ENV 1: zunächst die drei Pegel und vier Zeiten einstellen, dann im Zielparameter ENV 1 als Quelle auswählen. Eine Kurve allein verändert den Klang noch nicht, solange kein Ziel zugewiesen ist.

![ENV 1 – Pegel und Zeiten](images/23_RTAL_ESQ_ENV_1_Level_Time.png)

*Abb. 23 — ENV 1 – Pegel und Zeiten.*

![ENV 1 – Velocity und Keyboard](images/22_RTAL_ESQ_ENV_1_Velocity_Key.png)

*Abb. 22 — ENV 1 – Velocity und Keyboard.*

ENV 2 eignet sich beispielsweise für eine zweite, unabhängige Kontur am Filter oder an einem Oszillator. Die Velocity-Seite beeinflusst die Reaktion auf die Spielstärke.

![ENV 2 – Pegel und Zeiten](images/21_RTAL_ESQ_ENV_2_Level_Time.png)

*Abb. 21 — ENV 2 – Pegel und Zeiten.*

![ENV 2 – Velocity und Keyboard](images/20_RTAL_ESQ_ENV_2_Velocity_Key.png)

*Abb. 20 — ENV 2 – Velocity und Keyboard.*

ENV 3 kann einen zeitlich abweichenden Pegel- oder Tonhöhenverlauf erzeugen. KEY TIME verändert die Zeitreaktion über die Tastatur.

![ENV 3 – Pegel und Zeiten](images/19_RTAL_ESQ_ENV_3_Level_Time.png)

*Abb. 19 — ENV 3 – Pegel und Zeiten.*

![ENV 3 – Velocity und Keyboard](images/18_RTAL_ESQ_ENV_3_Velocity_Key.png)

*Abb. 18 — ENV 3 – Velocity und Keyboard.*

ENV 4 ist für die abschließende Amplitudenformung besonders wichtig. Sustain und Release bestimmen den gehaltenen Klang und das Ausklingen; lange Releases verbrauchen Stimmen bis zum Ende der Hüllkurve.

![ENV 4 – Pegel und Zeiten](images/17_RTAL_ESQ_ENV_4_Level_Time.png)

*Abb. 17 — ENV 4 – Pegel und Zeiten.*

![ENV 4 – Velocity und Keyboard](images/16_RTAL_ESQ_ENV_4_Velocity_Key.png)

*Abb. 16 — ENV 4 – Velocity und Keyboard.*

## 05 | Modulation, Wellen und Morphing

Drei LFOs, vier Hüllkurven, Keyboard-, Velocity- und MIDI-Quellen ermöglichen eine umfassende Synthese. Klangparameter sind überwiegend diskret und werden in den ursprünglichen Programmdaten gespeichert.

### LFO und MODES

LFO 1–3 bieten FREQUENCY, WAVE, LEVEL 1/2, DELAY, LEVEL MOD, RESET und HUMAN. MODES umfasst HARD SYNC, AM, MONO, GLIDE, VOICE REUSE, ENV RESET, OSC RESET und ENV CYCLE. HARD SYNC setzt die Phase des zweiten Oszillators durch den ersten zurück; AM verwendet dessen Signal zur Amplitudenmodulation.

LFO 1 kann zum Beispiel für Vibrato eingesetzt werden: eine Tonhöhenmodulation mit geringer Tiefe und langsamer Frequenz wählen.

![LFO 1 – Frequenz und Modulation](images/15_RTAL_ESQ_LFO_1.png)

*Abb. 15 — LFO 1 – Frequenz und Modulation.*

LFO 2 kann unabhängig eine andere Frequenz, Welle oder Verzögerung erhalten, etwa für eine Filterbewegung.

![LFO 2 – Frequenz und Modulation](images/14_RTAL_ESQ_LFO_2.png)

*Abb. 14 — LFO 2 – Frequenz und Modulation.*

LFO 3 kann beispielsweise PAN oder einen DCA modulieren. Die drei LFOs sind keine fest verdrahteten Effekte; ihre Ziele ergeben sich aus der Modulationszuordnung.

![LFO 3 – Frequenz und Modulation](images/13_RTAL_ESQ_LFO_3.png)

*Abb. 13 — LFO 3 – Frequenz und Modulation.*

![MODES – Synthese- und Stimmenoptionen](images/12_RTAL_ESQ_Modes.png)

*Abb. 12 — MODES – Synthese- und Stimmenoptionen.*

### USER-Wellen

ROM B erweitert die native Wellenliste: IDs 75–82 sind interne Ergänzungen, 83–98 entsprechen W00–W15. Fehlende USER-Dateien sind nicht automatisch Ersatzwellen. Eine Einperioden-WAV-Datei in PCM16 mono (32–8192 Samples) wird am PC in ein RTW konvertiert. Nach Kopie und Neustart im OSC WAVE auswählen.

### WT – Wavetable Morph

WT öffnen, OSC wählen, STATIC/WAVETABLE und TABLE 0–7 wählen, Position 0–127, MOD SOURCE und DEPTH −63…+63 einstellen. Vier interne und bis zu vier USER-Tabellen stehen bereit. Eine USER-Tabelle besitzt 2–16 Einperioden-Frames; die Firmware bereitet 128 Positionen im PSRAM auf. Dynamisches Morphing ist auf ROM B/SINGLE beschränkt.

![WT – Wavetable-Morphing](images/04_RTAL_ESQ_Wavetable_Morph.png)

*Abb. 04 — WT – Wavetable-Morphing.*

### Beispiel

R064 PULSMO laden. OSC1-Morphing ist aktiv. POSITION langsam verändern und danach eine Modulationsquelle mit moderater positiver Tiefe zuweisen. Für dauerhafte Änderungen COPY USER, anschließend SAVE AS in einen gesicherten USER-Slot verwenden.

**Praxis:** Zunächst den trockenen Klang ohne Effekte einstellen. Danach eine einzige Modulationsquelle zuweisen, Tiefe erhöhen und wieder auf null setzen. Erst danach weitere Quellen ergänzen. So lassen sich Änderungen eindeutig zuordnen.

## 06 | Stereo-Effekte und Pegelstruktur

Die Effektsektionen arbeiten parallel hinter der Stimmenmischung. EFX SEND dosiert die Effektanregung; der ursprüngliche trockene Signalpfad wird nicht durch einen Dry/Wet-Crossfade abgeschwächt. Die FX-Einstellungen gelten global.

### MOD FX

ALGO wählt Chorus, Flanger oder Phaser; beim Phaser sind vier oder sechs Stufen verfügbar. RATE, DEPTH, BASE/CENTER, FEEDBACK, WIDTH und EFX SEND bestimmen den Modulationseffekt. Für einen moderaten Klang zunächst niedrige Rückkopplung wählen.

ALGO ist der zentrale Auswahlpunkt für die Modulations- und Reverb-Algorithmen; die Detailseiten steuern die jeweils aktiven Parameter.

![FX – Algorithmuswahl](images/06_RTAL_ESQ_FX_Algorithms.png)

*Abb. 06 — FX – Algorithmuswahl.*

![FX – Chorus](images/09_RTAL_ESQ_FX_Chorus.png)

*Abb. 09 — FX – Chorus.*

### DELAY

Stereo oder Ping-Pong; TIME, FEEDBACK, DAMPING, WIDTH und EFX SEND. DELAY SYNC verwendet die Clock-Teilung; bei externem Clock-Ausfall wird die Zeit nach der implementierten Fallback-Logik bestimmt. Sehr lange synchronisierte Zeiten werden durch den Delay-Puffer begrenzt.

![FX – Stereo-Delay](images/08_RTAL_ESQ_FX_Delay.png)

*Abb. 08 — FX – Stereo-Delay.*

### REVERB

FDN oder Shimmer +12, +7, −12 sowie Dual +12/+7. SIZE, DECAY, DAMPING, PRE DELAY, DIFFUSION, MODULATION, WIDTH und EFX SEND; SHIMMER FB auf der ALGO-Seite. Lange Tails und hohe Rückkopplung bei acht Stimmen stellen hohe DSP-Anforderungen.

![FX – FDN-Reverb](images/07_RTAL_ESQ_FX_FDN_Reverb.png)

*Abb. 07 — FX – FDN-Reverb.*

### Headroom

Auf MAIN den Headroom 0/−1/−3/−6 dB passend zum Programm wählen. Bei mehreren Sends und maximalen Pegeln kann die Summe höher als der trockene Bus sein. BYPASS und SEND=0 sind unterschiedliche Zustände: Der Send beendet die Anregung, vorhandene Tails können auslaufen. Im normalen Spiel bei hörbarer Übersteuerung zuerst Pegel, Sends oder Headroom korrigieren.

**Praxis:** Bei gehaltenen Akkorden zunächst einen Send nach dem anderen aktivieren. Bei Pegelspitzen HEADROOM reduzieren; bei Lastproblemen zuerst Shimmer/Feedback und andere Effekte reduzieren.

## 07 | Arpeggiator, Clock und Performances

Die acht Stimmen sind ein gemeinsames Ressourcenbudget. Performance-Modi erhöhen nicht die physische Polyphonie. Globale FX wirken auf den gemischten Ausgang.

### ARP

ARP ON, Clock Source INT/DIN/USB, Pattern UP/DOWN/UP-DOWN/PLAYED/RANDOM, sieben Teilungen, Oktaven 1–4, GATE 10–100 %, SWING 50–75 %, HOLD und internes Tempo 40–300 BPM. Clock Out OFF/DIN/USB/BOTH; interne Clock sendet F8, FA, FC. Externe Clock verarbeitet F8, FA, FB, FC. ARP arbeitet in SINGLE.

![ARP – Clock und Delay-Sync](images/05_RTAL_ESQ_ARP_Clock_Delay_Sync.png)

*Abb. 05 — ARP – Clock und Delay-Sync.*

### Tempo-Sync-Delay

Auf der ARP-/DELAY-Seite DELAY SYNC aktivieren, DIV wählen. Zehn Teilungen einschließlich punktierter Werte und Triolen. Intakte MIDI-Clock bzw. INT BPM einstellen. START/STOP steuern den Transport; neue Akkorde und HOLD nach musikalischem Bedarf ausprobieren.

### Performance

SINGLE nutzt einen Klang. SPLIT verteilt zwei Parts über einen Splitpunkt. LAYER spielt zwei Parts gemeinsam; acht Gesamtstimmen ergeben typischerweise vier gleichzeitig gehaltene Tasten. MULTI nutzt bis zu acht Parts mit Kanal, Lautstärke, Transposition und Tastaturbereich. Factory/USER-Presets zuweisen; direkte Library-Programme zuerst COPY USER.

![PERFORMANCE – Parts](images/10_RTAL_ESQ_Performance_Parts.png)

*Abb. 10 — PERFORMANCE – Parts.*

### Speichern

PERFORMANCE-Slot P000–P127 wählen, Part-Konfiguration bearbeiten, SAVE ausführen. LOAD stellt die gespeicherten Parts und globalen Erweiterungen wieder her. Nicht gespeicherte Änderungen sind beim Neustart nicht garantiert erhalten. Der A/B-Mechanismus schützt gegen eine beschädigte jüngere Generation.

## 08 | Presets, Bibliotheken und Backup

FACTORY und beide Library-Quellen sind schreibgeschützt. USER und Performances sind die Arbeitsbereiche. Alle Adressen sind nullbasiert.

### PRESETS

BANK wählt FACTORY/USER, SLOT −/+ wählt den Zielplatz. LOAD ruft auf. SAVE AS speichert das aktive Programm samt FXE in USER; NAME legt den sechsstelligen Namen fest. Bei belegten Zielplätzen die erforderliche Bestätigung beachten. Nach stabiler Leerlaufphase speichert die Firmware die letzte Auswahl in NVS.

![PRESETS / SysEx – Import und Export](images/03_RTAL_ESQ_Preset_SysEx.png)

*Abb. 03 — PRESETS / SysEx – Import und Export.*

### LIBRARY

ORIGINAL/RTAL wählen; BANK und PREV/NEXT navigieren. ADV bietet Suche (bis sechs Zeichen), Kategorie, A–Z oder Originalreihenfolge, UNIQUE, Favoriten und QUICK LOAD. Kategorien sind namensbasiert, nicht aus dem Audiosignal bestimmt. UNIQUE vergleicht alle 102 Basisbytes einschließlich Name. Favoriten sind je Bibliothek separat; beim Indexaufbau warten, keine Noten halten.

![RTAL Sound Library – Browser und Suche](images/02_RTAL_ESQ_RTAL_Sound_Library.png)

*Abb. 02 — RTAL Sound Library – Browser und Suche.*

### COPY USER

Aktuell geladenes Library-Programm in einen freien USER-Slot kopieren, anschließend den USER-Slot laden. Bei R-Programmen werden FXE/Morphing mitgespeichert. MAIN-Pfeile folgen der Originaladressreihenfolge, nicht dem aktuell gefilterten Suchergebnis.

### Cache und Backup

Die beiden Bibliotheken werden beim Start vollständig validiert und in PSRAM gecacht. Austausch von Bibliotheksdateien nur bei ausgeschaltetem Gerät oder mit bewusstem Cache-Reload im Diagnosebetrieb. SD-Verzeichnisse PRESETS, PERFORM, WAVES, WAVETABLES und LIBRARY einschließlich Favoriten vollständig sichern. Eine beschädigte aktive Generation wird soweit möglich durch die andere gültige Generation ersetzt.

## 09 | MIDI-Steuerung und SysEx

DIN und USB-MIDI Device verwenden dieselbe musikalische Implementierung. Standardkanal 1, Pitch-Bend-Bereich standardmäßig zwei Halbtöne. Im MULTI-Modus gelten Part-Kanäle. Alle MIDI-Werte sind Rohwerte 0–127; Controller können 1-basierte Programmnamen anzeigen.

### CC15 und CC32

CC15=0–8 selektiert die MIDI-Pages exakt. 9–11 keine Aktion; 12 toggelt B2 ORIGINAL/RTAL einmal beim Eintritt in diesen Wert je Port; 0–11 reaktivieren das Toggle; 13–127 ignoriert. CC32 bleibt Bank Select. Die B2-Auswahl ist global, die Bank-Latches sind portbezogen.

### MIDI Learn

GLOBAL öffnen, TARGET wählen, LEARN aktivieren und den gewünschten nicht reservierten CC bewegen. Eine bestehende Zuweisung kann ersetzt werden. CLEAR PAGE / RESET DEFAULT CC nur bewusst verwenden; die Zuordnungen werden gespeichert. Die neun Pages haben getrennte Mappings. CC22/26 auf Page 0 verwenden Eingangswerte 4–105; andere Default-Zuordnungen 0–127.

![GLOBAL / MIDI Learn](images/01_RTAL_ESQ_Global_MIDI_Learn.png)

*Abb. 01 — GLOBAL / MIDI Learn.*

### SysEx

OUT 1 SD erzeugt OUT_SINGLE.SYX (210 B); OUT 40 SD ab FACTORY Slot 0 erzeugt OUT_BANK.SYX (8.166 B). Vorhandene Exportdateien werden nicht überschrieben. Importdatei als SYSEX/IMPORT.SYX ablegen, READ SD lädt in die Inbox, IMPORT schreibt ab ausgewähltem USER-Slot; eine 40er-Bank benötigt Startslot 0–88. Backup vor Import. DIN/USB-Dumps sind ebenfalls vorgesehen.

### Grenzen

SysEx enthält nur Basisprogramme, keine FXE-, Morph-, Performance- oder USER-Wave-Erweiterungen. Nicht kompatible Wellen oder Morphing werden beim Export abgelehnt. Für vollständige Sicherung die SD-Dateien kopieren. Die separate MIDI-Referenz enthält alle 185 Targets, Standardnachrichten und 119 Page-Zuordnungen.

| CC32 | Program Change |
| --- | --- |
| 0 | FACTORY 0–39 |
| 1 | USER 0–127, belegt |
| 2 | B2: ORIGINAL 0–39 / RTAL 0–127 |
| 3–114 | L001–L112, Slot 0–39 belegt |
| 115–127 | ignoriert |

## 10 | Fehlerdiagnose und Release-Betrieb

Die Release-Firmware startet ohne serielle Anwendungsausgaben und ohne detailliertes Profiling. Audio-Schutzmechanismen bleiben aktiv. Die serielle CDC-Schnittstelle bleibt für gezielt aktivierte Diagnosen und MIDI-unabhängige Wartung vorhanden.

### Typische Probleme

Kein Ton: ROM-Modus, Audioverkabelung, Kanal, MAIN/PANIC und Pegel prüfen. FX NO RAM: Boot-RAM-Diagnose abrufen, nicht durch Absenken der Sicherheitsreserve umgehen. Keine Bibliothek: korrekten SD-Pfad, ROM B, SINGLE und Dateiintegrität prüfen. Kein USB-MIDI: OTG-Modus und deaktivierte Boot-Klassen prüfen. Bei Firmware-Update keine privaten ROM-Dateien überschreiben.

### Diagnose bewusst einschalten

Im Monitor 115200 Baud, LF oder CR/LF: SERIAL ON, PROFILE STATUS, BOOT RAM STATUS, AUDIT STATUS. PROFILE DEVELOPMENT aktiviert Detailzeiten; PROFILE RELEASE schaltet diese ab. SERIAL OFF beendet Anwendungsausgaben. Neustart stellt die Build-Defaults wieder her. Bootloader- oder externe Core-Meldungen sind davon unabhängig.

### Stabilitätsprüfung

Für Live-Audit PROFILE RELEASE, AUDIT START, SERIAL OFF, 30–60 s spielen, ohne Neustart SERIAL ON, AUDIT STOP, AUDIT STATUS. Die Fehlerzähler müssen weiterlaufen. Nicht gemessene Detailwerte sind im Release null, nicht die tatsächliche DSP-Zeit.

### Dank und Lizenz

Ein besonderer Dank gilt Joakim Eriksson. Seine veröffentlichte Arbeit ist die zentrale Grundlage der Synthese-Engine und hat diese Weiterentwicklung erst ermöglicht. Seine präzise Modellierung der digitalen Oszillatoren, der Modulationsarchitektur und des Filters sowie sein offener C-Quellcode verdienen ausdrücklich Anerkennung. RTAL ESQ baut darauf auf und erweitert die Plattform, die Bedienung und die musikalischen Möglichkeiten. Die ursprüngliche Autorenschaft wird nicht durch die Portierung ersetzt. Quellprojekt: https://github.com/joakimeriksson/fm1-esq. Lizenz: GNU General Public License, Version 3.0 (GPL-3.0-only). Der vollständige unveränderte Lizenztext und die vorhandenen Herkunfts- und Rechtshinweise liegen bei. Historische Bezeichnungen in diesen Hinweisen, der Quellen-URL und technischen Dateipfaden sind keine Produktnamen des Releases. Fremde ROM- und private Programmdaten sind nicht Bestandteil der öffentlichen Auslieferung.

## 11 | Entwicklung und Validierung

Die Final-Fassung ist das Ergebnis einer schrittweisen Erweiterung und Messung, nicht einer einzelnen Portierung. Die Entwicklung trennte funktionale Änderungen, Regression und Hardwaretests.

### V0.1–V0.5

Portierung, Touch-Board, I2S- und Task-Architektur; ROM-Integration; Preset-/SysEx-Manager; 30 Default-CCs und MIDI Learn; SINGLE/SPLIT/LAYER/MULTI und Performance-Speicherung.

### V0.6–V0.8

Stereo-SEND-FX und optimierte Speicher-/Bus-Architektur; Chorus/Flanger/Phaser/Delay/FDN/Shimmer; ARP mit Clock und Sync-Delay; USER-Wellen, Morphing, Gain-Konverter, neun MIDI-Pages und exakte Controller-Matrix.

### V0.9

Originalbibliothek, Live-PC, Last Recall; Suchindex, Favoriten, UNIQUE und RTAL Sound Library; PSRAM-Caches und GUI-SRAM-Effizienz; Release-Profil, RAM-Recovery und kontrollierter USB-Start. Messungen zeigten Cache-Lesezeiten im Sub-ms-Mittel und 32/32 Benchmarks in FIX1. Fehler in der späten FX-Reservierung wurden durch frühzeitige Reservierung und PSRAM-Bankverwaltung behoben.

### Validierungsstrategie

Host-Regression prüfte 128 RTAL-Programme in beiden Profilen samplegenau (7.864.320 Stereo-Frames je Profilvergleich und USB-Konfiguration), Library-Records, MIDI-Matrix, A/B-Storage und USB-Mocks. Hardwaretests belegen nur den jeweils ausgeführten Umfang. V1.0.0 übernimmt den bewährten Code mit neuen Versionskennungen und eingebettetem Startmotiv; keine neuen DSP-Funktionen.


[LICENSE](LICENSE) · [Herkunfts- und Rechtshinweise im Firmware-ZIP](https://github.com/RealTimeAudioLab/RTAL-EAI-020-ESQ-Synthesizer/releases/download/V1.0.0/RTAL_ESQ_V1_0_0_FINAL.zip) (`legal/`)
