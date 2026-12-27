# Anleitung zur Antennenfertigung und Montage

## 1. Einführung

Dieses Dokument bietet eine Schritt-für-Schritt-Anleitung zur Fertigung und Montage aller Komponenten für das portable 432MHz EME Yagi-Array.

**Wichtiger Hinweis:** Bitte folgen Sie den Schritten in der angegebenen Reihenfolge. Einige Schritte (wie der 3D-Druck) erzeugen Werkzeuge (Bohrschablonen), die für spätere Schritte (wie die Aluminiumbearbeitung) benötigt werden.

Die [Stückliste (BOM)](../README_de.md#stückliste-bom) steht in der Projektübersicht.

---

## 2. Benötigte Werkzeuge

Stellen Sie vor Beginn sicher, dass die folgenden grundlegenden Werkzeuge vorhanden sind:

* 3D-Drucker
* Handbohrmaschine oder Ständerbohrmaschine
* Handsäge für Aluminiumvierkantrohre
* Rohrbieger und Rohrabschneider für Aluminiumrohr mit 10mm Außendurchmesser
* Zwei 10mm-Maulschlüssel bei Verwendung des verstellbaren Anschlags
* Schraubstock, Stahllineal, Messschieber und Anschlagwinkel
* Manuelle Blindnietzange
* Lötkolben für die Gewindeeinsätze und die N-Buchsen
* Innensechskantschlüssel und Multimeter
* Abisolierwerkzeug / Koaxkabelschneider
* Crimpzange mit Einsätzen für RNB-1.25-4-Kabelschuhe und die N-Buchse
* Zweitor-Vektornetzwerkanalysator (VNA), empfohlen für die Prüfung von elektrischer Länge, Phase und Stehwellenverhältnis
* Permanentmarker

---

## 3. Teil 1: Komponentenfertigung

Dieser Abschnitt behandelt die Herstellung aller kundenspezifischen Teile aus Rohmaterialien.

### Schritt 3.1: 3D-Druck

Dies ist der **erste** Fertigungsschritt. Die 3D-gedruckten Teile, insbesondere die Bohrschablonen, werden für die Aluminiumbearbeitung benötigt.

1.  Wechseln Sie in das Verzeichnis `/CAD/3d_print/`.
2.  Lesen Sie die [allgemeinen Druckempfehlungen](../README_de.md#allgemeine-empfehlungen).
3.  Prüfen Sie die Druckausrichtung und die Stützstrukturen für jedes Teil. Die Angaben zur Elementhalterung stehen in [read_before_printing.md](../CAD/3d_print/element_mount/read_before_printing.md#deutsche-german), die der übrigen Teile in der jeweiligen `README.md`.
4.  Drucken Sie alle benötigten Teile und achten Sie besonders auf die Teile im Verzeichnis `drilling_jig/`, die für Schritt 3.2 benötigt werden.
5.  Für Schritt 5.1 können Sie einen [verstellbaren Anschlag und eine Biegelehre](../CAD/3d_print/tube_bender_stop/README.md#deutsche-german) für alle acht Dipolhälften verwenden. Drucken Sie Anschlag, Klemmplatte und Lehre je einmal und legen Sie die in der Druckanleitung aufgeführten Befestigungsteile bereit.

> **Hinweis** Bereiten Sie für die manuelle Bearbeitung die Bohrlehren und Stahlbohrbuchsen nach der [Druckanleitung](../CAD/3d_print/drilling_jig/README.md#deutsche-german) vor.

### Schritt 3.2: Aluminiumbearbeitung

Dieser Schritt umfasst das Zuschneiden und Bohren aller Aluminiumkomponenten für Elemente, Booms und H-Frame.

#### 3.2.1. Yagi-Elemente (Reflektor & Direktoren)

Schneiden Sie aus Aluminiumrohr mit 8mm Außendurchmesser und 1mm Wandstärke je vier Stück pro Tabellenlänge zu, insgesamt 52 Stück. Richten Sie die Stirnflächen rechtwinklig ab und entgraten Sie die Enden. Sortieren Sie nach Elementnummer und prüfen Sie die vier Rohre jeder Gruppe auf gleiche Länge.

1. **Ausrichten.** Montieren Sie [element_drill_jig.step](../CAD/3d_print/drilling_jig/element_drill_jig.step) nach der [Anleitung für die Bohrlehre](../CAD/3d_print/drilling_jig/README.md#2-bohrlehre-für-parasitärelemente). Spannen Sie beide vorderen Füße auf einer Opferplatte an der Werkbank fest. Lassen Sie Platz für den Bohreraustritt. Wählen Sie die Anschlagstufe und schieben Sie das Rohr von der Gegenseite bis zum Anschlag ein. Zur Grundeinstellung können Sie die Mittenmarkierung eines auf die gewählte Länge zugeschnittenen Probestücks im Rautenfenster ausrichten. Legen Sie das Rohr ins Prisma und drücken Sie beide hinteren Griffflächen herunter. Prüfen Sie an beiden Fenstern, ob die Haken eingerastet sind. Das Rohr darf sich weder verschieben noch drehen.
2. **Bohren.** Machen Sie zuerst eine Probebohrung in einem Reststück. Führen Sie den Ø3,3mm-Bohrer der Handbohrmaschine durch die einzige Buchse oben und **bohren Sie beide Rohrwände von derselben Seite in einem Arbeitsgang durch**. Lassen Sie das Rohr unverändert eingespannt. Verringern Sie beim Durchbruch den Druck. Ziehen Sie den Bohrer zurück und warten Sie den Stillstand ab. Drücken Sie die Griffe leicht nach unten und dann in Pfeilrichtung zusammen, bis sich die Nocken berühren. Heben Sie die Pratze hinten um etwa 12° an. Lassen Sie die Griffe erst los, wenn beide hinteren Rasthaken aus den Fenstern heraus sind. Lassen Sie beide vorderen Haken eingehängt. Nehmen Sie das Rohr heraus, entgraten Sie die Bohrung und reinigen Sie das Prisma.
3. **Erstes Rohr jeder Stufe prüfen.** Stecken Sie einen glatten Ø3,2mm-Stift durch beide Wände. Messen Sie von beiden Rohrenden jeweils bis zum näheren Bohrungsrand. Lösen Sie bei einer Abweichung beide Schienenschrauben. Ist der Abstand auf der Anschlagseite 0,6mm kürzer, verschieben Sie die Schiene um 0,3mm von der Buchse weg. Ist er länger, verschieben Sie sie um die halbe Differenz zur Buchse hin. Ziehen Sie beide Schrauben fest und prüfen Sie das nächste Rohr.
4. **Wiederholen.** Lassen Sie den Anschlag für gleich lange Rohre fest und öffnen und schließen Sie die Pratze von Hand. Bei abweichenden Längen markieren Sie die tatsächliche Mitte jedes Rohrs. Nehmen Sie den Stufenanschlag ab und richten Sie die Markierung vor dem Einspannen an der oberen und unteren Spitze des Rautenfensters aus.

| Element (STEP) | Menge (pro Yagi) | Durchmesser (mm) | **Volle Schnittlänge (mm)** (Final BC Length) | **Bohrmittelpunkt (mm)** (Half L) |
|:---|:---|:---|:---|:---|
| [Refl](../CAD/aluminum_pipe/reflector.step) | 1 | 8 | 330.7 | 165.35 |
| [D1](../CAD/aluminum_pipe/director_01.step) | 1 | 8 | 311.7 | 155.85 |
| [D2](../CAD/aluminum_pipe/director_02.step) | 1 | 8 | 306.7 | 153.35 |
| [D3](../CAD/aluminum_pipe/director_03.step) | 1 | 8 | 294.7 | 147.35 |
| [D4](../CAD/aluminum_pipe/director_04.step) | 1 | 8 | 288.7 | 144.35 |
| [D5](../CAD/aluminum_pipe/director_05.step) | 1 | 8 | 284.7 | 142.35 |
| [D6](../CAD/aluminum_pipe/director_06.step) | 1 | 8 | 281.7 | 140.85 |
| [D7](../CAD/aluminum_pipe/director_07.step) | 1 | 8 | 277.2 | 138.6 |
| [D8](../CAD/aluminum_pipe/director_08.step) | 1 | 8 | 273.7 | 136.85 |
| [D9](../CAD/aluminum_pipe/director_09.step) | 1 | 8 | 270.7 | 135.35 |
| [D10](../CAD/aluminum_pipe/director_10.step) | 1 | 8 | 268.7 | 134.35 |
| [D11](../CAD/aluminum_pipe/director_11.step) | 1 | 8 | 266.7 | 133.35 |
| [D12](../CAD/aluminum_pipe/director_12.step) | 1 | 8 | 258.7 | 129.35 |

*Das gespeiste Element (DE) aus 10mm-Rohr wird in Schritt 5.1 gefertigt.*

#### 3.2.2. Yagi-Booms & H-Frame

Schneiden und bohren Sie die Vierkantrohre nach der [Bearbeitungsanleitung](../CAD/aluminum_pipe/README.md#deutsche-german) und den zugehörigen STEP-Dateien.

**Fertigungsempfehlungen:**
* **Manuell (DIY):** Schneiden Sie die Teile mit einer Handsäge zu. Verwenden Sie eine Ständerbohrmaschine und die unten aufgeführten [Bohrlehren](../CAD/3d_print/drilling_jig/README.md#deutsche-german). Bohren Sie jede Rohrwand einzeln von außen.
* **Professionell (CNC):** Die `.step` Dateien sind CAM-fähig und können direkt an einen Bearbeitungsdienst für Laserschneiden oder CNC-Fräsen gesendet werden.

**Bearbeitungsübersicht:**

| Modul | Teiledatei(en) | Material | Menge | Wichtige Bearbeitungshinweise |
|:---|:---|:---|:---|:---|
| **Yagi-Booms** | `yagi_boom_front.step`<br>`yagi_boom_middle.step`<br>`yagi_boom_rear.step` | 20x20x1mm Vierkantrohr | Je 4<br>(12 insgesamt) | • Gemäß STEP-Datei auf Länge schneiden.<br>• An jeder Elementposition mit `boom_element_drill_jig_3_3.step` die Elementseite und die Gegenseite bohren, dann mit `boom_element_drill_jig_6.step` die Seitenflächen.<br>• **Scharniere und Riegel** Die Elementseiten mit `hinge_drill_jig_17_5.step` bohren. Rohr um 90° drehen und dasselbe Ende mit `hinge_drill_jig_10.step` oder `hinge_drill_jig_13_5.step` bearbeiten. |
| **H-Frame** | `stacking_vertical_mast.step` | 25x25x1mm Vierkantrohr | 4 | • Bildet die beiden vertikalen Beine.<br>• **Entscheidend:** `mast_drill_jig_hinge.step` am Scharnierende und `mast_drill_jig_pin.step` am Stiftende verwenden. |
| **H-Frame** | `stacking_horizontal_spreader.step` | 30x30x1mm Vierkantrohr | 1 | • Zentraler horizontaler Träger.<br>• **Entscheidend:** Für Scharnierlöcher `spreader_drill_jig.step` verwenden. |
| **Adapter** | `boom_sleeve.step` | 25x25x2,5mm Vierkantrohr | 8 Halbschalen | Schneiden Sie 25mm lange Stücke ab. Teilen Sie jedes Stück längs und arbeiten Sie die beiden U-Profile nach der STEP-Datei aus. Jede Halbschale erhält eine Ø5,2mm-Bohrung. Je T-Verbinder werden zwei Halbschalen benötigt. |

---

## 4. Teil 2: Komponentenvorbereitung

Dieser Abschnitt behandelt die Vorbereitung der Standardkomponenten vor der Endmontage.

### Schritt 4.1: Koaxiale Speiseleitungen

In jeder Speisebox verbindet eine $3/4\lambda$ lange Koaxialleitung aus SVY-50-3 den Dipol mit der N-Buchse. Diese Leitung dient zugleich als Balun. Fertigen Sie vier Stück an.

1.  **Verkürzungsfaktor (VF) prüfen:** Der VF für SVY-50-3 Koax beträgt ungefähr **0.66**. Für beste Ergebnisse messen Sie den genauen VF Ihres Koaxkabels mit einem VNA.
2.  **Länge berechnen:** Die Formel lautet: $(\text{Wellenlänge} \times 0.75) \times \text{VF}$.
    * Beispielrechnung: $(69.4 \text{ cm} \times 0.75) \times 0.66 = \mathbf{34.353 \text{ cm}}$
3.  **Kabel ablängen.** Gehen Sie vom berechneten Wert aus und lassen Sie an beiden Enden eine Zugabe für die Anschlüsse. Messen Sie mit dem VNA an denselben Bezugspunkten und gleichen Sie die elektrischen Längen der vier Leitungen ab.
4.  **Ein Ende vorbereiten:** An *einem Ende* jedes der 4 Kabel:
    * Etwa 1.5 cm Außenmantel abisolieren, um das Schirmgeflecht freizulegen.
    * Das Geflecht vorsichtig zurückschieben, um das innere Dielektrikum freizulegen.
    * Etwa 0.5 bis 1 cm Dielektrikum entfernen, um den Innenleiter freizulegen.
    * Das Geflecht sauber zu einem einzelnen "Pigtail" verdrillen.
5.  **Kabelschuhe crimpen:**
    * Einen **RNB-1.25-4** Kupfer-Kabelschuh auf den Innenleiter crimpen.
    * Einen **RNB-1.25-4** Kupfer-Kabelschuh auf den verdrillten Schirm-Pigtail crimpen.
    * Danach haben Sie 4 Koaxkabel, jeweils mit einem Ende, das in zwei Kabelschuhen endet.

---

## 5. Teil 3: Teilmontage

Dieser Abschnitt behandelt die Montage der Hauptmodule.

### Schritt 5.1: Speisebox und gespeistes Element

#### Dipolhälften biegen

Das gespeiste Element (DE) jeder Yagi besteht aus zwei identischen [Dipolhälften](../CAD/aluminum_pipe/driven_element_arm.step). Fertigen Sie aus Aluminiumrohr mit 10mm Außendurchmesser und 1mm Wandstärke vier Paare, insgesamt acht Hälften. Das innere Ende liegt am Speisepunkt.

1.  **Zeichnung im Maßstab 1:1 anfertigen.** Zeichnen Sie die Mittellinie des Booms und durch den Speisepunkt eine Senkrechte dazu. Tragen Sie die folgenden Punkte auf beiden Seiten des Booms ein.

    | Bezugspunkt | Querabstand zur Mittellinie des Booms | Versatz zum Reflektor |
    |:---|---:|---:|
    | Mitte der inneren Stirnfläche | 4mm | 0 |
    | Schnittpunkt der verlängerten Rohrachsen | 34mm | 0 |
    | Mitte der äußeren Stirnfläche | 158,05mm | 16,5mm |

2.  **Rohr biegen.** Lassen Sie an beiden Enden Überlänge. Biegen Sie beide Hälften in derselben Ebene zum Reflektor hin. Die verlängerten Achsen der geraden Rohrabschnitte schneiden sich 30mm vom fertigen inneren Ende entfernt. Der Sollwinkel jeder Hälfte nach dem Rückfedern beträgt $\arctan(16{,}5/(158{,}05-34)) \approx 7{,}58^\circ$. Bei einem Biegeradius von 20mm auf der Rohrmittellinie beginnt der Bogen 32,68mm von der Boommitte bzw. 28,68mm vom fertigen inneren Ende entfernt.
    * **Probebiegung.** Verwenden Sie zum Einstellen des [Anschlags](../CAD/3d_print/tube_bender_stop/tube_bender_stop.step) ein Probestück derselben Charge. Das kurze Ende liegt auf der Seite des beweglichen Griffs, deckt den ganzen Gleitschuh ab und bleibt frei von der Anschlagschraube. Halten Sie beim ersten Kontakt des Griffs mit dem Schraubenkopf an. Entlasten Sie den Griff und nehmen Sie das Rohr heraus.
    * **Biegewinkel prüfen.** Legen Sie das Rohr flach auf die [Biegelehre](../CAD/3d_print/tube_bender_stop/driven_element_bend_gauge.step), das kurze Ende nach links und das lange schräg nach rechts unten. Legen Sie den kurzen Abschnitt an beide Flächen **A** und schieben Sie das Rohr nach links bis zum ersten Kontakt mit **B** oder **C**. Der lange Abschnitt liegt frei. Bei einem Spalt an C verkürzen Sie den Schraubenüberstand, bei einem Spalt an B verlängern Sie ihn. Liegt das Rohr an allen vier Stellen an, ziehen Sie die Kontermutter fest und prüfen Sie ein zweites Probestück.
3.  **Beide Enden ablängen.** Bei Verwendung der Lehre markieren Sie beide Schnitte durch die Schlitze, während das Rohr an allen vier Stellen anliegt. Richten Sie die geraden Abschnitte auf der Zeichnung aus und prüfen Sie die Schnittpositionen. Kürzen Sie das Rohr mit dem Rohrabschneider und entgraten Sie die Enden. Der Querabstand der beiden Stirnflächenmitten einer Hälfte beträgt 154,05mm. Legen Sie beide Hälften mit **8mm** Abstand am Speisepunkt aus. Die Mittelpunkte der äußeren Stirnflächen müssen **316,1mm** auseinanderliegen.
4.  **Rohr einspannen.** Richten Sie den Bogen nach der Markierung auf der Spannleiste der [Bohrlehre](../CAD/3d_print/drilling_jig/driven_element_drill_jig.step) aus. Schieben Sie das kurze Ende bis zum Anschlag ein. Ziehen Sie die beiden Schrauben an den Bohrbuchsen nur so weit an, dass sich das Rohr noch drehen lässt. Ziehen Sie die einzelne Schraube am anderen Ende an, bis der lange gerade Abschnitt an der Bezugsfläche anliegt. Prüfen Sie, ob beide geraden Abschnitte an derselben Bezugsfläche anliegen. Ziehen Sie dann die beiden Schrauben an den Bohrbuchsen abwechselnd fest.
5.  **Bohrung herstellen.** Fixieren Sie die Lehre und bohren Sie mit Ø3,3mm von außen durch die erste Rohrwand. Lassen Sie das Rohr eingespannt. Drehen Sie die gesamte Lehre um 180°, fixieren Sie sie erneut und bohren Sie durch die zweite Buchse von außen durch die andere Rohrwand. Die Bohrungsmitte liegt 4,95mm von der inneren Stirnfläche entfernt.
6.  **Erste Dipolhälfte prüfen.** Entgraten Sie die Bohrungen. Legen Sie beide geraden Rohrabschnitte auf eine ebene Platte. Stecken Sie einen geraden, möglichst spielfreien Stift durch beide Bohrungen. Beide Stiftenden müssen gleich hoch über der Platte liegen.

Die [Dipolskizze von DG7YBN für die GTV 70-14m](https://dg7ybn.de/432MHz/GTV70_14.htm#Performance) zeigt Biegerichtung und Bezugspunkte. Die fertige Spannweite ergibt sich aus den [Maßen mit Boom-Korrektur](../README_de.md#elektrisches-design--boom-korrektur) für dieses Array.

#### Speiseboxen verdrahten

> **Polung beachten.** Zwei Yagis werden aufrecht und zwei um 180° um die Boomachse gedreht montiert. Für die gleichphasige Speisung werden zwei Speiseboxen mit Standardverdrahtung (L) und zwei mit gespiegelter Verdrahtung (R) benötigt. **Nach der Montage sollten die Innenleiter bei allen vier Dipolen auf derselben Seite angeschlossen sein.**

Richten Sie zum Verdrahten alle vier Boxen mit dem hinteren Deckel zu sich und der Befestigungsschraube nach unten aus. Links und rechts in der Tabelle gelten für den Blick von hinten über den Reflektor in Richtung D12.

| Baugruppentyp | Zu bauende Menge | Verdrahtungskonfiguration |
|:---|:---|:---|
| **"Standard" (L)** | 2 | **Innenleiter** $\rightarrow$ **linke** DE-Hälfte<br>**Schirm** $\rightarrow$ **rechte** DE-Hälfte |
| **"Gespiegelt" (R)** | 2 | **Innenleiter** $\rightarrow$ **rechte** DE-Hälfte<br>**Schirm** $\rightarrow$ **linke** DE-Hälfte |

1.  **Gewindeeinsätze einbauen.** Jede [Speisebox](../CAD/3d_print/feed_box/README.md#deutsche-german) benötigt zehn Messingeinsätze M3x4x5. Setzen Sie in den T-förmigen Isolator `feed_box_isolator` unten und an beiden Seiten je einen Einsatz ein. In `feed_box_front` kommen drei und in `feed_box_rear` vier Einsätze. Für die vier Boxen benötigen Sie insgesamt **40 Stück**.
2.  **Befestigungsschraube einsetzen.** Führen Sie die Zylinderkopfschraube M3x40 von oben durch den Isolator. Schrauben Sie sie durch den unteren Gewindeeinsatz und ziehen Sie sie fest. Das unten herausragende Gewinde dient zur Befestigung am Boom.
3.  **Dipolhälften aufstecken.** Richten Sie den Isolator so aus, dass seine beiden seitlichen Gewindeeinsätze zum vorderen Deckel `feed_box_front` zeigen. Stecken Sie die inneren Rohrenden so auf, dass beide Dipolenden zum hinteren Deckel `feed_box_rear` hin gebogen sind. Richten Sie die Bohrungen aus.
4.  **Koaxialleitung anschließen.** Ordnen Sie die beiden Kabelschuhe aus Schritt 4.1 nach der Tabelle für L und R zu. Setzen Sie die Kabelschuhe auf der den Einsätzen gegenüberliegenden Seite an. Drehen Sie je eine Linsenkopfschraube M3x8 durch Kabelschuh und Rohrwand in den Einsatz. Führen Sie das freie Kabelende durch die Kabelöffnungen im Gehäuse und schieben Sie die Crimphülse auf. Löten Sie den Innenleiter an den Mittelkontakt der N-Buchse und crimpen Sie das Schirmgeflecht an den Außenleiter.
5.  **Gehäuse schließen.** Legen Sie die Dipolhälften in die Halbrundnuten von `feed_box_middle` und `feed_box_rear`. Die Schraube ragt nach unten heraus. Setzen Sie den O-Ring ein und richten Sie den Flansch der N-Buchse am vorderen Deckel aus. Halten Sie die Fügeflächen frei von Leitungen. Befestigen Sie Gehäuse und Buchse mit sieben Schrauben M3x24.
6.  **Prüfen und kennzeichnen.** Prüfen Sie mit dem Multimeter den Durchgang vom Mittelkontakt und vom Buchsengehäuse zur jeweiligen Dipolhälfte. Die beiden Hälften müssen gegeneinander isoliert sein. Beschriften Sie die Box mit **L** oder **R** und markieren Sie die mit dem Innenleiter verbundene Hälfte.

---

### Schritt 5.2: Klappgelenke und Verschlüsse am Yagi-Boom

Der Reflektor sitzt hinten, D12 vorne. Jeder Boom besteht aus drei Abschnitten mit zwei Klappgelenken.

| Boom-Abschnitt | Rohrlänge | Seitlicher Lochabstand hinten | Seitlicher Lochabstand vorne |
|:---|---:|:---:|:---:|
| `yagi_boom_rear.step` | 997,5mm | — | 10mm |
| `yagi_boom_middle.step` | 895mm | 13,5mm | 10mm |
| `yagi_boom_front.step` | 997,5mm | 13,5mm | — |

1.  **Abschnitte ausrichten.** Legen Sie die drei Rohre mit den Elementbohrungen nach oben in eine Linie. Das Ende des mittleren Abschnitts mit 13,5mm Lochabstand gehört nach hinten, das mit 10mm nach vorne.
2.  **Kappen einsetzen.** Verwenden Sie pro Gelenk ein Paar [Zentrierkappen](../CAD/3d_print/boom_hinge/README.md#deutsche-german). Stecken Sie den Schaft von `boom_hinge_cap_front` in das nach vorne weisende Rohrende und `boom_hinge_cap_rear` in das gegenüberliegende Ende des nächsten Rohrs. Der Teil der Kappe, der im Rohr sitzt, hat einen Querschnitt von 18x18mm und ist 6mm lang. Bei gestrecktem Boom sitzt der Zapfen in der Vertiefung.
3.  **Beschläge anpassen.** Im gestreckten Zustand beträgt der Abstand zwischen den **Schnittflächen der Aluminiumrohre je 5mm**, die Gesamtlänge **2900mm**. Passen Sie je Gelenk zwei 20mm-Gänsehalsscharniere, einen kleinen Doppelfeder-Kippverschluss und einen Gegenhaken A320B-0-2 an die Lochbilder an. Fixieren Sie die Teile provisorisch. Prüfen Sie, ob sich alle drei Abschnitte zusammenklappen lassen und nach dem Aufklappen und Verriegeln fluchten.
4.  **Beschläge vernieten.** Messen Sie bei geschlossenen Verschlüssen beide Spalte mit dem Messschieber nach. Ist ein Spalt zu breit, prüfen Sie den Überstand der beiden Kappen an den Rohrenden. Stimmen die Spaltmaße und fluchten die Bohrungen, setzen Sie die Rundkopf-Blindniete M4x5. Sie benötigen 12 pro Gelenk, 24 pro Boom und 96 für das Array. Öffnen und schließen Sie die Verschlüsse und prüfen Sie die Gelenke auf Spiel.

### Schritt 5.3: Parasitäre Elemente und Speisebox montieren

Für jede Yagi benötigen Sie 13 Halterungen `element_mount`, 13 Schrauben M3x40 mit Teilgewinde und 13 Flügelmuttern M3. Für die Speisebox kommt eine weitere Flügelmutter M3 hinzu.

Klappen Sie den Boom auf und verriegeln Sie ihn. Messen Sie alle Lochmitten von der **hinteren Schnittfläche des hinteren Abschnitts** aus.

| Abschnitt | Reihenfolge von hinten nach vorne | Lochmitten (mm) |
|:---|:---|:---|
| Hinten | Refl, DE, D1, D2, D3, D4, D5 | 40 · 144,5 · 193 · 286 · 468 · 681 · 928 |
| Mitte | D6, D7, D8 | 1192 · 1477 · 1764 |
| Vorne | D9, D10, D11, D12 | 2054 · 2345 · 2627 · 2860 |

<img src="../images/element_mount.jpg" height="400">

1.  **Halterung aufsetzen.** Setzen Sie `element_mount` mit der Betriebsnut quer zum Boom auf. Legen Sie das zugehörige Element in die Nut und richten Sie seine mittlere Bohrung auf die Halterung und die Ø3,3mm-Bohrung im Boom aus.
2.  **Element befestigen.** Stecken Sie die Teilgewindeschraube M3x40 von der Elementseite durch und drehen Sie die Flügelmutter auf der gegenüberliegenden Seite auf. Montieren Sie so alle 52 parasitären Elemente.
3.  **Speisebox befestigen.** Setzen Sie die Speisebox so auf den Boom, dass die N-Buchse in Richtung D12 zeigt und beide Dipolhälften zum Reflektor hin gebogen sind. Stecken Sie die Befestigungsschraube durch die Bohrung bei **144,5mm** und ziehen Sie die Flügelmutter an. Die Mittelpunkte der äußeren Stirnflächen liegen in Längsrichtung des Booms **128mm** vom hinteren Ende entfernt (144,5 − 16,5).
4.  **Transportstellung prüfen.** Schrauben Sie die Flügelmutter der Speisebox ab und nehmen Sie die Box zusammen mit beiden Dipolhälften ab. Lösen Sie die Flügelmutter jedes parasitären Elements so weit, dass Sie das Element aus der Betriebsnut heben können. Drehen Sie es in die schräge Transportnut und ziehen Sie die Mutter von Hand an. Prüfen Sie die Abstände zwischen den Elementen. Achten Sie bei Reflektor, D1 und D2 besonders auf den Abstand zu benachbarten Halterungen und Schraubenköpfen. Legen Sie die Elemente zum Betrieb wieder in die Quernuten und montieren Sie dann die Speisebox.

---

## 6. Teil 4: Endmontage

### Schritt 6.1: H-Rahmen montieren

<img src="../images/h_frame.jpg" width="400">

1.  **Rohre auslegen.** Legen Sie die 1450mm lange Traverse flach hin. Ordnen Sie an beiden Enden jeweils zwei 650mm lange Maststücke an. Das Ende mit den drei Ø5,2mm-Bohrungen zeigt zum Scharnier, die Ø6mm-Bohrung nach außen.
2.  **Scharniere anpassen.** Ordnen Sie die zwei linken und zwei rechten 90°-Klapptischbein-Scharniere wie abgebildet an. Fixieren Sie sie provisorisch und prüfen Sie, ob sich alle vier Maststücke an die Traverse anklappen lassen und ausgeklappt bei 90° einrasten.
3.  **Scharniere vernieten.** Richten Sie die Dreiergruppen der Bohrungen aus. Verwenden Sie pro Scharnier drei Rundkopf-Blindniete M5x6 an der Traverse und drei am Maststück, insgesamt 24 Stück.
4.  **Sicherungsfedern einsetzen.** Schieben Sie je einen V-Federclip ins freie Ende der vier Maststücke. Der Druckknopf muss aus der Ø6mm-Bohrung 13mm vom Rohrende herausragen. Drücken Sie jeden Knopf ein und prüfen Sie, ob er frei zurückfedert.
5.  **Stativhalterung montieren.** Spannen Sie die Traverse mittig zwischen die V-Nuten der [beiden Klemmteile](../CAD/3d_print/spreader_mount/README.md#deutsche-german). Ziehen Sie die vier Eckschrauben gleichmäßig an. Befestigen Sie das Unterteil an der Schnellwechselplatte mit Langloch und verriegeln Sie die Platte im Stativkopf.

### Schritt 6.2: Yagis am H-Rahmen montieren

1.  **T-Verbinder anpassen.** Legen Sie je zwei Halbschalen `boom_sleeve` um den 20mm-Boom, damit er in den 25x25mm-T-Verbinder passt. Prüfen Sie die Balance mit montierten Elementen und Speiseboxen. Markieren Sie die Mitte der Verbinder an allen vier Booms im gleichen Abstand vom hinteren Ende.
2.  **Booms montieren.** Montieren Sie die beiden Yagis mit L-Boxen aufrecht. Drehen Sie die beiden Yagis mit R-Boxen um 180° um die Boomachse. Halten Sie den Boom fest, drücken Sie den Knopf am Mastende ein und schieben Sie den T-Verbinder auf. Prüfen Sie, ob der Knopf wieder herausspringt und den Verbinder sichert. Ziehen Sie die Flügelschraube M6x30 und die Flügelmutter M6 an.
3.  **Sicherung prüfen.** Halten Sie den Boom fest und lockern Sie die Flügelschraube etwas. Prüfen Sie, ob der Knopf den Verbinder am Abrutschen hindert. Ziehen Sie die Schraube wieder an. Zum Abnehmen den Boom abstützen, die Schraube lösen, den Knopf eindrücken und den Verbinder abziehen.
4.  **Ausrichtung prüfen.** Die vier Booms müssen parallel liegen und mit D12 in dieselbe Richtung zeigen. Die jeweils gleich nummerierten Elemente liegen in einer gemeinsamen Ebene quer zu den Booms.
5.  **Polung prüfen.** Stellen Sie sich vor dem Anschließen der Phasenleitungen hinter die Reflektoren und blicken Sie in Richtung D12. Prüfen Sie an jeder Yagi die Markierung für den Innenleiter aus Schritt 5.1. **Alle vier Markierungen sollten links vom jeweiligen Boom liegen.**

### Schritt 6.3: Phasenleitungen anschließen

Für einen gleichphasigen Vierfach-Leistungsteiler mit gleicher Leistungsverteilung benötigen Sie vier [Phasenleitungen](https://dg7ybn.de/Phasing/Phasing.htm) gleicher elektrischer Länge. Die kurzen Koaxialleitungen aus Schritt 4.1 gehören zu den Speiseboxen.

1.  **Leitungen anfertigen.** Messen Sie den längsten Verlegeweg vom Leistungsteiler zur Speisebox. Lassen Sie Spiel für die Stecker und die Bewegung des Stativkopfs. Verwenden Sie für alle vier Leitungen Kabel von derselben Rolle und die gleichen Steckertypen.
2.  **Phase vergleichen.** Messen Sie mit einem Zweitor-VNA bei unveränderter Kalibrierung die Phase von S21 bei 432MHz. Nehmen Sie eine Leitung als Referenz. Die Phasendifferenz der übrigen drei zu dieser Leitung sollte jeweils nahe 0° liegen.
3.  **Kabel anschließen.** Schließen Sie jede Phasenleitung an die N-Buchse der jeweiligen Speisebox an. Führen Sie die Leitung am Boom entlang nach vorn zum H-Rahmen und von dort am Rahmen entlang zu einem eigenen Abgang des Leistungsteilers. Befestigen Sie die Leitungen so, dass Scharniere, Verschlüsse und Druckknöpfe frei bleiben.
4.  **Aufbau prüfen.** Bewegen Sie den Stativkopf langsam über den vorgesehenen Schwenkbereich. Prüfen Sie die Bewegungsfreiheit der Kabel und die Bodenfreiheit der hinteren Boomenden. Messen Sie am gemeinsamen Anschluss des Leistungsteilers das Stehwellenverhältnis im Betriebsbereich. Trennen Sie den VNA und schließen Sie die Hauptspeiseleitung an.

<img src="../images/array_christmas_island.jpg" width="400">
