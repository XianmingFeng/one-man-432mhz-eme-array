# Ursprünglicher Vierer-H-Rahmen · 1450 mm

[English](./README.md) | [中文](./README_zh.md) | [Deutsch](./README_de.md) | [日本語](./README_ja.md)

[Teilbarer Rahmen und gemeinsame Yagi-Montage](../README_de.md) · [Ursprünglicher Stand](https://github.com/XianmingFeng/one-man-432mhz-eme-array/tree/0c882439c993069b2203e9e993ba80faaa275b54)

Diese Bauart verwendet eine einteilige Traverse und den ursprünglichen zweiteiligen Stativhalter. Dazu gehören die vier Maststücke und die beiden Scharnierlehren der Tabelle. Die Lehre für den Ø6-mm-Federknopf ist bei beiden Bauarten gleich.

## Bauteile und Bohrungen

| STEP-Modell | Material | Anzahl | Lehren und Einstellungen |
|---|---|---|---|
| [Traverse](../../CAD/aluminum_pipe/stacking_horizontal_spreader.step) | 30×30×1 × 1450 mm | 1 | [Drei Löcher je Fläche](../../CAD/3d_print/drilling_jig/spreader_drill_jig.step) |
| [Mast](../../CAD/aluminum_pipe/stacking_vertical_mast.step) | 25×25×1 × 650 mm | 4 | [Scharnier](../../CAD/3d_print/drilling_jig/mast_drill_jig_hinge.step) · [Federknopf](../../CAD/3d_print/drilling_jig/mast_drill_jig_pin.step) |
| [spreader_mount_upper](../../CAD/3d_print/spreader_mount/spreader_mount_upper.step) · [spreader_mount_lower](../../CAD/3d_print/spreader_mount/spreader_mount_lower.step) | PETG | 1 + 1 | [Druckeinstellungen](../../CAD/3d_print/spreader_mount/README.md#deutsche-german) |

Eine Wand nach der anderen bohren und Rohr und Lehre zusammen wenden. An beiden Enden der Traverse je eine Bohrung bei 22,5 mm mittig und zwei bei 58 mm mit ±10,5 mm Versatz setzen. Auf der Gegenseite wiederholen. Am Scharnierende des Masts liegen die beiden Bohrungen bei 8 mm und ±7 mm, das Mittelloch bei **24,5 mm**. Alle Scharnierbohrungen haben Ø5,2 mm. Am anderen Ende bei 13 mm dieselben beiden Flächen für den Knopf mit Ø6 mm bohren.

Eine Langlochplatte über 80 mm mit passenden 1/4-Zoll-Stativschrauben verwenden. Die vier Scharniere benötigen zusammen 24 Blindniete M5×6.

### Schritt 6.1: H-Rahmen montieren

![Einteilige Traverse mit 1450 mm Länge und zwei Dreiergruppen pro Scharnier](../../images/h_frame/legacy-frame.png)

1.  **Rohre auslegen.** Legen Sie die 1450mm lange Traverse flach hin. Ordnen Sie an beiden Enden jeweils zwei 650mm lange Maststücke an. Das Ende mit den drei Ø5,2mm-Bohrungen zeigt zum Scharnier, die Ø6mm-Bohrung nach außen.
2.  **Scharniere anpassen.** Ordnen Sie die zwei linken und zwei rechten 90°-Klapptischbein-Scharniere wie abgebildet an. Fixieren Sie sie provisorisch und prüfen Sie, ob sich alle vier Maststücke an die Traverse anklappen lassen und ausgeklappt bei 90° einrasten.
3.  **Scharniere vernieten.** Richten Sie die Dreiergruppen der Bohrungen aus. Verwenden Sie pro Scharnier drei Rundkopf-Blindniete M5x6 an der Traverse und drei am Maststück, insgesamt 24 Stück.
4.  **Sicherungsfedern einsetzen.** Schieben Sie je einen V-Federclip ins freie Ende der vier Maststücke. Der Druckknopf muss aus der Ø6mm-Bohrung 13mm vom Rohrende herausragen. Drücken Sie jeden Knopf ein und prüfen Sie, ob er frei zurückfedert.
5.  **Stativhalterung montieren.** Spannen Sie die Traverse mittig zwischen die V-Nuten der [beiden Klemmteile](../../CAD/3d_print/spreader_mount/README.md#deutsche-german). Ziehen Sie die vier Eckschrauben gleichmäßig an. Befestigen Sie das Unterteil an der Schnellwechselplatte mit Langloch und verriegeln Sie die Platte im Stativkopf.
