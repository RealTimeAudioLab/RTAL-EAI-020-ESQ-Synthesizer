# RTAL ESQ V1.0.0

## 01 | Systemarchitektur

Die Echtzeitarchitektur trennt Audioverarbeitung und nicht zeitkritische Funktionen. Die von Joakim Eriksson veröffentlichte Engine ist die Grundlage; die RTAL-Arbeit integriert und erweitert sie auf der ESP32-S3-Plattform.

### Audio-Core 1

Audio-Task verarbeitet MIDI-/GUI-Kommandos an Blockgrenzen, berechnet Stimmen, Resampling, Effektbus und Output-Konvertierung. 256 Stereo-Frames bei 44.100 Hz ergeben 256 / 44.100 s = 5,80499 ms. Die Diagnose verwendet 5.804 µs als Budget. I2S-DMA ist separat; write_peak_us ist nicht als zusätzlicher Render-Peak zu addieren.

### Core 0

GUI/MIDI-Tasks, Touch, SD- und Library-Operationen. Queues und Snapshots bilden die Übergabe zwischen den Tasks. Audio besitzt die Synthesezustände. PSRAM hält umfangreiche Bibliotheks- und Bankdaten; keine SD-Dateioperationen im Samplepfad.

### Signalfluss

MIDI/Touch → blockbezogene Kommandos → Stimmenzuordnung → drei Oszillatoren → DCA/Modulation → resonanter Filter → Ausgangs-DCA/PAN → Stereo-Summe → Resampling → parallele Sends → Master/Headroom/Clipping → I2S. Kontrolldaten werden an definierten Stellen übernommen, nicht über unkontrollierte GUI-Zugriffe auf die Audiostimme.

### Schutz

Frühe RAM-Reservierung, CRC-validierte SD-Dateien, Audio-Deadline-Erkennung, I2S- und Queue-Zähler, priorisierte Displaybus-Nutzung. Bei Release-Profil bleiben die Fehlerzähler aktiv. Detaillierte Stufentimer sind optional.

#### Startbild und Gehäuse

Das freigegebene Motiv „RealTimeAudioLab 2026 ESQ“ wird als 480 × 272 Pixel großes RGB565-Bild in der Firmware gespeichert (261.120 Byte Bilddaten). Die Ausgabe erfolgt nach der LCD-Initialisierung vor dem Einschalten der Hintergrundbeleuchtung; ein zusätzlicher Vollbildpuffer oder eine SD-Datei ist nicht erforderlich. Der Übergang zur GUI erfolgt ohne künstliche Wartezeit. Das Gehäusebild ist eine Visualisierung, kein Nachweis eines Hardwaretests.

## 02 | Digitale Synthese und Modulation

Die Engine modelliert diskrete digitale Oszillatoren und nachgeschaltete klangformende Stufen in Integer-C. Die zugrundeliegenden Tabellen und Parameterformate stammen aus der veröffentlichten Vorarbeit.

### Oszillatoren

24 Oszillatoren über acht Stimmen. Ein Phasenakkumulator wird mit einem quantisierten Frequenzregister fortgeschrieben. Obere Phasenbits adressieren eine 8-Bit-Wellentabelle ohne lineare Sample-Interpolation. Das Ausgangssignal wird mit quantisierten Lautstärkewerten multipliziert. Pitch-Modulation wirkt auf den Phaseninkrementwert, nicht auf den I2S-Takt.

![OSC 1 – Welle und Tonhöhe](../images/31_RTAL_ESQ_OSC_1.png)

*Abb. 31 — OSC 1 – Welle und Tonhöhe.*

### Sync und AM

Hard Sync setzt den zweiten Oszillator beim Periodenende des ersten zurück. AM nutzt das Signal des ersten anstelle eines Pegelwerts des zweiten. Beide Techniken erzeugen obertonreiche Verläufe und unterscheiden sich von einer bloßen Mischung zweier Wellen.

### Filter

Das im Quellcode beschriebene lineare Referenzmodell lautet H(s) = (1+r)/((1+s/G)^4+r). Vier einpolige Stufen mit algebraisch vorberechneter Rückkopplung bilden den resonanten Tiefpass. Die tatsächliche Engine nutzt quantisierte Koeffizienten und weitere Ausgangs-/Übersteuerungsmodellierung; die Gleichung ist eine Modellbeschreibung, keine Behauptung vollständiger Analogidentität.

![FILTER – Cutoff und Modulation](../images/24_RTAL_ESQ_Filter.png)

*Abb. 24 — FILTER – Cutoff und Modulation.*

### Modulation

Vier segmentierte Hüllkurven und drei LFOs pro Stimme, skalierte Steuerquellen und bipolare Modulationstiefen. Steuergrößen werden diskret aktualisiert; Tabellen vermeiden unnötig teure Berechnungen in den inneren Schleifen. Der Code bildet die digitale Charakteristik nach, keine samplegenaue Garantie gegenüber einem physischen historischen Instrument.

![ENV 4 – Pegel und Zeiten](../images/17_RTAL_ESQ_ENV_4_Level_Time.png)

*Abb. 17 — ENV 4 – Pegel und Zeiten.*

![LFO 1 – Frequenz und Modulation](../images/15_RTAL_ESQ_LFO_1.png)

*Abb. 15 — LFO 1 – Frequenz und Modulation.*

## 03 | Wellen, Morphing und Resampling

ROM A unterstützt 32 native Wellen. ROM B erweitert auf 75 native Wellen, acht interne Erweiterungen und 16 USER-Slots. Das Format der Basisprogramme bleibt bei 102 Bytes.

### RTW

Ein USER-Wellenfile besteht aus acht Magic-Bytes, 4096 Sample-Bytes (16 Tonhöhenzonen × 256 Samples) und CRC32, insgesamt 4108 Bytes. Die Offline-Konvertierung erzeugt bandbegrenzte Tabellen für Tonhöhenzonen. Die Synthese nutzt die zur Tonhöhe passende Zone.

### RTM

2–16 Quellframes je Tabelle; Header 8 Bytes, Framecount 1 Byte, n × 4096 Bytes, CRC32 4 Bytes. Beim Boot werden die Quellframes in 128 Morph-Positionen interpoliert. Eine aufbereitete Tabelle benötigt 128 × 4096 = 524.288 Bytes. Vier interne Tabellen benötigen 2 MiB; vier USER-Tabellen erhöhen die Kapazität auf bis zu 4 MiB. Der tatsächliche freie PSRAM begrenzt die Kombination mit anderen Daten.

### Morph-Modulation

Position = begrenzte Summe aus Basisposition und skaliertem Modulationssignal. Die vorbereiteten Positionszeiger werden auf Steuerungsebene aufgelöst. Dadurch entfällt die laufende Interpolation vollständiger Wellentabellen im Samplepfad. Dynamisches Morphing ist für ROM B/SINGLE implementiert.

![WT – Wavetable-Morphing](../images/04_RTAL_ESQ_Wavetable_Morph.png)

*Abb. 04 — WT – Wavetable-Morphing.*

### Resampling

Native Rate ungefähr 38.461,54 Hz (8 MHz / 8 / 26). FIR-basierte Umsetzung auf 44.100 Hz; Koeffizienten möglichst in internem RAM. 32-bit I2S-Output folgt der Ganzzahl-Konvertierung, nicht einer zusätzlichen Float-Synthese. Die Auslegung erhält die native quantisierte Klangstruktur.

## 04 | Parallele FX-Architektur

Alle Effektsektionen erhalten eine gemeinsame trockene Stereoquelle. Die ursprüngliche 32-bit-Summe bleibt unverändert; eine separate begrenzte Injektionsquelle speist die Effekte.

### SEND und Return

Vereinfacht y = dry + wet_mod + wet_delay + wet_reverb. Eingangs-SEND regelt die Anregung. Q15-Multiplikation nutzt ganzzahlige Rundung Richtung null; der Wet-Pfad wird begrenzt und mit Stereobreite sowie Gate versehen. Die Rückkehrverstärkung wurde gegenüber dem ersten Stand verdoppelt (ca. +6 dB), außerhalb der Feedbackschleifen.

### Chorus / Flanger / Phaser

Modulierte Fractional-Delay-Taps mit Q8-Interpolation, LFO-Steuerung und Feedback erzeugen Chorus und Flanger. Ein 4-/6-Stufen-Allpasspfad erzeugt frequenzabhängige Phasenverschiebung für den Phaser. RATE/DEPTH/CENTER werden geglättet; feste Kontrollwerte vermeiden unnötige Updates.

![FX – Algorithmuswahl](../images/06_RTAL_ESQ_FX_Algorithms.png)

*Abb. 06 — FX – Algorithmuswahl.*

![FX – Chorus](../images/09_RTAL_ESQ_FX_Chorus.png)

*Abb. 09 — FX – Chorus.*

### Delay / Reverb

Interleaved Stereo-Delay im PSRAM, gedämpfte Feedbackpfade, Stereo/Ping-Pong. Reverb verwendet ein vierkanaliges Feedback Delay Network mit Diffusionsstufen und Vorverzögerung; Shimmer führt zusätzliche transponierte Rückkopplungssignale über Pitch-Taps ein. Die Rechenpfade werden nach Zustand und ausklingenden Tails spezialisiert.

![FX – Stereo-Delay](../images/08_RTAL_ESQ_FX_Delay.png)

*Abb. 08 — FX – Stereo-Delay.*

![FX – FDN-Reverb](../images/07_RTAL_ESQ_FX_FDN_Reverb.png)

*Abb. 07 — FX – FDN-Reverb.*

### Gain und Speicher

47.104 B schnelle interne FX-Puffer, 262.144 B langsame Stereo-Delay-Puffer im PSRAM. 56 Byte speichern 28 FX-, 13 Rhythmus- und 15 Morph-Parameter. Feste Q15-Gain-Pläne und der optimierte Converter erhalten die bisherige Clipping-Grenze. Master-Gain/Headroom sind vom EFX SEND getrennt.

## 05 | Speicher, Persistenz und Library

Die Release-Architektur priorisiert deterministische Audio-Ressourcen. Große Datenobjekte werden gezielt in PSRAM verschoben, nicht die schnellen FX-Puffer.

### Frühe Reservierung

FX und Benchmark-Engine werden nach ROM/Waves/Morph/Banken, vor weiteren Queue-/GUI-/I2S-Initialisierungen reserviert. Abschlussprüfung nach Cacheaufbau: mindestens 57.344 B interner Heap vor Task-Erstellung. Fehlende Reservierungen werden erneut versucht; bei knappen Ressourcen wird zuerst optionaler Benchmark-Speicher freigegeben.

### PSRAM

USER-Bankpaare 26.368 B + 14.336 B FXE = 40.704 B; Datei-Arbeitspuffer 20.372 B + 8.166 B = 28.538 B. Insgesamt 69.242 B Nutzdaten verlagert. Ein USER-Recall kopiert 102+56 B; kein Zugriff auf gesamte USER-Bänke je Audiosample.

### Bibliotheken

Private RLB: 32-B-Header, 40-B-Verzeichnis/BANK, 112-B-Records; gemessene Datei 508.328 B für 113 Bänke und 4.498 Programme. Eigene RSL: 16-B-Header und 128 × 164 B = 21.008 B. Cache zusammen 529.336 B. CRC- und Strukturvalidierung vor READY, SD-Fallback bei fehlendem Cache; beschädigter Cache-Record wird nicht stillschweigend ersetzt.

![RTAL Sound Library – Browser und Suche](../images/02_RTAL_ESQ_RTAL_Sound_Library.png)

*Abb. 02 — RTAL Sound Library – Browser und Suche.*

### Index und Storage

Indexaufbau inkrementell auf GUI-Core; Sortierung und Filter im PSRAM. A/B-Generation mit CRC und Readback für USER, Performance und Favoriten. Native SysEx-Dumps enthalten lediglich 102-B-Basisprogramme; FXE und Morphing gehören in die SD-Sicherung. NVS speichert globale Einstellungen und letzte stabile Auswahl.

## 06 | Hardware-Messungen und Grenzen

Referenz: V0.9C FIX1, Protokoll 08.12.2026, 32 Benchmark-Fälle, je 300 Warm-up- und 500 Messblöcke. Der DAC wird während des Benchmarks stummgeschaltet; es handelt sich nicht um 32 Live-Akkordtests.

### Messumfang

16.000 gemessene und 9.600 Warm-up-Blöcke = 25.600 Blöcke bzw. 6.553.600 Stereo-Frames. Acht Stimmen in allen Fällen. Keine Deadline Misses, I2S-Fehler, Clipping oder Safety Yields in der Benchmark-Auswertung. Maximaler Peak inklusive Warm-up 5.420 µs; Reserve 384 µs bzw. 6,62 %. Keine Garantie für jede Patch-/GUI-Kombination.

### Vergleich

DEVELOPMENT verwendet U002; RELEASE F032. Daher kein direkter Profil-A/B-Vergleich dieser beiden Gruppen. Vorherige STAGE3 FIX1 Hardwaremessung mit identischem F032: DEV 3.088,5 µs mittlerer Block, RELEASE 3.078,3 µs (−0,33 %). Vergleich RELEASE F032 zu V0.9C FIX1: 3.085,2 µs (+0,22 %). Einzelmessungen belegen keinen wesentlichen Geschwindigkeitsgewinn.

### Heap und Live-Test

FIX1 Start: 41.060 B interner Heap (Minimum 40.264), 3.859.732 B PSRAM. Vor Task-Start 72.772 B, Reserve über Mindestwert 15.428 B. V0.9C mit zwei Indizes: Minimum 31.852 B, unter früherem Ziel 35.000 B, ohne beobachteten Allokationsfehler. Vorheriger STAGE3 FIX1 Live-Test U000: acht Stimmen, drei FX, Peak 4.546 µs (21,7 % Reserve).

### Freigabegrenzen

Die Firmware basiert auf der am 08.12.2026 auf Hardware geprüften V0.9C FIX1. V1.0.0 aktualisiert die Versionskennungen und integriert das ausgewählte Startmotiv; DSP-, Speicher- und MIDI-Algorithmen bleiben unverändert. RTAL bestätigte die Final-Fassung mit Startbild am 08.12.2026 auf Hardware. Die USB-Namensdeskriptoren und die CDC-Diagnose sind auf FIX1 bestätigt; Windows-Anzeige, bidirektionales USB-MIDI, physischer SysEx-Rundlauf und ein vollständiger stummer Live-Audit sind noch nicht separat belegt. Keine Garantie für beliebige Lastzustände.

| Benchmark | Peak inkl. Warm-up | Reserve |
| --- | --- | --- |
| DEV FX / U002 | 5.312 µs | 8,48 % |
| DEV MORPH / U002 | 5.332 µs | 8,13 % |
| REL FX / F032 | 4.971 µs | 14,35 % |
| REL MORPH / F032 | 5.420 µs | 6,62 % |

## 07 | Entwicklung und Validierung

Die Final-Fassung ist das Ergebnis einer schrittweisen Erweiterung und Messung, nicht einer einzelnen Portierung. Die Entwicklung trennte funktionale Änderungen, Regression und Hardwaretests.

### V0.1–V0.5

Portierung, Touch-Board, I2S- und Task-Architektur; ROM-Integration; Preset-/SysEx-Manager; 30 Default-CCs und MIDI Learn; SINGLE/SPLIT/LAYER/MULTI und Performance-Speicherung.

### V0.6–V0.8

Stereo-SEND-FX und optimierte Speicher-/Bus-Architektur; Chorus/Flanger/Phaser/Delay/FDN/Shimmer; ARP mit Clock und Sync-Delay; USER-Wellen, Morphing, Gain-Konverter, neun MIDI-Pages und exakte Controller-Matrix.

### V0.9

Originalbibliothek, Live-PC, Last Recall; Suchindex, Favoriten, UNIQUE und RTAL Sound Library; PSRAM-Caches und GUI-SRAM-Effizienz; Release-Profil, RAM-Recovery und kontrollierter USB-Start. Messungen zeigten Cache-Lesezeiten im Sub-ms-Mittel und 32/32 Benchmarks in FIX1. Fehler in der späten FX-Reservierung wurden durch frühzeitige Reservierung und PSRAM-Bankverwaltung behoben.

### Validierungsstrategie

Host-Regression prüfte 128 RTAL-Programme in beiden Profilen samplegenau (7.864.320 Stereo-Frames je Profilvergleich und USB-Konfiguration), Library-Records, MIDI-Matrix, A/B-Storage und USB-Mocks. Hardwaretests belegen nur den jeweils ausgeführten Umfang. V1.0.0 übernimmt den bewährten Code mit neuen Versionskennungen und eingebettetem Startmotiv; keine neuen DSP-Funktionen.

### Anerkennung

Ein besonderer Dank gilt Joakim Eriksson. Seine veröffentlichte Arbeit ist die zentrale Grundlage der Synthese-Engine und hat diese Weiterentwicklung erst ermöglicht. Seine präzise Modellierung der digitalen Oszillatoren, der Modulationsarchitektur und des Filters sowie sein offener C-Quellcode verdienen ausdrücklich Anerkennung. RTAL ESQ baut darauf auf und erweitert die Plattform, die Bedienung und die musikalischen Möglichkeiten. Die ursprüngliche Autorenschaft wird nicht durch die Portierung ersetzt. Quellprojekt: https://github.com/joakimeriksson/fm1-esq. Lizenz: GNU General Public License, Version 3.0 (GPL-3.0-only). Der vollständige unveränderte Lizenztext und die vorhandenen Herkunfts- und Rechtshinweise liegen bei. Historische Bezeichnungen in diesen Hinweisen, der Quellen-URL und technischen Dateipfaden sind keine Produktnamen des Releases. Fremde ROM- und private Programmdaten sind nicht Bestandteil der öffentlichen Auslieferung.
