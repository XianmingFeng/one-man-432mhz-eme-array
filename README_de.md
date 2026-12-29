# Tragbare 432MHz (70cm) EME Yagi-Array

**Portables 432-MHz-EME-Array. Zuerst vier Yagis in der Mitte aufbauen, dann den teilbaren H-Rahmen um zwei äußere Spalten erweitern.**

---

[English](/README.md) | [中文](/README_zh.md) | [日本語](/README_ja.md)

[Montageanleitung](./instruction/README_de.md) · [STEP für vier Yagis](./CAD/assembly/Hstack.step) · [STEP für acht Yagis](./CAD/assembly/Hstack_8.step) · [Bohrlehren](./CAD/3d_print/drilling_jig/README.md#teilbare-traverse) · [Mittelhalter mit unverlierbaren Schrauben](./CAD/3d_print/power_divider_mount/CAPTIVE.md#deutsche-german) · [Ursprünglicher 1450-mm-Rahmen mit Bohrlehren](./instruction/legacy-h-frame/README_de.md)

## Übersicht

Dieses Projekt stellt ein Open-Source-Design für ein 432 MHz (70cm) EME (Erde-Mond-Erde) Antennen-Array vor.

Die Motivation für dieses Design ergibt sich aus einem persönlichen Bedürfnis: Da es nicht möglich ist, permanente Antennen zu Hause zu installieren, musste die gesamte Amateurfunkausrüstung auf Tragbarkeit ausgelegt sein. Dieses Antennensystem ist die Lösung für Funkamateure, die für den Betrieb ins Feld gehen müssen.

Während traditionelle EME-Arrays oft groß und fest installiert sind, konzentriert sich dieses Design darauf, den minimal erforderlichen Gewinn für EME zu erreichen, wobei **Tragbarkeit, geringes Gewicht und schneller Aufbau durch eine Person** im Vordergrund stehen.

![Vier 14-Element-Yagis auf den beiden inneren Säulen](./images/h_frame/array-4.png)

## Praxiseinsatz der ursprünglichen Vierergruppe

Das ursprüngliche Array mit vier Yagis kam bei der VK9QO-Expedition 2025 auf der Weihnachtsinsel zum Einsatz. Es wog mit Tasche weniger als 10 kg. Diese Angaben gelten für den damaligen Aufbau. Für den teilbaren Rahmen und den Ausbau auf acht Yagis fehlen Messungen von Gesamtgewicht und Tragfähigkeit.

## Hauptmerkmale

* **Transport.** Die Innen- und Außenrohre sind je 1016 mm lang. Die Maststücke klappen an die Rohre. Mittelhalter, Platte und beide mittleren Verbinder bleiben am 188-mm-Rohr.

* **Werkzeuglose Montage:** Für den Aufbau oder Abbau im Feld sind keine Werkzeuge (Schraubendreher, Schraubenschlüssel usw.) erforderlich. Der gesamte Vorgang kann von Hand durchgeführt werden.
* **Schneller Auf- und Abbau:** Das Design ist auf Geschwindigkeit optimiert. Dies wird erreicht durch:
    * Minimierung der Anzahl loser Teile.
    * Die meisten Komponenten bleiben während der Lagerung als eine Einheit verbunden.
    * Verwendung eines einfachen "Ausklappen-und-Verriegeln" und "Entriegeln-und-Einklappen"-Mechanismus für Auf- und Abbau.

## Designphilosophie: Zugänglichkeit & Niedrige Kosten

Ein Hauptziel dieses Projekts ist es, jedem den einfachen Bau dieses Antennensystems zu ermöglichen. Das Design vermeidet bewusst komplexe Bearbeitungsprozesse (wie CNC-Fräsen), um die Einstiegshürde zu senken.

Bastler sollten in der Lage sein, die gesamte Antenne mit nur den grundlegendsten Werkzeugen fertigzustellen:
* Handbohrmaschine (Pistolenbohrer)
* Handsäge
* Sacklochgewindebohrer 1/4″-20 UNC und dünnwandiger Steckschlüssel SW 8 für den Halter
* Handnietzange
* Rohrbieger und Rohrabschneider für Aluminiumrohr mit 10mm Außendurchmesser, wahlweise mit [verstellbarem Anschlag und Biegelehre](./CAD/3d_print/tube_bender_stop/README.md#deutsche-german) für die Dipolhälften
* 3D-Drucker (Alle erforderlichen `.step`-Dateien finden Sie im Verzeichnis [`/CAD/3d_print`](/CAD/3d_print))

**Ein Hinweis zu 3D-Druckern:** Wir verstehen, dass nicht jeder einen 3D-Drucker besitzt. Jedoch:
1.  Die Zugänglichkeit und Erschwinglichkeit eines 3D-Druckers für zu Hause sind deutlich höher als die einer CNC-Maschine.
2.  Selbst wenn Sie keinen besitzen, ist die Nutzung eines 3D-Druckdienstes weitaus kostengünstiger und zugänglicher als die Beauftragung von CNC-gefertigten Teilen.

## 3D-Druck-Richtlinien

Alle 3D-gedruckten Teile befinden sich im Verzeichnis `/CAD/3d_print`.

### Allgemeine Empfehlungen
Die meisten Teile fungieren als mechanische Komponenten und sind einer mäßigen Belastung ausgesetzt. Die folgenden allgemeinen Einstellungen werden für Festigkeit und Haltbarkeit empfohlen:

* **Material:** PETG (oder ABS/ASA für bessere Wetter-/UV-Beständigkeit)
* **Schichthöhe:** 0.2mm
* **Wandstärke:** 4 Schichten
* **Fülldichte:** 25% (oder höher)
* **Füllmuster:** Cross Hatch / Gyroid / oder ähnliches starkes Muster

### **Wichtige Anweisungen**
Für die Elementhalterung gilt [read_before_printing.md](./CAD/3d_print/element_mount/read_before_printing.md#deutsche-german). Die Druckanleitungen für die übrigen Teile stehen in der jeweiligen `README.md`.

Prüfen Sie vor dem Drucken für jedes Teil die folgenden Angaben.
* Druckausrichtung
* Stützstruktureinstellungen (z. B. welche Teile Stützstrukturen benötigen und welche nicht)
* Teilespezifische Hardware (wie Einschmelzmuttern)

Die Nichtbeachtung dieser teilespezifischen Anweisungen kann dazu führen, dass Teile nicht passen oder nicht richtig funktionieren.

## Bearbeitung der Aluminiumrohre

Im Verzeichnis `/CAD/aluminum_pipe` befinden sich die CAD-Dateien der Rohre aus der Aluminiumlegierung 6063 für die klappbaren Yagi-Booms, den H-Rahmen und die Antennenelemente.

![Innenstücke einstecken und die vier Maststücke ausklappen](./images/h_frame/inner-frame.png)

[Rohre und Bohrbilder](./CAD/aluminum_pipe/README.md#teilbarer-h-rahmen-für-vier-oder-acht-yagis) · [spreader_drill_jig_modular.step](./CAD/3d_print/drilling_jig/spreader_drill_jig_modular.step) · [mast_drill_jig_hinge_modular.step](./CAD/3d_print/drilling_jig/mast_drill_jig_hinge_modular.step) · [mast_drill_jig_pin.step](./CAD/3d_print/drilling_jig/mast_drill_jig_pin.step)

### Fertigungsmethoden
* **1. Manuelle (DIY) Bearbeitung:** Teile können von Hand zugeschnitten und gebohrt werden. Bei dieser Methode ist es **UNERLÄSSLICH**, die Bohrschablonen aus dem Verzeichnis `/CAD/3d_print/drilling_jig/` in 3D zu drucken und zu verwenden, um sicherzustellen, dass alle Scharnier- und Riegellöcher korrekt ausgerichtet sind.
* **2. Professionelle (CNC) Bearbeitung:** Die bereitgestellten `.step`-Dateien sind CAM-fähig und können direkt an einen Bearbeitungsservice zum Laserschneiden oder CNC-Fräsen gesendet werden.

### **Wichtige Anweisungen**
**Eine detaillierte, mehrsprachige `README.md`-Datei mit einer vollständigen Teileliste, Schnittmaßen und Bohrpositionen befindet sich im Verzeichnis [`/CAD/aluminum_pipe/`](/CAD/aluminum_pipe/).**

Sie **MÜSSEN** diese Datei lesen, bevor Sie Metall schneiden oder bohren. Sie enthält alle notwendigen Spezifikationen für die Yagi-Boom- und H-Rahmen-Komponenten.

## Montageanleitung

Die Anleitung beschreibt den Druck der Bohrlehren, den Zuschnitt der Rohre, das Biegen der Dipole, die Verdrahtung der Speiseboxen, die Montage der Klappbooms, der Elemente und des H-Rahmens sowie den Anschluss der Phasenleitungen.

**Bitte beachten Sie die detaillierte Montageanleitung:**
**[`/instruction/README.md`](/instruction/README.md)** (Englisch) |
**[`/instruction/README_zh.md`](/instruction/README_zh.md)** (Chinesisch) |
**[`/instruction/README_de.md`](/instruction/README_de.md)** (Deutsch) |
**[`/instruction/README_ja.md`](/instruction/README_ja.md)** (Japanisch)

Montieren Sie zunächst eine Yagi zur Probe und prüfen Sie die Gelenke und Elementpositionen. Fertigen Sie dann die übrigen drei Yagis an. Verdrahten Sie nach Schritt 5.1 zwei Speiseboxen in Standardausführung und zwei spiegelbildlich.

## Technische Daten

* **Band:** 432 MHz (70cm)
* **Anordnung** 2 Spalten × 2 Reihen mit je 14 Elementen pro Yagi, mechanisch auf 4 × 2 erweiterbar.
* **Polarisation:** Horizontal.
* **Abstände** 1415 mm zwischen benachbarten Spalten und 1506 mm zwischen den Boomreihen. Speiseplan und Array-Simulation gelten für vier Yagis.

### Theoretische Leistung (Simuliert)

**Einzelne 14-Element-Yagi:**
* **Gewinn:** 16.38 dBi
* **Vor-Rück-Verhältnis:** 33.02 dB
* **3dB-Öffnungswinkel (Horizontal):** 30.8°
* **3dB-Öffnungswinkel (Vertikal):** 29.2°

**Vollständiges 2x2-Array:**
* **Gewinn:** 22.32 dBi
* **Vor-Rück-Verhältnis:** 33.29 dB
* **3dB-Öffnungswinkel (Horizontal):** 14°
* **3dB-Öffnungswinkel (Vertikal):** 13.2°
* **Antennentemperatur ($T_{ant}$):** 74.3 K
* **G/T-Verhältnis:** 3.6 dB
> *Leistungswerte ($T_{ant}$, G/T) berechnet unter Annahme von $T_{sky}$ = 27 K und $T_{earth}$ = 1800 K.*

## Montagesystem (Stativ)

[Mittelhalter mit unverlierbaren Schrauben](./CAD/3d_print/power_divider_mount/CAPTIVE.md#deutsche-german) · [divider_mount_captive.step](./CAD/3d_print/power_divider_mount/divider_mount_captive.step) · [captive_fit.step](./CAD/3d_print/power_divider_mount/captive_fit.step)

Den Halter zuerst auf dem 188-mm-Mittelstück montieren, Anschlag zu D12. Erst danach die Verbinder vernieten. Vier unverlierbare M5×50-Rändelschrauben mit Federn verbinden die Backen. Die Schnellwechselplatte mit einer Schraube 1/4″-20 UNC durch das Langloch am Unterteil befestigen. Einschraubtiefe prüfen und die Platte im Stativkopf verriegeln.

![Eine Plattenschraube und zwei fest vernietete Verbinder am Mittelstück](./images/h_frame/tripod-plate.png)

Bei waagerechter Platte zeigen die Booms mit 45° nach oben zu D12. In geringer Höhe ausbalancieren und beim Schwenken die Bodenfreiheit der Boomenden prüfen. Vor dem Anheben Rahmen, Platte, Kopf und Stativ für die tatsächliche Last prüfen. Für teilbaren Rahmen und Halter ist die Tragfähigkeit noch nicht erprobt.

## Designdetails

### H-Rahmen-Stapelsystem

Die 2244 mm lange Traverse besteht aus dem Mittelstück und zwei Innenstücken. Jeder Verbinder ist nur an einer Seite vernietet. Zwei Außenstücke von je 1016 mm Länge mit eigenen Verbindern erweitern die Traverse auf 4300 mm. Jedes 90°-Scharnier erhält fünf Niete an der Traverse und drei am Mast. Für acht Yagis sind die Mechanik und die notwendige Phasengleichheit beschrieben.

![Acht Yagis mit den äußeren Spalten in Grün](./images/h_frame/array-8.png)

[Rahmen montieren](./instruction/README_de.md#schritt-61--h-rahmen-für-vier-yagis) · [Viererspeisung](./instruction/README_de.md#schritt-63--speisung-der-vier-mittleren-yagis) · [Auf acht erweitern](./instruction/README_de.md#schritt-64--erweiterung-auf-acht-yagis) · [Abbau](./instruction/README_de.md#schritt-65--abbau-und-transport)

*Die ursprüngliche Idee für dieses klappbare H-Rahmen-Konzept stammt von **BI1QGX**.*

### Modifizierte 14-Element-Yagi

Das Grunddesign der 14-Element-Yagi basiert auf der **[GTV 70-14m von DG7YBN](https://dg7ybn.de/432MHz/GTV70_14.htm)**.
#### Elektrisches Design & Boom-Korrektur

Das elektrische Design übernimmt die Daten von DG7YBN und wendet einen Boom-Korrektur (BC)-Faktor an, um die Auswirkungen des leitenden 20x20x1mm Vierkant-Aluminiumbooms zu kompensieren. Die Elemente sind 5 mm über dem Boom montiert (Abstand von der Unterseite des Elements zur Oberseite des Booms).

Die folgende Tabelle zeigt die ursprüngliche NEC-Freiraumlänge (FL NEC), die endgültige boomkorrigierte Länge (BC) und die erforderliche halbe Länge (Half L) für die Elementkonstruktion.

| \[mm\] | Diam | Pos Boom | FL NEC | BC    | Half L |
|:-------|:-----|:---------|:-------|:------|:-------|
| Refl   | 8    | 40       | 328    | 330.7 | 165.35 |
| DE     | 10   | 144.5    | 313.4  | 316.1 | 158.05 |
| D1     | 8    | 193      | 309    | 311.7 | 155.85 |
| D2     | 8    | 286      | 304    | 306.7 | 153.35 |
| D3     | 8    | 468      | 292    | 294.7 | 147.35 |
| D4     | 8    | 681      | 286    | 288.7 | 144.35 |
| D5     | 8    | 928      | 282    | 284.7 | 142.35 |
| D6     | 8    | 1192     | 279    | 281.7 | 140.85 |
| D7     | 8    | 1477     | 274.5  | 277.2 | 138.6  |
| D8     | 8    | 1764     | 271    | 273.7 | 136.85 |
| D9     | 8    | 2054     | 268    | 270.7 | 135.35 |
| D10    | 8    | 2345     | 266    | 268.7 | 134.35 |
| D11    | 8    | 2627     | 264    | 266.7 | 133.35 |
| D12    | 8    | 2860     | 256    | 258.7 | 129.35 |

Eine detaillierte Erklärung zur Boom-Korrektur-Methodik finden Sie auf [DG7YBNs BC-Seite](https://dg7ybn.de/BC_numbers/BC.htm).

#### Mechanische Optimierungen

Zusätzlich zum elektrischen Design führt dieses Projekt signifikante *mechanische* Modifikationen am ursprünglichen Design ein, um es für Tragbarkeit und schnelle Montage zu optimieren. Zu diesen Optimierungen gehören:
* [Die beiden Klappgelenke und die Spannverschlüsse am Boom montieren](./instruction/README_de.md#schritt-52-klappgelenke-und-verschlüsse-am-yagi-boom).
* [Speisebox verdrahten](./instruction/README_de.md#speiseboxen-verdrahten). Zuerst die N-Buchse anschließen. Das andere Ende durch Gehäuse und Ferrithülse führen, erst dann die Ringkabelschuhe crimpen.
* Ein spezielles Element-Befestigungssystem (siehe unten).

#### Elementhalterung (Das `element_mount`-Teil)

Ein Hauptmerkmal dieses Designs ist die 3D-gedruckte Elementhalterung (`element_mount.step`), die für alle parasitären Elemente (Reflektoren und Direktoren) verwendet wird.

![Schraube durch Element, Halter und Boom mit Flügelmutter unten](./images/h_frame/element-mount.png)

* **Zwei-Schlitz-Design:** Das Teil verfügt über zwei Schlitze. Ein Schlitz hält das Element im Betrieb senkrecht zum Boom. Ein zweiter Schlitz in einem fast senkrechten Winkel dient dazu, das Element in seiner zusammengeklappten (verstauten) Position zu halten.
* **Transportstellung.** Die zweite Nut steht leicht schräg zur Boomachse (`parking_angle`). Beim [Zusammenlegen der Yagi](./instruction/README_de.md#eine-yagi-zusammenlegen) prüfen, ob Reflektor, D1 und D2 an benachbarten Elementen, Haltern oder Schraubenköpfen anliegen.
* **Parametrisches Allzweck-Design:** Diese Elementhalterung ist ein universelles Allzweck-Design, das für viele Yagi-Projekte geeignet ist, die Vierkant-Booms und Rund-Elemente verwenden. Es wurde als eigenes **parametrisches OpenSCAD-Projekt** veröffentlicht.

Für vollständige Details, Parameter (zur Anpassung an Ihre eigene Boomgröße, Elementdurchmesser, Lagerwinkel usw.) und `.scad`-Dateien besuchen Sie bitte das dedizierte Projekt-Repository:
**[https://github.com/XianmingFeng/yagi_element_mounting](https://github.com/XianmingFeng/yagi_element_mounting)**

## Stückliste (BOM)

Die erste Liste gilt für vier Yagis mit T-Verbindern. Für acht wird derselbe Satz ein zweites Mal benötigt. Die Rahmentabelle unterscheidet gemeinsame Bauteile und Ergänzungen.

Für zwei 5-mm-Spalte beide Passkappen der Tabelle in der Probeausführung `_5mm` wählen. Beim ursprünglichen Paar sind die Absätze zusammen 6,8 mm dick.

| Kategorie | Teil | Menge |
| :--- | :--- | :--- |
| Yagi-Elemente & Feedbox | `element_mount` 3D-Druckteil | 52 |
| | Zylinderkopfschraube (Halbgewinde) M3x40 | 52 |
| | Flügelmutter M3 | 56 |
| | `feed_box_front` 3D-Druckteil | 4 |
| | `feed_box_middle` 3D-Druckteil | 4 |
| | `feed_box_rear` 3D-Druckteil | 4 |
| | `feed_box_isolator` 3D-Druckteil | 4 |
| | Linsenkopf-Innensechskantschraube M3x8 | 8 |
| | Zylinderkopfschraube M3x40 | 4 |
| | Rändelmutter Messing (Einschmelzmutter) M3x4x5 | 40 |
| | Zylinderkopfschraube M3x24 | 28 |
| | Kupfer-Ringkabelschuh RNB-1.25-4, zwei je Speisebox · [Verdrahtung](./instruction/README_de.md#speiseboxen-verdrahten) | 8 |
| | Aluminiumrohr Ø8mm, Wandstärke 1mm ([Reflektoren und Direktoren](CAD/aluminum_pipe/README.md#modul-5--reflektor-und-direktoren)) | 52 |
| | Aluminiumrohr Ø10mm, Wandstärke 1mm ([Dipolhälften](CAD/aluminum_pipe/driven_element_arm.step)) | 8 |
| | Koaxialleitung SVY-50-3, ein Stück je Speisebox | 4 |
| | N-Flanschbuchse mit Crimphülse und O-Ring, ein Satz je Speisebox | 4 |
| | [Fair-Rite 2631540002](https://fair-rite.com/product/round-cable-emi-suppression-cores-2631540002/) Ferrithülse, eine je Speisebox | 4 |
| | [Wasserfeste Silikondichtmasse für Gehäusefugen, Kabel- und Rohrdurchführungen](./instruction/README_de.md#beide-fugen-und-alle-vier-durchführungen-abdichten) | Nach Bedarf |
| | | |
| Yagi-Boom-Klappmechanismus | Kleiner Doppelfeder-Kippverschluss (ohne Schlossloch) | 8 |
| | Verschluss-Gegenhaken A320B-0-2 | 8 |
| | Eisen-Gänsehalsscharnier 20mm | 16 |
| | Rundkopf-Blindniete M4x5 | 96 |
| | [boom_hinge_cap_front](./CAD/3d_print/boom_hinge/README.md#deutsche-german) 3D-Druckteil | 8 |
| | [boom_hinge_cap_rear](./CAD/3d_print/boom_hinge/README.md#deutsche-german) 3D-Druckteil | 8 |
| Boom-zu-H-Rahmen Schnellspanner | Vierkantrohr 2-Wege T-Verbinder 25x25 | 4 |
| | Flügelschraube M6x30 | 4 |
| | Flügelmutter M6 | 4 |
| | V-Federclip F5mm Einzelstift (Hohl), L:37mm H:8mm | 4 |
| | Rundkopf-Blindniete M5x8 | 8 |
| | `boom_sleeve` Halbschale aus Aluminium | 8 |

### Teilbarer H-Rahmen und Mittelhalter

| Bauteil | Vier Yagis | Zusätzlich | Acht insgesamt |
|---|---|---|---|
| [188 mm Mittelstück](./CAD/aluminum_pipe/stacking_horizontal_spreader_center.step) · 30×30×1 mm | 1 | 0 | 1 |
| [1016 mm Innenstück](./CAD/aluminum_pipe/stacking_horizontal_spreader_inner.step) · 30×30×1 mm | 2 | 0 | 2 |
| [1016 mm Außenstück](./CAD/aluminum_pipe/stacking_horizontal_spreader_outer.step) · 30×30×1 mm | 0 | 2 | 2 |
| [650 mm Maststück](./CAD/aluminum_pipe/stacking_vertical_mast_modular.step) · 25×25×1 mm | 4 | 4 | 8 |
| 90°-Klappscharnier, links / rechts | 2 / 2 | 2 / 2 | 4 / 4 |
| M5×6-Blindniete, 5 + 3 je Scharnier | 32 | 32 | 64 |
| Verbinder für 30×30 mm Rohr, je zwei Schalen | 2 | 2 | 4 |
| Verstellbarer Klemmhebel M8×40 | 2 | 2 | 4 |
| Blindniete Ø5 mm, zwei je fester Seite | 4 | 4 | 8 |
| [Halter mit unverlierbaren Schrauben, beide Backen](./CAD/3d_print/power_divider_mount/divider_mount_captive.step) | 1 | 0 | 1 |
| M5×50-Rändelschrauben mit Vollgewinde | 4 | 0 | 4 |
| Vierkantmuttern M5, DIN 557 | 4 | 0 | 4 |
| M5-Sicherungsmuttern, DIN 985 | 4 | 0 | 4 |
| Druckfedern WL10-20 | 4 | 0 | 4 |
| Schnellwechselplatte mit Langloch und einer Schraube 1/4″-20 UNC | 1 | 0 | 1 |

Verbinder-Niete nach der tatsächlichen Klemmdicke wählen. Für vier Yagis einen gleichphasigen Vierfachteiler mit gleicher Leistung je Ausgang und vier elektrisch gleich lange Kabel ergänzen. Zur Befestigung zwei gummierte Clips, zwei M3×10-Flanschschrauben und zwei M3-Muttern oder die Gurtvariante verwenden. [Teiler befestigen](./CAD/3d_print/power_divider_mount/README.md#deutsche-german) · [Mittelhalter mit unverlierbaren Schrauben](./CAD/3d_print/power_divider_mount/CAPTIVE.md#deutsche-german)

## Inhalt des Repositorys

* **`/CAD`**: Enthält alle 3D-Modelldateien.
    * **`/CAD/3d_print`** enthält die `.step`-Dateien und Druckanleitungen für die einzelnen Teile.
    * **`/CAD/aluminum_pipe`**: Enthält `.step`-Dateien für alle Aluminiumrohr-/-Vierkantrohr-Komponenten. Dieses Verzeichnis enthält nun auch eine detaillierte **`README.md`** mit Bearbeitungsanweisungen. Siehe Abschnitt **Bearbeitung der Aluminiumrohre** oben.
    * [/CAD/assembly](./CAD/assembly/README.md#deutsche-german)　Baugruppen für vier und acht Yagis und Bezugsachsen.
* [/images/h_frame](./images/h_frame)　Montagebilder aus den 3D-Modellen.
* **`/instruction`**: Enthält die detaillierte Schritt-für-Schritt-Montageanleitung (`README.md` und Übersetzungen).
* **`LICENSE`**: Die Open-Source-Lizenzdatei des Projekts.
* **`README.md`**: Diese Datei (Englisch).
* **`README_zh.md`**: Chinesische Übersetzung.
* **`README_de.md`**: Deutsche Übersetzung (Diese Datei).
* **`README_ja.md`**: Japanische Übersetzung.

## Projektstatus

* **Jetzt verfügbar:**
    * Initiale 3D-CAD-Dateien (`.step`) für alle 3D-gedruckten Teile und Aluminiumkomponenten sind im Verzeichnis `/CAD` verfügbar.
    * Detaillierte, teilespezifische Druckanweisungen sind in jedem Unterverzeichnis von `/CAD/3d_print` verfügbar.
    * Detaillierte Bearbeitungsanweisungen für Aluminiumteile sind im Verzeichnis `/CAD/aluminum_pipe/` verfügbar.
    * Die [Montageanleitung](./instruction/README_de.md) umfasst die Fertigung, die Montage der Yagis und des H-Rahmens sowie den Anschluss der Phasenleitungen.
    * Elektrische Designdaten (Elementlängen und -positionen) sind in dieser README enthalten.
    * Eine unvollständige Stückliste (BOM) ist jetzt verfügbar.
* **Wird hinzugefügt:**
    * Vollständige Stückliste (BOM) (z. B. spezifische Aluminiumrohrgrößen, Schrauben).
    * Simulationsdateien (z. B. EZNEC/4nec2).
    * Druckfertige `.stl`-Dateien (empfohlen).

## Danksagungen

* **DG7YBN** für das ursprüngliche [GTV 70-14m](https://dg7ybn.de/432MHz/GTV70_14.htm) Antennendesign und die [Boom-Korrektur-Methodik](https://dg7ybn.de/BC_numbers/BC.htm).
* **BI1QGX** für das Grundkonzept des klappbaren H-Rahmens.

## Lizenz

Abzeichen: [![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

Dieses Werk ist lizenziert unter einer
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg
