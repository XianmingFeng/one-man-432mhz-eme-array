# Anleitung zur Antennenfertigung und Montage

## 1. Einführung

Dieses Dokument bietet eine Schritt-für-Schritt-Anleitung zur Fertigung und Montage aller Komponenten für das portable 432MHz EME Yagi-Array.

**Wichtiger Hinweis:** Bitte folgen Sie den Schritten in der angegebenen Reihenfolge. Einige Schritte (wie der 3D-Druck) erzeugen Werkzeuge (Bohrschablonen), die für spätere Schritte (wie die Aluminiumbearbeitung) benötigt werden.

Die vollständige Stückliste (BOM) finden Sie in der Hauptdatei [README.md](/README.md).

---

## 2. Benötigte Werkzeuge

Stellen Sie vor Beginn sicher, dass die folgenden grundlegenden Werkzeuge vorhanden sind:

* 3D-Drucker
* Handbohrmaschine oder Ständerbohrmaschine
* Handsäge (für Aluminium)
* Manuelle Blindnietzange
* Lötkolben (zum Einsetzen von Gewindeeinsätzen)
* Innensechskantschlüsselsatz (M3)
* Abisolierwerkzeug / Koaxkabelschneider
* Crimpzange (für RNB-1.25-4 Kabelschuhe)
* Vektorieller Netzwerkanalysator (VNA) (dringend empfohlen, um die Koaxlänge zu prüfen)
* Permanentmarker

---

## 3. Teil 1: Komponentenfertigung

Dieser Abschnitt behandelt die Herstellung aller kundenspezifischen Teile aus Rohmaterialien.

### Schritt 3.1: 3D-Druck

Dies ist der **erste** Fertigungsschritt. Die 3D-gedruckten Teile, insbesondere die Bohrschablonen, werden für die Aluminiumbearbeitung benötigt.

1.  Wechseln Sie in das Verzeichnis `/CAD/3d_print/`.
2.  Lesen Sie die allgemeinen 3D-Druckempfehlungen in der Hauptdatei `README.md`.
3.  **Entscheidend:** Lesen Sie vor dem Drucken die jeweilige `README.md` Datei *in jedem Unterverzeichnis* (z. B. `feed_box/`, `element_mount/`, `drilling_jig/`). Diese Dateien enthalten wichtige Hinweise zu Druckausrichtung, Stützstrukturen und benötigter Hardware.
4.  Drucken Sie alle benötigten Teile und achten Sie besonders auf die Teile im Verzeichnis `drilling_jig/`, die für Schritt 3.2 benötigt werden.

> **WICHTIG:** Ohne vorherigen Druck der `drilling_jig` Teile wird die präzise manuelle Bearbeitung der Aluminiumrohre äußerst schwierig.

### Schritt 3.2: Aluminiumbearbeitung

Dieser Schritt umfasst das Zuschneiden und Bohren aller Aluminiumkomponenten für Elemente, Booms und H-Frame.

#### 3.2.1. Yagi-Elemente (Reflektor & Direktoren)

Schneiden Sie die parasitären Elemente (8mm-Rohre) auf die vollständige **"Final BC Length"** in der folgenden Tabelle. Die Spalte "Drilling Midpoint" gibt den **Mittelpunkt des Elements** an; dort muss das Befestigungsloch gebohrt werden.

Verwenden Sie `element_drill_jig.step` (aus dem Verzeichnis `../3d_print/drilling_jig/`), damit das Loch exakt in der Mitte gebohrt wird. Sie benötigen 4 identische Sätze.

| Element | Menge (pro Yagi) | Durchmesser (mm) | **Volle Schnittlänge (mm)** (Final BC Length) | **Bohrmittelpunkt (mm)** (Half L) |
|:---|:---|:---|:---|:---|
| Refl | 1 | 8 | 330.7 | 165.35 |
| D1 | 1 | 8 | 311.7 | 155.85 |
| D2 | 1 | 8 | 306.7 | 153.35 |
| D3 | 1 | 8 | 294.7 | 147.35 |
| D4 | 1 | 8 | 288.7 | 144.35 |
| D5 | 1 | 8 | 284.7 | 142.35 |
| D6 | 1 | 8 | 281.7 | 140.85 |
| D7 | 1 | 8 | 277.2 | 138.6 |
| D8 | 1 | 8 | 273.7 | 136.85 |
| D9 | 1 | 8 | 270.7 | 135.35 |
| D10 | 1 | 8 | 268.7 | 134.35 |
| D11 | 1 | 8 | 266.7 | 133.35 |
| D12 | 1 | 8 | 258.7 | 129.35 |

*Hinweis: Das gespeiste Element (DE) ist ein 10mm-Rohr und wird als Teil der Feedbox-Baugruppe vorbereitet (Teil 5.1).*

#### 3.2.2. Yagi-Booms & H-Frame

Bearbeiten Sie die Aluminium-Vierkantrohre für die Yagi-Booms und den H-Frame gemäß den `.step` Dateien im Verzeichnis `/CAD/aluminum_pipe/`.

**Fertigungsempfehlungen:**
* **Manuell (DIY):** Schneiden Sie die Teile mit einer Handsäge zu. Verwenden Sie eine Ständerbohrmaschine und die unten aufgeführten [Bohrlehren](../CAD/3d_print/drilling_jig/README.md#deutsche-german). Bohren Sie jede Rohrwand einzeln von außen.
* **Professionell (CNC):** Die `.step` Dateien sind CAM-fähig und können direkt an einen Bearbeitungsdienst für Laserschneiden oder CNC-Fräsen gesendet werden.

**Bearbeitungsübersicht:**

| Modul | Teiledatei(en) | Material | Menge | Wichtige Bearbeitungshinweise |
|:---|:---|:---|:---|:---|
| **Yagi-Booms** | `yagi_boom_front.step`<br>`yagi_boom_middle.step`<br>`yagi_boom_rear.step` | 20x20x1mm Vierkantrohr | Je 4<br>(12 insgesamt) | • Gemäß STEP-Datei auf Länge schneiden.<br>• Elementlöcher bohren.<br>• **Entscheidend:** Die Elementseiten mit `hinge_drill_jig_17_5.step` bohren. Rohr um 90° drehen und dasselbe Ende mit `hinge_drill_jig_10.step` oder `hinge_drill_jig_13_5.step` bearbeiten. |
| **H-Frame** | `stacking_vertical_mast.step` | 25x25x1mm Vierkantrohr | 4 | • Bildet die beiden vertikalen Beine.<br>• **Entscheidend:** `mast_drill_jig_hinge.step` am Scharnierende und `mast_drill_jig_pin.step` am Stiftende verwenden. |
| **H-Frame** | `stacking_horizontal_spreader.step` | 30x30x1mm Vierkantrohr | 1 | • Zentraler horizontaler Träger.<br>• **Entscheidend:** Für Scharnierlöcher `spreader_drill_jig.step` verwenden. |
| **Adapter** | `boom_sleeve.step` | 25x25x2.5mm Vierkantrohr | 8 | • Passt den 20mm Boom an den 25mm T-Verbinder an.<br>• **Herstellung:** Rohr der Länge nach halbieren. Geringe Präzision ausreichend. |

---

## 4. Teil 2: Komponentenvorbereitung

Dieser Abschnitt behandelt die Vorbereitung der Standardkomponenten vor der Endmontage.

### Schritt 4.1: Koaxiale Speiseleitungen

Jede der vier Yagis benötigt eine 3/4-Wellenlängen-($3/4 \lambda$) Koax-Speiseleitung (Balun).

1.  **Verkürzungsfaktor (VF) prüfen:** Der VF für SVY-50-3 Koax beträgt ungefähr **0.66**. Für beste Ergebnisse messen Sie den genauen VF Ihres Koaxkabels mit einem VNA.
2.  **Länge berechnen:** Die Formel lautet: $(\text{Wellenlänge} \times 0.75) \times \text{VF}$.
    * Beispielrechnung: $(69.4 \text{ cm} \times 0.75) \times 0.66 = \mathbf{34.353 \text{ cm}}$
3.  **Kabel zuschneiden:** Schneiden Sie **4** identische Längen SVY-50-3 Koax gemäß Ihrer Berechnung.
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

### Schritt 5.1: Feedbox- & gespeistes-Element-Montage

Dies ist ein kritischer Schritt, der besondere Aufmerksamkeit erfordert. Sie bauen **zwei Paare** gespiegelter Feedboxen.

> **KRITISCHE WARNUNG: Symmetrische Montage erforderlich**
>
> Da zwei Yagis "normal" und zwei Yagis "kopfstehend" am H-Frame montiert werden, **MÜSSEN** zwei "Standard"-Feedboxen und zwei "gespiegelte" Feedboxen gebaut werden.
>
> Wenn alle vier Feedboxen identisch sind, sind zwei Antennen um 180° phasenverdreht und das Array funktioniert **NICHT**.

Zur Klarstellung müssen Sie zwei Baugruppen jeder folgenden Konfiguration bauen:

| Baugruppentyp | Zu bauende Menge | Verdrahtungskonfiguration |
|:---|:---|:---|
| **"Standard" (L)** | 2 | **Innenleiter** $\rightarrow$ **linke** DE-Hälfte<br>**Schirm** $\rightarrow$ **rechte** DE-Hälfte |
| **"Gespiegelt" (R)** | 2 | **Innenleiter** $\rightarrow$ **rechte** DE-Hälfte<br>**Schirm** $\rightarrow$ **linke** DE-Hälfte |

#### Montageablauf:

1.  **Gewindeeinsätze einsetzen:** Schmelzen Sie mit einem Lötkolben **M3x4x5** Messingeinsätze ein in:
    * Die Unterseite und beide Seiten des T-förmigen `feed_box_middle` Teils.
    * Die passenden Löcher in den Abdeckungen `feed_box_front` und `feed_box_rear`.
2.  **Mittlere Schraube installieren:**
    * Nehmen Sie eine **M3x40** Zylinderkopfschraube.
    * Schrauben Sie sie *von oben* in das T-Teil (`feed_box_middle`).
    * Führen Sie sie *durch* den Gewindeeinsatz an der Unterseite des T-Teils.
    * Ziehen Sie diese Schraube fest an. Sie sollte durch den Einsatz fixiert sein und sich nicht drehen.
3.  **Gespeistes Element (DE) einsetzen:**
    * Schieben Sie das gebogene 10mm-Aluminiumrohr (das gespeiste Element) in das T-Teil.
    * **KRITISCHE AUSRICHTUNG:** Drehen Sie das DE so, dass die *Biegerichtung* mit der Richtung der seitlichen Gewindeeinsätze des T-Teils übereinstimmt.
4.  **Speiseleitung anschließen:**
    * Nehmen Sie eines der in Schritt 4.1 vorbereiteten Koaxkabel.
    * Verwenden Sie zwei **M3x8** Linsenkopfschrauben.
    * Führen Sie die Schrauben von der *gegenüberliegenden Seite* der seitlichen Einsätze ein (also von der "Innenseite" des T-Teils).
    * Führen Sie die Schrauben durch die Löcher im gespeisten Element.
    * Befestigen Sie die beiden gecrimpten Kabelschuhe (Innenleiter und Schirm) an den Schrauben.
5.  **ABSCHLUSSPRÜFUNG (Standard vs. gespiegelt):**
    * **Bei 2 Baugruppen:** Innenleiter-Kabelschuh an der **linken** DE-Hälfte und Schirm-Kabelschuh an der **rechten** DE-Hälfte befestigen.
    * **Bei den anderen 2 Baugruppen:** Innenleiter-Kabelschuh an der **rechten** DE-Hälfte und Schirm-Kabelschuh an der **linken** DE-Hälfte befestigen.
6.  **Baugruppen markieren:** Beschriften Sie die "Standard"- und "gespiegelten" Baugruppen deutlich mit einem Permanentmarker (z. B. "L" und "R"), damit sie bei der Endmontage nicht verwechselt werden.

---

*(Die folgenden Tutorial-Abschnitte werden ergänzt, sobald weitere Informationen verfügbar sind.)*

### Schritt 5.2: Montage der Yagi-Booms (Scharniere & Halterungen)

*(Anweisungen zum Befestigen von Scharnieren, Riegeln und 3D-gedruckten Kappen an den Boom-Segmenten werden hier ergänzt.)*

### Schritt 5.3: Installation der parasitären Elemente

*(Anweisungen zum Befestigen der 52 `element_mount` Teile und der Elemente an den Booms werden hier ergänzt.)*

---

## 6. Teil 4: Endmontage

### Schritt 6.1: H-Frame-Montage

*(Anweisungen zur Montage der vertikalen und horizontalen H-Frame-Teile mit den 90-Grad-Klappscharnieren werden hier ergänzt.)*

### Schritt 6.2: Yagis am H-Frame montieren

*(Anweisungen zur Montage der vier Yagi-Baugruppen an den Schnellwechselverbindern des H-Frames werden hier ergänzt.)*

### Schritt 6.3: Phasenleitungen anschließen

*(Anweisungen zum Anschluss der vier Feedboxen an den Leistungsteiler/Phasenleitungsbaum werden hier ergänzt.)*
