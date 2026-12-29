# Anleitung zur Antennenfertigung und Montage

## 1. Einführung

Der teilbare H-Rahmen ist die Standardausführung. Schritte 3 bis 6.3 beschreiben die vier mittleren Yagis einschließlich Speisung. Schritt 6.4 ergänzt die beiden äußeren Spalten für acht Yagis.

[Speisebox verdrahten](#speiseboxen-verdrahten) · [Klappgelenke](#schritt-52-klappgelenke-und-verschlüsse-am-yagi-boom) · [Eine Yagi zusammenlegen](#eine-yagi-zusammenlegen) · [Yagis montieren](#schritt-62-yagis-am-h-rahmen-montieren)

[Rahmen montieren](#schritt-61--h-rahmen-für-vier-yagis) · [Viererspeisung](#schritt-63--speisung-der-vier-mittleren-yagis) · [Auf acht erweitern](#schritt-64--erweiterung-auf-acht-yagis) · [Abbau](#schritt-65--abbau-und-transport)

[Rohrmaße](../CAD/aluminum_pipe/README.md#teilbarer-h-rahmen-für-vier-oder-acht-yagis) · [Bohrlehren](../CAD/3d_print/drilling_jig/README.md#teilbare-traverse) · [Baugruppen](../CAD/assembly/README.md#deutsche-german) · [Ursprünglicher 1450-mm-Rahmen mit Bohrlehren](./legacy-h-frame/README_de.md)

![Vier 14-Element-Yagis auf den beiden inneren Säulen](../images/h_frame/array-4.png)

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
* Sacklochgewindebohrer 1/4″-20 UNC und dünnwandiger Steckschlüssel SW 8 (Außendurchmesser bis 13,7 mm)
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

Beide Rahmengrößen verwenden denselben Satz aus Halter und Bohrlehren. [Mittelhalter mit unverlierbaren Schrauben](../CAD/3d_print/power_divider_mount/CAPTIVE.md#deutsche-german) · [spreader_drill_jig_modular.step](../CAD/3d_print/drilling_jig/spreader_drill_jig_modular.step) · [mast_drill_jig_hinge_modular.step](../CAD/3d_print/drilling_jig/mast_drill_jig_hinge_modular.step) · [mast_drill_jig_pin.step](../CAD/3d_print/drilling_jig/mast_drill_jig_pin.step)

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
| **Adapter** | `boom_sleeve.step` | 25x25x2,5mm Vierkantrohr | 8 Halbschalen | Schneiden Sie 25mm lange Stücke ab. Teilen Sie jedes Stück längs und arbeiten Sie die beiden U-Profile nach der STEP-Datei aus. Jede Halbschale erhält eine Ø5,2mm-Bohrung. Je T-Verbinder werden zwei Halbschalen benötigt. |

##### Teilbarer H-Rahmen

[Rohrmaße](../CAD/aluminum_pipe/README.md#teilbarer-h-rahmen-für-vier-oder-acht-yagis) · [Bohrlehren](../CAD/3d_print/drilling_jig/README.md#teilbare-traverse) · [Baugruppen](../CAD/assembly/README.md#deutsche-german) · [Ursprünglicher 1450-mm-Rahmen mit Bohrlehren](./legacy-h-frame/README_de.md)

| Bauteil | Vierkantrohr × Länge (mm) | Für vier | Zusätzlich für acht | Bohrlehre |
|---|---|---|---|---|
| [Mittelstück](../CAD/aluminum_pipe/stacking_horizontal_spreader_center.step) | 30×30×1 × 188 | 1 | 0 | [Traverse](../CAD/3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [Innenstück](../CAD/aluminum_pipe/stacking_horizontal_spreader_inner.step) | 30×30×1 × 1016 | 2 | 0 | [Traverse](../CAD/3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [Außenstück](../CAD/aluminum_pipe/stacking_horizontal_spreader_outer.step) | 30×30×1 × 1016 | 0 | 2 | [Traverse](../CAD/3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [Mast](../CAD/aluminum_pipe/stacking_vertical_mast_modular.step) | 25×25×1 × 650 | 4 | 4 | [Scharnier](../CAD/3d_print/drilling_jig/mast_drill_jig_hinge_modular.step) · [Knopf](../CAD/3d_print/drilling_jig/mast_drill_jig_pin.step) |

**Vor dem Zuschnitt eine Verbindung erproben.** Zwei Reststücke mit Verbinder und M8×40-Klemmhebel montieren. Die Zeichnung setzt 100 mm Verbinderlänge, 78 mm Lochabstand und je 33 mm vom Loch zum Rohrende voraus. Bei 12 mm Spalt beträgt die Einstecktiefe 44 mm je Seite. Bei nur 43 mm ergibt sich ein Spalt von 14 mm. Dann vor dem Einsatz des 33-mm-Anschlags Lochabstände, Rohrlängen und Spaltenabstand neu prüfen.

Eine Stahlbuchse 5,2×12×15 mm einsetzen. Von außen nur eine Rohrwand durchbohren. Buchse entnehmen, Rohr und Lehre zusammen ohne Lösen um 180° wenden und erneut einspannen. Gegenwand von außen bohren. Für die Scharnierflächen das Rohr gegenüber den Verbinderbohrungen um 90° drehen.

![Anschlag für Verbinder, Sichtfenster am Innenstück und Anschlag am Außenstück](../images/h_frame/spreader-drilling.png)

1. **Links, Verbinder.** Bei Anschlag 33 beidseitig nur in der Mitte bohren. Mittelstück und Innenstücke an beiden Enden, Außenstücke nur am inneren Ende bohren.
2. **Mitte, Scharnier am Innenstück.** Anschlag entfernen. 419,5 mm vom äußeren Ende anreißen und den Strich durch die Spitzen des Rautenfensters legen. Die Markierung 32.5 zeigt nach außen. Je Seite fünf Löcher bohren.
3. **Rechts, Scharnier am Außenstück.** Das freie Ende am Anschlag 32.5 anlegen. Je Seite dieselben fünf Löcher bohren.

![Drei Scharnierbohrungen und eine Federknopfbohrung an den beiden Mastenden](../images/h_frame/mast-drilling.png)

An beiden Enden jedes 25-mm-Masts dasselbe Paar gegenüberliegender Flächen bearbeiten. Am Scharnierende zwei Bohrungen Ø5,2 mm im Abstand von 8 mm zur Stirnfläche und je 7 mm beidseits der Mittellinie setzen. Die dritte Bohrung Ø5,2 mm liegt mittig bei **29 mm**. Am anderen Ende mittig bei 13 mm für den Federknopf mit Ø6 mm bohren. Für den Knopf die Buchse 6×12×15 mm verwenden. Alle Bohrungen entgraten.

---

## 4. Teil 2: Komponentenvorbereitung

Dieser Abschnitt behandelt die Vorbereitung der Standardkomponenten vor der Endmontage.

### Schritt 4.1: Koaxiale Speiseleitungen

**Es gibt zwei unterschiedliche Leitungslängen.** In jeder Speisebox verbindet ein kurzes Koaxialkabel SVY-50-3 die N-Buchse (Ende A) mit dem Dipol (Ende B). Es ist **drei Viertel einer Wellenlänge im Kabel** lang. Die vier 50-Ω-Phasenleitungen vom Leistungsteiler zu den Boxen werden dagegen nach dem längsten Verlegeweg bemessen und in [Schritt 6.3](#schritt-63--speisung-der-vier-mittleren-yagis) auf gleiche Phase abgeglichen.

Von innen nach außen folgen **ein einzelner Innenleiter, das Dielektrikum, das Schirmgeflecht und der isolierende Außenmantel**. Der obere Anschluss im rechten Bild entsteht durch Verdrillen des Geflechts.

![Kabelquerschnitt, stufenweise abgesetztes Kabel und seitlich verdrilltes Schirmgeflecht](../images/h_frame/feed-coax.png)

#### Die kurze Leitung von Schirmende zu Schirmende messen

1. **Ausgangslänge berechnen.** Die [GTV 70-14m von DG7YBN](https://dg7ybn.de/432MHz/GTV70_14.htm) verwendet drei Viertel der Wellenlänge im Kabel. Setzen Sie den Verkürzungsfaktor VF Ihrer Kabelrolle bei der Betriebsfrequenz ein. Mit f in MHz und L in mm gilt `L = 0,75 × 299792,458 × VF / f`. Bei 432 MHz und VF = 0,66 beträgt eine Wellenlänge im Kabel etwa 458,0 mm. **Drei Viertel entsprechen etwa 343,5 mm** und einer Phasenverzögerung von 270° in einer Richtung.
2. **Ein Probestück von derselben Rolle abstimmen.** Kalibrieren Sie einen VNA-Port mit Leerlauf, Kurzschluss und Abschlusswiderstand. Legen Sie die Bezugsebene an den nahen Schirmanfang und berücksichtigen Sie die Laufzeit von Adapter und Messaufnahme. Schneiden Sie das ferne Ende gerade ab und lassen Sie es offen. Das Geflecht darf den Innenleiter nicht berühren. Messen Sie beispielsweise von 100 bis 500 MHz. Suchen Sie im Impedanz- oder Smith-Diagramm die Nulldurchgänge des Blindwiderstands bei kleinem Wirkwiderstand. Der erste liegt etwa bei 144 MHz. **Stimmen Sie den zweiten auf 432 MHz ab.** Suchen Sie kein SWR-Minimum.
3. **Maß auf vier Zuschnitte übertragen.** Liegt der zweite Nulldurchgang unter 432 MHz, ist das Probestück zu lang. Kürzen Sie das offene Ende schrittweise und messen Sie nach. Liegt er höher, nehmen Sie ein längeres Probestück. Zur Abschätzung multiplizieren Sie die Probenlänge mit der gemessenen Frequenz und teilen durch die Zielfrequenz. Bei 350 mm und 424 MHz ergibt das etwa 343,5 mm. Nähern Sie sich diesem Wert in kleinen Schritten.

![Grün markiert die geschirmte Länge. Die orangefarbenen Pfeile zeigen die Zugaben für beide Anschlüsse.](../images/h_frame/feed-length.png)

**Der grüne Pfeil reicht vom Schirmende an der N-Buchse bis zum Abzweig des Geflechts an B.** Setzen Sie ein Reststück passend zur Buchse und zu den Kabelschuhen ab. Messen Sie von den ursprünglichen Schnittflächen bis zu den beiden Bezugspunkten. **Zuschnitt = abgestimmte Schirmlänge + Zugabe A + Zugabe B + Reserve zum Kürzen.** Betragen beide Zugaben zusammen 24 mm, nehmen Sie 367,5 mm plus Reserve. Das Kabel ist verkürzt gezeichnet. Die Abisolierlängen sind in den Zugaben bereits enthalten.

Den VF der Rolle können Sie aus dem zweiten niederohmigen Nulldurchgang abschätzen. Multiplizieren Sie 4 mit der Probenlänge in mm und der gemessenen Frequenz in MHz und teilen Sie durch (3 × 299792,458).

> **Hier nur ablängen und kennzeichnen.** Lassen Sie an allen vier Kabeln beide Enden unversehrt. Beim [Verdrahten der Speiseboxen](#speiseboxen-verdrahten) zuerst die Buchse an A anschließen. Am offenen Ende der Probe fehlt die Zugabe für B. Wenn nur bis zur Anschlussebene der N-Buchse kalibriert werden kann, enthält der Messwert die Verzögerung der Buchse. Dann nur bei unverändertem Aufbau vergleichen.

[Abgleich nach DG7YBN](https://dg7ybn.de/Building/Building.htm) · [Impedanzmessung bei offenem Ende](https://practicalantennas.com/measurements/measuring-feedline/measure-velocity/). Eine 3/4-Wellen-Leitung und eine 1/4-Wellen-Leitung transformieren im Idealfall die Impedanz gleich, unterscheiden sich jedoch in der Übertragungsphase um 180°. Verwenden Sie in allen vier Boxen dieselbe Länge. Im Original sind außerdem eine Masseverbindung an der N-Buchse und ein Ferrit am Speisepunkt vorgesehen. Die Länge allein belegt keine ausreichende Mantelwellensperre im gedruckten Gehäuse.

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

> **Schließen Sie zuerst die N-Buchse an A an. Isolieren Sie B erst ab, wenn es durch das Gehäuse und die Ferrithülse zurück in den vorderen Deckel geführt ist.** Die Ringkabelschuhe passen weder durch die hintere 5-mm-Bohrung noch durch die obere 5,5-mm-Bohrung.

Verwenden Sie pro Speisebox ein Stück Koaxialkabel. **Ende A kommt an die N-Buchse, Ende B an die beiden Dipolhälften.** Der vordere Deckel mit der N-Buchse zeigt zu D12, der hintere zum Reflektor. Schichtdicken, Kabelschlaufe und Kabelschuhe sind schematisch dargestellt.

![Speisebox in Einzelteilen und fertig montiert mit Kabelschlaufe, Ferrithülse und N-Buchse](../images/h_frame/feed-box.png)

##### Druckteile und Gewindeeinsätze vorbereiten

1. Prüfen Sie die vier [Druckteile](../CAD/3d_print/feed_box/README.md#deutsche-german). Entfernen Sie Druckreste aus den Durchgangs- und Stufenbohrungen. Prüfen Sie mit einem Kabelrest die obere Bohrung im vorderen Deckel und die Austrittsbohrung im hinteren Deckel. Letztere ist am engsten.
2. Schmelzen Sie pro Box **zehn Messing-Gewindeeinsätze M3×4×5** ein. In den dunkelblauen vorderen Deckel `feed_box_front` kommen drei, in den orangefarbenen T-Isolator `feed_box_isolator` je einer pro Seite und einer von unten, in den grünen hinteren Deckel `feed_box_rear` vier. Der hellblaue Mittelrahmen `feed_box_middle` erhält keine Einsätze. Nach dem Abkühlen die Gewinde prüfen und überstehenden Kunststoff entfernen.

![Vorderer Deckel mit drei Einsätzen, T-Isolator mit drei Einsätzen und hinterer Deckel mit vier Einsätzen](../images/h_frame/feed-inserts.png)

##### N-Buchse an Ende A anschließen

3. Nehmen Sie das Kabel aus [Schritt 4.1](#schritt-41-koaxiale-speiseleitungen). **Schieben Sie zuerst die Crimphülse der N-Buchse über A** zurück auf den Außenmantel. Isolieren Sie A nach den Maßen für Ihre Buchse ab.
4. Löten Sie den Innenleiter an den Mittelkontakt. Legen Sie das Geflecht über den Crimpstutzen des Außenleiters, schieben Sie die Hülse vor und verpressen Sie sie. Prüfen Sie, dass keine Litze den Innenleiter berührt. Lassen Sie B unversehrt.

![Erst die Crimphülse aufschieben, dann die N-Buchse anschließen und das Geflecht am Außenleiter verpressen](../images/h_frame/feed-n-socket.png)

##### Ende B durch das Gehäuse und zurück in den vorderen Deckel führen

5. **Vorderer Deckel.** Schieben Sie den O-Ring von B aus bis zum Flansch an A. Führen Sie B von der Flanschseite durch die 12-mm-Bohrung. Die N-Buchse bleibt außen. Schrauben Sie den Flansch noch nicht fest.
6. **Mittelrahmen.** Richten Sie die großen Bohrungen aufeinander aus. Führen Sie B durch die 12-mm-Bohrung des Rahmens. Die Halbrundnuten zeigen zum hinteren Deckel.
7. **Hinterer Deckel.** Führen Sie B von der Nutseite in die Stufenbohrung und durch die 5-mm-Öffnung nach hinten hinaus. Alle drei Gehäuseteile müssen auf dem Kabel verschiebbar bleiben.

![Von der N-Buchse rechts durch beide Deckel und den Mittelrahmen. Die Schnitte zeigen den Kabelaufbau und die hintere Austrittsbohrung.](../images/h_frame/feed-through.png)

8. **Ferrithülse.** Legen Sie B außen in einer Schlaufe nach oben. Führen Sie das Kabel mit unversehrtem Mantel einmal durch die [Ferrithülse Fair-Rite 2631540002](https://fair-rite.com/product/round-cable-emi-suppression-cores-2631540002/). Die Hülse bleibt außerhalb der Box. Sie hat einen Nenninnendurchmesser von 6,35 mm, einen Außendurchmesser von 14,3 mm und eine Länge von 28,6 mm.
9. **Obere Bohrung.** Führen Sie B erneut durch den vorderen Deckel, diesmal von oben durch die 5,5-mm-Bohrung. Ziehen Sie B an der Innenseite aus der rechteckigen Aussparung. Lassen Sie genug Länge zum Abisolieren und Crimpen. In der Detailansicht rechts ist die äußere Schlaufe weggelassen.

![Links der gesamte Kabelweg über die äußere Schlaufe und die Ferrithülse zurück in den vorderen Deckel, rechts die Aussparung für die Anschlüsse](../images/h_frame/feed-return.png)

> **Vor dem Crimpen den Kabelweg prüfen.** N-Buchse → O-Ring → vorderer Deckel → Mittelrahmen → hintere Austrittsbohrung → äußere Schlaufe → Ferrithülse → obere Bohrung → Anschlussraum. Wenn ein Teil fehlt, ziehen Sie B zurück und fädeln Sie es neu ein.

##### Ende B abisolieren und beide Ringkabelschuhe crimpen

10. Entfernen Sie nur etwa **15 mm Außenmantel**. Legen Sie das Geflecht rundum frei und lassen Sie das weiße Dielektrikum darunter unversehrt.
11. Lösen Sie das Geflecht vom Dielektrikum, führen Sie es seitlich heraus und verdrillen Sie es zu einem Strang. Entfernen Sie dann am Ende des Innenleiters je nach Tiefe der Crimphülse etwa **5 bis 10 mm** Dielektrikum. Lassen Sie die Isolierung an der Verzweigung stehen.
12. Crimpen Sie je einen **Ringkabelschuh RNB-1.25-4** auf den Innenleiter und das verdrillte Geflecht. Prüfen Sie beide Verbindungen durch leichten Zug und legen Sie abstehende Litzen an.

![Außenmantel entfernen, Geflecht seitlich verdrillen, Spitze des Innenleiters abisolieren und beide Kabelschuhe einzeln crimpen](../images/h_frame/feed-lugs.png)

##### T-Isolator, Dipolhälften und Mittelrahmen montieren

13. Stecken Sie eine Zylinderkopfschraube M3×40 von oben durch die Vertiefung im T-Isolator und ziehen Sie sie im unteren Einsatz fest. Das Gewinde ragt nach unten. **Beide seitlichen Einsätze zeigen zum hinteren Deckel.** Die Detailansicht zeigt nur die geraden inneren Rohrenden.

![Schraube von oben und Dipolhälften von beiden Seiten einsetzen. Die beiden Gewindeeinsätze sind von hinten sichtbar.](../images/h_frame/feed-arms.png)

14. **Beide Spitzen zeigen zum hinteren Deckel und damit zum Reflektor, weg von der N-Buchse.** Stecken Sie die kurzen geraden Enden auf die Sechskantzapfen und richten Sie die Bohrungen aus. Zwischen den inneren Stirnflächen bleiben **8 mm** frei. In der Draufsicht liegt der dunkelblaue vordere Deckel mit Buchse oben, der grüne hintere Deckel unten. Beide Spitzenmitten liegen **16,5 mm** hinter der Achse der geraden Innenstücke. Die Biegerichtung ist bei L und R gleich.

![Schritt 14 in Draufsicht. Grün weist zur N-Buchse und zu D12. Beide orangefarbenen Pfeile zeigen 16,5 mm hinter die gestrichelte Bezugslinie zum Reflektor.](../images/h_frame/feed-sweep.png)

**Vor dem Festschrauben beide Spitzen prüfen.** Die graue Strichlinie verlängert die geraden Innenstücke. Beide Hälften müssen in einer Ebene liegen, beide Spitzen auf der Seite der orangefarbenen Pfeile. Zeigt eine Spitze nach vorne, drehen Sie diese Hälfte um 180° um die Achse des geraden Endes und richten die Löcher neu aus. Bei 8,10 mm über Eck und 8,00 mm Rohrinnendurchmesser beträgt das radiale Übermaß etwa 0,05 mm. Die Rohre nicht mit den Schrauben in Position ziehen.

15. Legen Sie die Dipolhälften in die Halbrundnuten des Mittelrahmens. Zentrieren Sie den Isolator und legen Sie die mittlere Schraube in die untere Halbnut. In jedem Fenster vorne muss eine Rohrbohrung sichtbar sein. **Der hintere Deckel bleibt lose auf dem Kabel.**

![Dipol von hinten in den Rahmen einlegen. Rechts sind die Einsätze und Schraubenenden nach der Befestigung zu sehen.](../images/h_frame/feed-cradle.png)

##### Vor dem Umdrehen die Seite des Innenleiters markieren

16. **Blick von hinten, Befestigungsschraube nach unten.** Legen Sie alle vier Boxen so aus. Fertigen Sie zwei L- und zwei R-Boxen. **Ein orangeroter Streifen kennzeichnet den Innenleiter, zwei blaue Streifen das Schirmgeflecht.** Beim Umdrehen zur Buchsenseite vertauschen sich links und rechts. Halten Sie sich an die Markierungen.

| Box | Von hinten | Buchsenseite | Einbau |
|:---|:---|:---|:---|
| L (Standard) | Innenleiter links, Geflecht rechts | Geflecht links, Innenleiter rechts | Obere Reihe, aufrecht |
| R (gespiegelt) | Geflecht links, Innenleiter rechts | Innenleiter links, Geflecht rechts | Untere Reihe, 180° um die Boomachse gedreht |

![Rückansicht. Die L-Box oben bleibt aufrecht, die R-Box unten dreht sich mit dem Boom um 180°. Rechts liegt der Einzelstreifen jeweils links.](../images/h_frame/feed-polarity.png)

> **Vertauschte Anschlüsse an einem Dipol kehren dessen Phase um 180° um.** Links sehen Sie die Markierungen auf der Werkbank, rechts nach dem Einbau vom Reflektor in Richtung D12. Bei allen vier Yagis muss **der Innenleiter links und das Geflecht rechts** liegen. Wären auch die unteren Boxen wie L verdrahtet, arbeiteten die Reihen nach dem Drehen gegenphasig. Gleich starke Felder würden sich in Hauptstrahlrichtung auslöschen, auch bei gutem SWR. Korrigieren Sie zuerst die Verdrahtung, bevor Sie Phasenleitungen kürzen. [Gleichphasige Speisung](https://dg7ybn.de/Phasing/Phasing.htm)

##### Kabelschuhe durch die vorderen Fenster befestigen

17. Schieben Sie den vorderen Deckel beiseite. Legen Sie den Kabelschuh des Innenleiters von der Buchsenseite an die markierte Dipolhälfte. Führen Sie eine Linsenkopfschraube M3×8 durch den Kabelschuh, die vordere Rohrwand und die kleine Bohrung im Isolator. Schrauben Sie sie in den hinteren Gewindeeinsatz.
18. Befestigen Sie den Kabelschuh des Geflechts mit der zweiten Schraube M3×8 an der anderen Hälfte. Richten Sie beide Crimphülsen zur Mitte des Anschlussraums aus. Weder die Kabelschuhe noch einzelne Litzen dürfen den gegenüberliegenden Anschluss oder die mittlere Schraube berühren.

![Links Einbaurichtung der Kabelschuhe und Schrauben, rechts die Anschlüsse einer L-Box von der Buchsenseite](../images/h_frame/feed-terminals.png)

**Blick von der N-Buchse, links die L-Box und rechts die R-Box.** Die orangefarbenen Pfeile zeigen den Anschluss des weiß isolierten Innenleiters, die blauen den des verdrillten Geflechts. Prüfen Sie die Markierungen vor dem Schließen mit dem Multimeter.

![Von der Buchsenseite liegt der Innenleiter bei L rechts und bei R links. Das Geflecht liegt jeweils gegenüber.](../images/h_frame/feed-lr.png)

Die Schnittzeichnung zeigt den vorderen Deckel unten und den hinteren oben. Zwischen dem Rohr mit 10 mm Durchmesser und der hinteren Nut mit 10,2 mm Durchmesser bleiben radial nur 0,1 mm. Beide Kabelschuhe und Schraubenköpfe gehören in die vorderen Fenster.

![Schnitt durch die Anschlüsse mit den Schraubenköpfen vorne und den Gewindeeinsätzen hinten](../images/h_frame/feed-section.png)

##### Gehäuse schließen und Anschlüsse prüfen

19. Ziehen Sie überschüssiges Kabel vorsichtig durch die obere Bohrung zurück. Legen Sie die Anschlüsse in die rechteckige Aussparung. Setzen Sie die langen Nuten des hinteren Deckels auf die Rohre. Die mittlere Schraube ragt unten durch die geteilte Bohrung. Drücken Sie die Deckel von Hand zusammen, ohne Leitungen einzuklemmen.
20. **Drei Schrauben von hinten.** Führen Sie drei Schrauben M3×24 durch den hinteren Deckel und den Mittelrahmen in die vorderen Gewindeeinsätze. Drehen Sie sie zunächst nur so weit ein, dass sich der Flansch noch ausrichten lässt.
21. **Vier Schrauben durch den Flansch.** Legen Sie den O-Ring vollständig in die Nut des vorderen Deckels. Setzen Sie die N-Buchse an und führen Sie vier Schrauben M3×24 durch Flansch, vorderen Deckel und Mittelrahmen in die hinteren Gewindeeinsätze.

![Drei Schrauben von hinten und vier von vorne durch den Flansch, O-Ring zwischen Flansch und vorderem Deckel](../images/h_frame/feed-closure.png)

22. Ziehen Sie die vier Flanschschrauben schrittweise über Kreuz an, dann die drei hinteren Schrauben. Die Flanschdicke beeinflusst die Einschraubtiefe. Prüfen Sie, dass keine Schraube am Bohrungsgrund ansteht und alle Fugen schließen.

![Schraubenköpfe an beiden Seiten, zur besseren Sicht ohne Kabelschlaufe und Ferrithülse](../images/h_frame/feed-screws.png)

23. Richten Sie die äußere Kabelschlaufe aus und schieben Sie die Ferrithülse so weit zurück, dass der Rand der oberen Bohrung frei liegt. Trennen Sie die externe Speiseleitung. Prüfen Sie mit dem Multimeter **den Durchgang vom Mittelkontakt zur markierten Dipolhälfte und vom Buchsengehäuse zur anderen Hälfte sowie die Isolation zwischen den Dipolhälften**. Kennzeichnen Sie die Box mit L oder R und lassen Sie die Markierung am Innenleiteranschluss stehen.

##### Beide Fugen und alle vier Durchführungen abdichten

**Zuerst alle sieben Schrauben festziehen und Durchgang und Polung prüfen. Erst dann abdichten.** Fugen und Öffnungen reinigen und trocknen. Gold kennzeichnet die wasserfeste Silikondichtmasse, die orangefarbenen Pfeile markieren die leeren Nuten.

**Zwei Gehäusefugen.** An beiden Deckeln bildet die Fase mit der geraden Kante des Mittelrahmens außen eine V-Nut. Die Dichtmasse an Vorder- und Rückseite bis zum Nutgrund eindrücken und durchgehend glattstreichen. Besonders an den Ecken auf Lücken achten.

![Links die beiden Fugen ohne Kabelschlaufe und Ferrithülse. Rechts oben die leeren Nuten, darunter die gefüllten Querschnitte](../images/h_frame/feed-seal.png)

**Vier Durchführungen, jede rundum abdichten.** Die Fasen so ausfüllen, dass das Silikon sowohl am Gehäuse als auch am Kabelmantel oder Rohr anliegt.

* **Oben links, Kabelaustritt.** Den Spalt zwischen dem Kabelmantel und der 5-mm-Bohrung im grünen hinteren Deckel rundum abdichten.
* **Oben rechts, Kabeleintritt.** Die Ferrithülse zurückgeschoben lassen. Den Mantel an der oberen 5,5-mm-Bohrung im dunkelblauen vorderen Deckel rundum abdichten.
* **Untere Reihe, beide Dipolhälften.** Die ringförmige Fase an jedem 10-mm-Rohr dort ausfüllen, wo Mittelrahmen und hinterer Deckel das Rohr halten. Auch die verdeckten Rohrseiten und die Übergänge zur Gehäusefuge prüfen.

![Kabelaustritt hinten links oben, Kabeleintritt oben rechts und beide Rohrdurchführungen unten. Gold kennzeichnet die vier Dichtstellen](../images/h_frame/feed-seal-ports.png)

Beide Fugen und alle vier Dichtringe auf Lücken prüfen. Der O-Ring dichtet weiterhin den Flansch der N-Buchse ab. Das Silikon nach Herstellerangabe vollständig aushärten lassen. Erst dann die Ferrithülse wieder an die obere Öffnung schieben, ohne auf die Silikonraupe zu drücken.

![Seiten-, Rück- und Vorderansicht der fertigen Box mit Ferrithülse, Kabelschlaufe und N-Buchse](../images/h_frame/feed-finished.png)

Führen Sie nach der Boom-Montage die Punkte 24 und 25 in [Schritt 5.3](#speisebox-montieren-und-polung-prüfen) aus.

---

### Schritt 5.2: Klappgelenke und Verschlüsse am Yagi-Boom

Der Reflektor sitzt hinten, D12 vorne. Jeder Boom besteht aus drei Abschnitten mit zwei Klappgelenken.

| Boom-Abschnitt | Rohrlänge | Seitlicher Lochabstand hinten | Seitlicher Lochabstand vorne |
|:---|---:|:---:|:---:|
| `yagi_boom_rear.step` | 997,5mm | — | 10mm |
| `yagi_boom_middle.step` | 895mm | 13,5mm | 10mm |
| `yagi_boom_front.step` | 997,5mm | 13,5mm | — |

**Zuerst beide Scharniere, Spannverschluss und Gegenhaken vernieten. Erst danach die gedruckten Passkappen einsetzen.** Die beiden Gelenkachsen liegen auf gegenüberliegenden Seiten des Booms. So lassen sich alle drei Rohre nebeneinanderlegen.

#### Die drei Rohre ausrichten

Hinteres Rohr (blau), Mittelrohr (grau) und vorderes Rohr (grün) in einer Linie auslegen. Die Elementbohrungen zeigen nach oben. Am Mittelrohr gehört das Ende mit 13,5 mm seitlichem Lochabstand nach hinten, das mit 10 mm nach vorn. Die orangefarbenen Punkte markieren die Drehachsen, die gebogenen Pfeile die Klapprichtung.

![Das Vorder- und Hinterrohr klappen auf entgegengesetzte Seiten des Mittelrohrs](../images/h_frame/boom-handing.png)

Das Modell hat zwei Spalte von je **5 mm** bei **2900 mm** Gesamtlänge. Ein Paar [Passkappen](../CAD/3d_print/boom_hinge/README.md#deutsche-german) außerhalb der Rohre zusammenstecken und die gemeinsame Dicke der Absätze messen. Beim Probesatz `_5mm` sind es zweimal 2,5 mm, beim ursprünglichen Paar zweimal 3,4 mm, also 6,8 mm. Größen nicht mischen. Die Rohrenden offen lassen und beide Spalte sowie die Lochbilder mit den Beschlägen prüfen.

#### Beschläge anlegen und vernieten

Pro Gelenk zwei 20-mm-Gänsehalsscharniere aus Eisen, einen kleinen Doppelfeder-Spannverschluss ohne Schlossloch und einen Gegenhaken A320B-0-2 verwenden. Der Lochabstand gilt von Mitte zu Mitte am selben Rohr. Die dargestellten Beschläge sind den Originalteilen und den Bohrbildern nachgebildet. Vor dem Nieten die vorhandenen Teile anprobieren.

| Montagefläche und Beschlag | Lochabstand | Rundkopf-Blindniete M4×5 je Gelenk |
|:---|:---|:---|
| Je ein Scharnier auf der Elementseite und auf der Unterseite | 17,5 mm je Blatt | 4 oben, 4 unten |
| Gegenüber den Drehzapfen, Haken am vorderen Ende des Hinter- oder Mittelrohrs | 10 mm | 2 |
| Auf derselben Seite, Verschlussgrundplatte am hinteren Ende des Mittel- oder Vorderrohrs | 13,5 mm | 2 |

![Offene Rohrenden mit Scharnieren und Verschluss, rechts die Niete oben, an der Verschlussseite und unten](../images/h_frame/boom-joint-hardware.png)

1. Beide Rohre fluchtend abstützen und die Beschläge provisorisch fixieren. **Die oberen und unteren Drehzapfen eines Gelenks müssen auf derselben Seite in einer Achse liegen.** Prüfen, ob der Querstift in den Haken greift. Beide Gelenke zur Probe zusammenklappen. Liegen die Rohre nebeneinander, den Boom wieder strecken und beide Spalte nachmessen.
2. Je Scharnierblatt zwei Niete setzen. Hebel und Federbügel so weit wegklappen, dass beide Bohrungen der Grundplatte frei sind. Gegenhaken und Grundplatte auf der den Zapfen gegenüberliegenden Seite vernieten. Die seitlichen Bohrungen auf der Zapfenseite frei lassen. Die mittlere Ansicht rechts blendet Hebel und Federn aus, damit die Bohrungen der Grundplatte sichtbar sind. Den Verschluss montiert lassen.
3. Pro Gelenk werden **12 Niete** benötigt, pro Boom 24, für vier Yagis 96 und für acht 192. Beweglichkeit prüfen und lose Nietdorne und Späne aus den Rohren entfernen.

#### Passkappen einsetzen

Nach dem Vernieten den Verschluss öffnen und die Rohre nebeneinanderklappen. In das nach vorn weisende Ende mit Gegenhaken kommt `boom_hinge_cap_front` (blauer Vorsprung), in das nach hinten weisende Ende mit Spannverschluss `boom_hinge_cap_rear` (orangefarbene Vertiefung). Beim 5-mm-Paar tragen beide Dateien den Zusatz `_5mm`.

![Rohre nach dem Vernieten zusammenklappen, beide Passkappen einstecken und bis zum Absatz einschieben](../images/h_frame/boom-joint.png)

Die 18×18 mm großen Vierkantzapfen je 6 mm einschieben, bis der Absatz an der Schnittfläche anliegt. Bei Widerstand auf Grate und vorstehende Schließköpfe prüfen. Die Kappen nie mit dem Verschluss einziehen. [Schnitt durch Kappen und Niete](../CAD/3d_print/boom_hinge/README.md#deutsche-german)

#### Einhängen und spannen

![Oben den Querstift einhängen, unten beide Rohre strecken und den Hebel zum Rohr drücken](../images/h_frame/boom-toggle.png)

1. **Querstift einhängen.** Die Rohre wie in der oberen Reihe leicht angewinkelt halten. Den Hebel anheben und den Querstift zwischen den Federn über die Kante in den Haken führen.
2. **Hebel schließen.** Die Rohre abstützen und langsam strecken. Den Vorsprung in die Vertiefung führen und den Hebel wie unten gezeigt zum Rohr drücken. Der Querstift muss im Haken bleiben, beide Federn müssen gleichmäßig ziehen.
3. **Beide Gelenke prüfen.** Der Boom muss gerade sein, die Absätze müssen anliegen und die Gelenke spielfrei schließen. Die Abstände der Schnittflächen mit dem Messschieber prüfen. Zum Öffnen die Rohre abstützen, den Hebel anheben, den Querstift aushängen und zur Zapfenseite klappen.

![Geschlossenes Gelenk von der Scharnier- und Verschlussseite sowie beide Rohrenden nach dem Zusammenklappen](../images/h_frame/boom-joint-installed.png)

### Schritt 5.3: Parasitäre Elemente und Speisebox montieren

Für jede Yagi benötigen Sie 13 Halterungen `element_mount`, 13 Schrauben M3x40 mit Teilgewinde und 13 Flügelmuttern M3. Für die Speisebox kommt eine weitere Flügelmutter M3 hinzu.

Klappen Sie den Boom auf und verriegeln Sie ihn. Messen Sie alle Lochmitten von der **hinteren Schnittfläche des hinteren Abschnitts** aus.

| Abschnitt | Reihenfolge von hinten nach vorne | Lochmitten (mm) |
|:---|:---|:---|
| Hinten | Refl, DE, D1, D2, D3, D4, D5 | 40 · 144,5 · 193 · 286 · 468 · 681 · 928 |
| Mitte | D6, D7, D8 | 1192 · 1477 · 1764 |
| Vorne | D9, D10, D11, D12 | 2054 · 2345 · 2627 · 2860 |

![Schraube durch Element, Halter und Boom mit Flügelmutter unten](../images/h_frame/element-mount.png)

1.  **Halterung aufsetzen.** Setzen Sie `element_mount` mit der Betriebsnut quer zum Boom auf. Legen Sie das zugehörige Element in die Nut und richten Sie seine mittlere Bohrung auf die Halterung und die Ø3,3mm-Bohrung im Boom aus.
2.  **Element befestigen.** Stecken Sie die Teilgewindeschraube M3x40 von der Elementseite durch und drehen Sie die Flügelmutter auf der gegenüberliegenden Seite auf. Montieren Sie so alle 52 parasitären Elemente.

#### Speisebox montieren und Polung prüfen

Die folgenden Punkte schließen an Punkt 23 im Abschnitt [Speiseboxen verdrahten](#speiseboxen-verdrahten) an.

24. Setzen Sie die Speisebox mit der unteren Nut auf den Boom. Die N-Buchse zeigt zu D12, beide Dipolenden sind zum Reflektor gebogen. Führen Sie die mittlere Schraube durch die Bohrung **144,5 mm** vom hinteren Boomende und sichern Sie sie mit einer M3-Flügelmutter. Die Spitzen sind um 16,5 mm nach hinten versetzt. Die Mittelpunkte der Stirnflächen liegen daher **128 mm** vom hinteren Boomende entfernt (144,5 − 16,5).

![Befestigungsschraube durch den Boom und Flügelmutter auf der Gegenseite](../images/h_frame/feed-mount.png)

25. Montieren Sie die L-Boxen oben aufrecht. Drehen Sie die R-Boxen für die untere Reihe um 180° um die Boomachse. Vom Reflektor in Richtung D12 gesehen muss **jede Markierung des Innenleiters links vom jeweiligen Boom** liegen. Links zeigt der grüne Pfeil zu D12, die orangefarbenen Pfeile zeigen zum Reflektor. Rechts kennzeichnet das orangerote Band die Dipolhälfte am Innenleiter und das blaue Band die am Schirmgeflecht.

![Beide Dipolenden sind zum Reflektor gebogen. Von hinten sind die Markierungen in beiden Reihen links.](../images/h_frame/feed-orientation.png)

#### Eine Yagi zusammenlegen

1. Speiseleitung trennen, den Boom abstützen und vom Mast abziehen. Der T-Verbinder bleibt am Mittelrohr. Die Flügelmutter der Speisebox lösen und die Box mit beiden Armen des gespeisten Elements abnehmen.
2. Alle 13 parasitären Elemente bleiben auf ihren Mittelschrauben. Jeweils die Flügelmutter lockern, das Element aus der Betriebsnut heben, in die schräge Transportnut drehen und von Hand festziehen. Alle Elemente in dieselbe Richtung drehen.

![Das Element anheben, um die Mittelschraube drehen und in die schräge Nut absenken](../images/h_frame/element-parking.png)

Bei Reflektor, D1 und D2 auf benachbarte Halter, Schraubenköpfe und Elemente achten. Bei Kontakt die Lage prüfen. Das Element keinesfalls mit der Mutter in die Nut zwingen.

3. Beide Verschlüsse öffnen und die Querstifte aushängen. Die losen Federbügel anlegen und das Hinter- und Vorderrohr auf entgegengesetzte Seiten des Mittelrohrs klappen. Darauf achten, dass der Bügel nicht am Vorderrohr oder an D11 anliegt. Die Enden von D6 und D10 sowie D7 und D9 im Blick behalten. Bei Berührung wieder etwas öffnen und die Lage prüfen. Das Bündel an zwei Stellen abseits von Gelenken und Haltern mit Gurten sichern. Beim Aufbau erst den Boom strecken und verriegeln, dann die Elemente in die Betriebsnuten drehen und zuletzt die Speisebox montieren.

![Nach Abnehmen der Speisebox die 13 Elemente eindrehen, beide Rohrenden umklappen und das Bündel mit zwei Gurten sichern](../images/h_frame/yagi-stow.png)

---

## 6. Teil 4: Endmontage

### Schritt 6.1 – H-Rahmen für vier Yagis

Zuerst die beiden mittleren Spalten mit vier Yagis aufbauen. Die Zeichnungen zeigen vereinfachte Beschläge. Die gekauften Teile vor der Montage prüfen.

#### Mittelhalter und Schnellwechselplatte

![Vierkantmuttern, vier Rändelschrauben mit Federn und Sicherungsmuttern von unten](../images/h_frame/captive-clamp.png)

Das Mittelstück erhält nur die beiden seitlichen Lochpaare. Das Stativgewinde sitzt im gedruckten Unterteil. Die M5-Schrauben verlaufen neben dem Rohr.

1. **Vor dem Vernieten der Verbinder** ein 1/4″-20-UNC-Gewinde in die 20 mm tiefe Bodenbohrung schneiden. Vier M5-Vierkantmuttern von den Stirnseiten einschieben. Unterteil mittig am 188-mm-Rohr ausrichten. Bis zu jedem Rohrende bleiben 64 mm.
2. Je eine Feder WL10-20 in die vier Senkungen setzen. Den Anschlag am Oberteil zu D12 richten. Vier M5×50-Rändelschrauben durch die Federn stecken und stufenweise über Kreuz anziehen.
3. Schraubenkopf festhalten und von unten je eine M5-Sicherungsmutter mit Polyamidring nach außen anbringen. Etwa 2 mm Gewinde vorstehen lassen. Drei freie Umdrehungen prüfen, wieder festziehen. Die Platte mit **einer Schraube 1/4″-20 UNC** befestigen. Freigang der vier Schraubenspitzen und Einschraubtiefe prüfen.

[Mittelhalter mit unverlierbaren Schrauben](../CAD/3d_print/power_divider_mount/CAPTIVE.md#deutsche-german) · [Probestück](../CAD/3d_print/power_divider_mount/captive_fit.step)

![Eine Plattenschraube und zwei fest vernietete Verbinder am Mittelstück](../images/h_frame/tripod-plate.png)

#### Verbinder und Innenstücke

Je einen Verbinder auf beide Enden des Mittelstücks setzen. Am festen Ende auf jeder Seite einen Blindniet Ø5 mm setzen, insgesamt vier. Den Klemmbereich nach der gemessenen Materialdicke wählen. Die andere Hälfte beider Verbinder und **beide Enden beider Innenstücke** bleiben steckbar.

![Feste Seite mit zwei Nieten, Steckseite und Schraube im Rohrspalt](../images/h_frame/coupler.png)

Die Schraube des M8×40-Klemmhebels läuft im **12 mm breiten Spalt zwischen den Rohrenden**. Seitenlöcher der Steckseite ausrichten. Prüfen, dass die Schraube keine Rohrkante berührt, dann festziehen. Hebel nach außen stellen und auf Verschieben und Verdrehen prüfen.

#### Scharniere und Maststücke

Je zwei linke und rechte 90°-Klappscharniere verwenden. An jedem Innenstück eines oben und eines unten ansetzen. Provisorisch befestigen und prüfen, dass die Masten nach innen klappen und bei 90° einrasten. Die beiden Blätter sind zur Darstellung der Löcher einzeln gezeigt. Das Scharnier bleibt zusammengebaut.

![Fünf Niete an der Traverse, drei am Mast und Entriegelung am Scharnier](../images/h_frame/hinge.png)

Je Scharnier **fünf Blindniete M5×6 an der Traverse und drei am Mast** setzen, insgesamt 32. Am Mast nur die am beweglichen Blatt anliegende Wand vernieten. Die drei Gegenlöcher bleiben frei. Entriegelung und Feder auf Freigang prüfen.

**Federknopf einsetzen.** Die V-Feder zusammendrücken und mit der Biegung voran ins freie Mastende schieben. Den einzelnen Knopf zur Bohrung im T-Verbinder ausrichten. Er muss durch eine der Ø6-mm-Bohrungen 13 mm vom Rohrende springen. Eindrücken und prüfen, ob er frei zurückfedert.

![V-Feder mit der Biegung voran einführen, Knopf in einer Rohrwand einrasten lassen und Rücklauf prüfen](../images/h_frame/spring-button.png)

![Innenstücke einstecken und die vier Maststücke ausklappen](../images/h_frame/inner-frame.png)

Beide Seiten abstützen. Die längeren freien Enden der Innenstücke zur Mitte hin einstecken, ausrichten und festklemmen. Alle vier Maststücke ausklappen und einrasten lassen. Die Traverse ist **2244 mm** lang. Der Abstand der Mastachsen beträgt **1415 mm**. Mit unabhängiger Fangleine in geringer Höhe Halt und Freiraum am Stativkopf prüfen, bevor die Antennen angebracht werden.

### Schritt 6.2: Yagis am H-Rahmen montieren

#### T-Verbinder am Boom vernieten

Mit montierten Elementen und Speisebox die Balance prüfen. Die Mitte des Verbinders bei allen vier Booms im gleichen Abstand von der hinteren Schnittfläche anzeichnen. Im Modell beträgt der Abstand **1438,5 mm**. Die STEP-Datei des Booms enthält diese Montagebohrungen noch nicht.

![Platten und Halbschalen des T-Verbinders am Boom, im Schnitt die drei Lagen für jeden Niet](../images/h_frame/t-rivets.png)

Zwei Halbschalen `boom_sleeve` um den 20-mm-Boom legen und beide Platten des 25×25-mm-T-Verbinders darüberlegen. Die Teile ausrichten und die Bohrungen auf den Boom übertragen. **Von jeder Seite einen Blindniet M5×8 durch die äußere Platte, eine Halbschale und die anliegende Boomwand setzen.** Beide Schließköpfe bilden sich im Boom. Die Mastaufnahme bleibt frei.

#### Mast einstecken und sichern

![Federknopf eindrücken, T-Verbinder aufschieben und nach dem Einrasten die Flügelschraube festziehen](../images/h_frame/boom-socket.png)

1. **Yagis ausrichten.** Die beiden Yagis mit L-Boxen aufrecht montieren, die beiden mit R-Boxen um 180° um die Boomachse drehen.
2. **T-Verbinder aufstecken.** Die Flügelschraube M6×30 durch die Mitte der Platten stecken und die Flügelmutter M6 lose aufdrehen. Den Boom abstützen, den Federknopf am Mastende eindrücken und den Verbinder aufschieben. Erst wenn der Knopf aus der Plattenbohrung springt, die Schraube festziehen.
3. **Sicherung prüfen.** Den Boom abstützen, die Schraube etwas lösen und prüfen, ob der Knopf den Verbinder hält. Die Schraube wieder festziehen. Zum Abnehmen den Boom abstützen, die Schraube lösen, den Knopf eindrücken und den Boom samt Verbinder vom Mast abziehen.
4.  **Ausrichtung prüfen.** Die vier Booms müssen parallel liegen und mit D12 in dieselbe Richtung zeigen. Die jeweils gleich nummerierten Elemente liegen in einer gemeinsamen Ebene quer zu den Booms.
5.  **Polung prüfen.** Stellen Sie sich vor dem Anschließen der Phasenleitungen hinter die Reflektoren und blicken Sie in Richtung D12. Prüfen Sie an jeder Yagi die Markierung für den Innenleiter aus Schritt 5.1. **Alle vier Markierungen sollten links vom jeweiligen Boom liegen.**

Beide L-Boxen sitzen oben, die umgedrehten R-Boxen unten. Der vertikale Achsabstand beträgt 1506 mm.

![Zwei aufrechte Yagis oben, zwei umgedrehte unten](../images/h_frame/mount-yagis.png)

### Schritt 6.3 – Speisung der vier mittleren Yagis

Den Leistungsteiler parallel zu den Booms auf die beiden Auflagen des [Mittelhalters](../CAD/3d_print/power_divider_mount/README.md#deutsche-german) legen. Die Schulter am Anschlag anlegen und das Rohr mit Federclips oder Klettbändern befestigen. Von den Reflektoren aus in Richtung D12 gesehen weisen die vier Abgänge X-förmig zu den vier Yagis. Die gemeinsame N-Buchse zeigt zu den Reflektoren.

![Teiler in beide Clips einsetzen und Gehäuse bis zum Anschlag schieben](../images/h_frame/divider-clips.png)

#### Vier Phasenleitungen ablängen und abgleichen

**Bei einem gleichphasigen Vierfachteiler mit gleicher Leistungsverteilung und 50-Ω-Ausgängen brauchen Sie vier 50-Ω-Leitungen gleicher elektrischer Länge.** Die gemeinsame Länge richtet sich nach dem längsten Verlegeweg. Weder ein Vielfaches einer halben Wellenlänge noch ein ungerades Vielfaches einer Viertelwellenlänge ist vorgeschrieben. Die 343,5 mm in [Schritt 4.1](#schritt-41-koaxiale-speiseleitungen) gelten nur für das Beispiel in der Box. Dient eine Leitung selbst als Impedanztransformator, gelten die Maße des jeweiligen Netzwerks. [DG7YBN zur Speisung von Arrays](https://dg7ybn.de/Phasing/Phasing.htm)

![Rückansicht der vier Phasenleitungen und der X-förmig angeordneten Ausgänge](../images/h_frame/four-way.png)

1. **Alle vier Wege messen.** Legen Sie eine Schnur von der Anschlussebene jedes Teilerausgangs entlang der Befestigungspunkte an Traverse, Mast und Boom bis zur Anschlussebene der jeweiligen N-Buchse. Halten Sie Scharniere, Verschlüsse und Druckknöpfe frei. Berücksichtigen Sie Biegeradien, Steckvorgang und Schwenkbewegung. Wählen Sie den längsten Weg. Entlang der Achsen der Zeichnung ergeben sich etwa 707,5 + 753 + (1438,5 − 144,5) = **2754,5 mm** pro Leitung. Das ist nur eine Mengenabschätzung ohne Anschlussversatz, Bögen und Stecker.
2. **Ein Steckerpaar zur Probe montieren.** Messen Sie den Abstand der beiden Steckerebenen am fertigen Muster und ziehen Sie die ursprüngliche Zuschnittlänge ab. Das ergibt den Längenzuwachs durch beide Stecker. **Zuschnitt = längster Weg − Längenzuwachs + Reserve zum Abgleich.** Bei 2860 mm Weg, 30 mm Zuwachs und 20 mm Reserve schneiden Sie vier Stücke von je **2850 mm** von derselben Rolle ab. Setzen Sie Ihre eigenen Maße ein.
3. **Je einen Stecker montieren, das andere Ende gerade abschneiden und offen lassen.** Nummerieren Sie die Kabel von 1 bis 4. Kalibrieren Sie den VNA und lassen Sie Adapter, Bezugsebenen und Kabelführung unverändert. Vergleichen Sie beim Frequenzdurchlauf die Steigungen der S11-Phasen oder die Hin- und Rücklaufzeiten. Nehmen Sie die elektrisch kürzeste Leitung, die auch nach Montage des zweiten Steckers für den längsten Weg reicht, als Referenz. Kürzen Sie nur nacheilende Leitungen in kleinen Schritten und messen Sie nach. Zu kurze Leitungen ersetzen.
4. **Zweite Stecker montieren und prüfen.** Verwenden Sie gleiche Stecker und Abisoliermaße. Kalibrieren Sie beide Ports bis zu den Steckerebenen. Vergleichen Sie die entfalteten S21-Phasen und Laufzeiten über das Arbeitsband. Die Phasendifferenz zur Referenz sollte **bei 432 MHz nahe 0°** liegen, die Einfügedämpfung ähnlich sein. Ein einzelner Messpunkt kann einen Unterschied von einer ganzen Wellenlänge verdecken.

![Oben durchläuft das Signal bei offenem Ende den orangefarbenen Abschnitt bei S11 zweimal. Unten misst S21 die einfache Strecke.](../images/h_frame/feed-phase-match.png)

**Phasendifferenz in Überlänge umrechnen.** Schließen Sie zuerst ganze Perioden durch einen Frequenzdurchlauf aus. Bilden Sie bei gleicher Frequenz Δφ = Phase des Prüflings − Phase der Referenz. Ein negativer Wert bedeutet Nacheilen. Verwenden Sie den VF der Phasenleitung in `λg = 299792,458 × VF / f` mit f in MHz und λg in mm.

| Messung | Überlänge bei Nacheilen | Beispiel bei 432 MHz und VF = 0,66 |
|:---|:---|:---|
| S11 bei offenem Ende, Hin- und Rückweg | −Δφ × λg / 720° | −8° ergeben etwa 5,1 mm |
| S21 im Durchgang, einfacher Weg | −Δφ × λg / 360° | −4° ergeben etwa 5,1 mm |

Beide Zeilen beschreiben denselben Fehler. **Die Korrekturen nicht addieren.** Kürzen Sie keine voreilende Leitung. Beim Ersetzen eines Steckers die dafür verbrauchte Kabellänge berücksichtigen und erneut messen. [Kabelphase bei Keysight](https://www.keysight.com/content/dam/keysight/en/doc/gate/application-notes/5992-0604.pdf#page=8) · [Laufzeit bei Reflexion und Transmission](https://helpfiles.keysight.com/csg/m9485a/tutorials/comparing_the_pna_delay_functions.htm)

5. **Jeden Zweig prüfen.** Messen Sie möglichst vom gemeinsamen Eingang bis zum Ende jeder Phasenleitung. Schließen Sie die übrigen Zweige mit 50 Ω ab. Stimmen die Kabel einzeln überein, die Zweige aber nicht, prüfen Sie zuerst Teiler und Anschlüsse. Blicken Sie vor dem Anschließen der Antennen vom Reflektor zu D12. Alle vier Innenleitermarkierungen müssen links liegen.
6. **Befestigen und nachmessen.** Schließen Sie alle vier Leitungen an und befestigen Sie sie. Bewegen Sie den Stativkopf langsam und prüfen Sie Kabelführung, Zugfreiheit und Bodenabstand der hinteren Boomenden. Messen Sie das SWR über das Betriebsband am Teilereingang. Trennen Sie den VNA und schließen Sie die Hauptspeiseleitung an.

### Schritt 6.4 – Erweiterung auf acht Yagis

Grün kennzeichnet die beiden neuen äußeren Spalten. Das Mittelstück, beide Innenstücke und die vier Maststücke bleiben erhalten. Anlage absenken und abstützen. Vor der Erweiterung Kabel, Teiler und Antennen abnehmen.

![Grüne Außenteile mit Verbindern auf die freien Enden der Innenstücke schieben](../images/h_frame/outer-frame.png)

1. **Zwei Außenstücke vorbereiten.** Je einen Verbinder mit zwei gegenüberliegenden Nieten am inneren Ende des 1016-mm-Außenstücks befestigen. Die Öffnung weist zur Mitte. Vier weitere Maststücke und je zwei linke und rechte Scharniere montieren. Das Muster mit fünf plus drei Nieten aus Schritt 6.1 erfordert weitere 32 Niete.
2. **Außenstücke ansetzen.** Beide Verbinder auf die freien Enden der Innenstücke schieben. Seitenlöcher ausrichten, beide 12-mm-Spalte prüfen und Hebel festziehen. Masten ausklappen und verriegeln. Die Traverse misst **4300 mm**. Der Abstand der Boomachsen beträgt waagerecht **1415 mm** und senkrecht **1506 mm**.
3. **Yagis montieren.** Vier weitere Yagis mit je zwei L- und R-Boxen bauen. Nach Schritt 6.2 oben vier aufrechte und unten vier umgedrehte Yagis montieren. Parallelität prüfen. Vom Reflektor zu D12 gesehen liegen alle acht Innenleitermarkierungen links.

![Acht Yagis mit den äußeren Spalten in Grün](../images/h_frame/array-8.png)

**Anforderung an die Speisung.** Alle acht Strahler gleich gepolt und phasengleich speisen. Bei 432 MHz die vollständigen Wege von derselben Bezugsebene zu allen acht Speisepunkten einschließlich Teiler und Kabeln vergleichen. Schritt 6.3 zeigt nur die Viererspeisung. Die Auslegung und Verdrahtung eines Achtfachnetzes ist hier offen.

Für den erweiterten Aufbau liegt keine Tragfähigkeitsprüfung vor. Vor dem Anheben Last, Balance, Rahmen, Platte, Kopf, Stativ und Bewegungsraum prüfen.

### Schritt 6.5 – Abbau und Transport

[Jede Yagi einzeln zusammenlegen](#eine-yagi-zusammenlegen). Der T-Verbinder bleibt am Boom.

Rahmen abstützen und Kabel, Teiler und Yagis abnehmen. Bei acht Yagis zuerst die Außenstücke abziehen. Die mittleren Klemmhebel lösen, beide Innenstücke herausziehen und erst dann die Masten entriegeln und zur Mitte einklappen. Halter und beide inneren Verbinder bleiben auf dem Mittelstück. Die äußeren Verbinder bleiben an den Außenstücken.

![Eingeklappte Innen- und Außenstücke sowie Mittelstück mit beiden Verbindern](../images/h_frame/stow.png)
