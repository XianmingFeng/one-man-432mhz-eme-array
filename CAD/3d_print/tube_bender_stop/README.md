# Printing Instructions

[English](#english) | [中文 (Chinese)](#中文-chinese) | [Deutsche (German)](#deutsche-german) | [日本語 (Japanese)](#日本語-japanese)

---

## English

### Parts
[tube_bender_stop.step](./tube_bender_stop.step) contains the stop bracket and clamp plate for a 10mm lever tube bender. The nominal handle diameter is 16mm. Check the fit on your tool.

### Recommended Print Settings
* **Material** PETG, 0.4mm nozzle, 0.2mm layers, 5 walls, 5 top and bottom layers, 35% gyroid infill.
* **Orientation** Print both parts flat as supplied, with supports off.
* **Hardware** Four M4x40 socket head screws, four M4 flat washers and four M4 hex nuts. One fully threaded M6x1 hex head bolt, 60mm long, and two M6 hex nuts.

### Fitting and adjustment
1. Face the scale towards you with the fixed handle pointing down and the moving handle to the right. Insert the four M4 nuts into the bracket. Clamp the V-grooves around the smooth part of the fixed handle, clear of the crimps and grip. Fit the screws and washers from the plate side.
2. Seat one M6 nut in the pocket. Thread the locknut onto the bolt, then screw the bolt into the captive nut with its head towards the moving handle. Slide the bracket along the fixed handle until the bolt head meets the smooth metal shaft. Tighten the M4 screws evenly and mark the bracket position.
3. Leave both ends of the tube long. Put the shorter end on the moving handle side. It must cover the full length of the shoe and clear the stop throughout the stroke. Make a trial bend with an offcut from the same batch. Stop as soon as the handle touches the bolt head. Release the handle and check the angle with the gauge below. Each [driven element arm](../../aluminum_pipe/driven_element_arm.step) should measure **7.58°** after springback.
4. With the load off, retract the bolt for more bend or extend it for less. One flat of the hex head moves the stop 0.17mm. Hold the head while tightening the locknut against the seated nut. Check a second sample and the position mark before making the remaining arms.

### Driven element bend gauge
[driven_element_bend_gauge.step](./driven_element_bend_gauge.step) checks the angle between the two straight sections of the 10mm tube before trimming. Print in one piece with the letters facing up, 4 walls, 30% gyroid infill and no supports.

1. Place the gauge on a flat surface with the arrow pointing left. After springback, lay the short end to the left and the long end towards the lower right. The short end must reach past both **A** pads and the long end past the marking slot next to **C**.
2. Hold the short section lightly against both **A** pads. Keep the tube flat and slide it left until it just touches **B** or **C**. Let the long section rest freely. Look straight down through the center of each window.

| Contact | Bend | Stop adjustment |
|:---|:---|:---|
| B touches, gap at C | Too little | Retract the bolt |
| B and C both touch | 7.58° target | Lock the setting |
| C touches, gap at B | Too much | Extend the bolt |

3. With all four pads touching, mark both ends through the two slots. Check the marks against [Step 5.1](../../../instruction/README.md#step-51-feed-box--driven-element-assembly) and trim with a tube cutter.

**First use** Check the printed gauge with a straightedge and a sample tube. Hold the short section against the straightedge. At two stations 100mm apart along the straightedge, measure perpendicular to the same side of the long straight section. The readings should differ by **13.30mm**.

---
---

## 中文 (Chinese)

### 零件
[tube_bender_stop.step](./tube_bender_stop.step) 内含限位支架和压板，配合 10mm 手动弯管器使用。手柄圆杆按外径 16mm 设计，使用前先在弯管器上试装。

### 推荐打印参数
* **材料**　PETG，喷嘴直径 0.4mm，层高 0.2mm，壁厚 5 层，顶部和底部各 5 层，螺旋体 (Gyroid) 填充 35%。
* **打印方向**　按 STEP 文件中的方向将两件平放，无须开启支撑。
* **配件**　M4x40 杯头内六角螺钉、M4 平垫圈、M4 六角螺母各 4 个。M6x60 全牙外六角螺栓 1 颗（螺距 1mm），M6 六角螺母 2 颗。

### 安装与调节
1. 刻度盘朝自己，固定柄朝下，活动柄朝右。将 4 颗 M4 螺母装入支架的螺母槽。用支架和压板的 V 形槽夹住固定柄的光滑直段，避开压痕和胶套。从压板一侧装入带平垫圈的螺钉。
2. 在支架末端的槽内放入一颗 M6 螺母。将另一颗螺母旋到螺栓上作锁紧螺母，再把螺栓拧入槽内的螺母，六角头朝向活动柄。沿固定柄移动支架，使螺栓头能顶到活动柄的光滑金属杆。均匀拧紧 4 颗 M4 螺钉，在杆上标记支架位置。
3. 铝管两头留长，短端放在活动柄一侧。短端要覆盖整个压块，弯曲过程中与限位螺栓保持间隙。用同批余料试弯，活动柄刚碰到螺栓头就停。卸力后用下方的检具检查弯角。[激励振子半臂](../../aluminum_pipe/driven_element_arm.step)回弹后的目标角度为 **7.58°**。
4. 卸力后调节螺栓。弯得不够就缩短伸出量，弯过了就加长。六角头每转一个面，伸出量改变 0.17mm。固定螺栓头，将锁紧螺母与槽内的螺母并紧。另取一根余料复核角度和支架位置，再加工其余半臂。

### 激励振子弯曲检具
[driven_element_bend_gauge.step](./driven_element_bend_gauge.step) 用于在切管前检查 Ø10mm 铝管两段直管之间的弯曲角度。检具一体打印，字面朝上，壁厚 4 层，螺旋体填充 30%，无须开启支撑。

1. 将检具平放，箭头朝左。铝管卸力回弹后，短端放在左侧，长端斜向右下方。短端要伸过最左侧的 **A** 基准面，长端要伸过 **C** 旁的划线槽。
2. 将短直段轻靠两处 **A**，保持铝管平放。沿箭头向左滑，刚碰到 **B** 或 **C** 就停。让长直段自然放松，从正上方观察两个透光窗中间的缝隙。

| 接触情况 | 弯曲角度 | 限位螺栓调节 |
|:---|:---|:---|
| B 贴合，C 有缝 | 弯得不够 | 缩短伸出量 |
| B、C 同时贴合 | 达到 7.58° 目标 | 并紧锁紧螺母 |
| C 贴合，B 有缝 | 弯过了 | 加长伸出量 |

3. 四处自然贴合后，用细头笔从两处划线槽标出切口。按[步骤 5.1](../../../instruction/README_zh.md#步骤-51馈电盒与激励振子装配)复核尺寸，再取下铝管，用切管器修齐两端。

**首次使用**　用直尺和试弯的铝管复核检具。将短直段贴紧直尺，沿直尺选取相距 100mm 的两处，分别垂直量到长直段同一侧的管壁。两次读数应相差 **13.30mm**。

---
---

## Deutsche (German)

### Bauteile
[tube_bender_stop.step](./tube_bender_stop.step) enthält Anschlag und Klemmplatte für einen Handrohrbieger für 10mm-Rohre. Der Nenndurchmesser des Griffrohrs beträgt 16mm. Prüfen Sie die Passung am Werkzeug.

### Empfohlene Druckeinstellungen
* **Material** PETG, 0,4mm Düse, 0,2mm Schichthöhe, 5 Wandlinien, je 5 Deck- und Bodenschichten, 35% Gyroid-Füllung.
* **Ausrichtung** Beide Teile wie in der STEP-Datei flach und ohne Stützstrukturen drucken.
* **Zubehör** Je 4 Innensechskantschrauben M4x40, Unterlegscheiben M4 und Sechskantmuttern M4. Eine Sechskantschraube M6x60 mit Vollgewinde (Steigung 1mm) und 2 Sechskantmuttern M6.

### Montage und Einstellung
1. Richten Sie die Skala zu sich, den festen Griff nach unten und den beweglichen Griff nach rechts. Legen Sie die vier M4-Muttern in den Anschlag. Klemmen Sie das glatte Griffrohr zwischen den V-Nuten ein, außerhalb der Pressstellen und der Griffhülle. Setzen Sie die Schrauben mit den Scheiben von der Klemmplatte aus ein.
2. Legen Sie eine M6-Mutter in die Aussparung am Anschlag. Drehen Sie die Kontermutter auf die Schraube und schrauben Sie diese in die eingelegte Mutter. Der Schraubenkopf zeigt zum beweglichen Griff. Verschieben Sie den Anschlag am festen Griff so, dass der Kopf das glatte Griffrohr trifft. Ziehen Sie die M4-Schrauben gleichmäßig an und markieren Sie die Position.
3. Lassen Sie an beiden Rohrenden Übermaß. Das kürzere Ende liegt auf der Seite des beweglichen Griffs, deckt den ganzen Gleitschuh ab und bleibt während der Biegung frei von der Anschlagschraube. Biegen Sie ein Probestück derselben Charge, bis der Griff den Schraubenkopf berührt. Entlasten Sie den Griff und prüfen Sie den Winkel mit der unten beschriebenen Lehre. Der Sollwinkel der [Dipolhälfte](../../aluminum_pipe/driven_element_arm.step) nach dem Rückfedern beträgt **7,58°**.
4. Stellen Sie die Schraube im entlasteten Zustand ein. Ein kürzerer Überstand vergrößert den Biegewinkel, ein längerer verkleinert ihn. Eine Sechstelumdrehung verändert den Überstand um 0,17mm. Halten Sie den Schraubenkopf fest und ziehen Sie die Kontermutter gegen die eingelegte Mutter an. Prüfen Sie den Winkel an einem zweiten Probestück und kontrollieren Sie die Markierung.

### Biegelehre für die Dipolhälften
Mit [driven_element_bend_gauge.step](./driven_element_bend_gauge.step) prüfen Sie vor dem Ablängen den Biegewinkel zwischen den geraden Abschnitten des 10mm-Rohrs. Drucken Sie die Lehre in einem Stück mit der Beschriftung nach oben, 4 Wandlinien, 30% Gyroid-Füllung und ohne Stützstrukturen.

1. Legen Sie die Lehre flach hin, der Pfeil zeigt nach links. Legen Sie das entlastete Rohr mit dem kurzen Ende nach links und dem langen Ende schräg nach rechts unten auf. Das kurze Ende muss über die linke Anlagefläche **A** hinausragen, das lange Ende über den Markierschlitz neben **C**.
2. Legen Sie den kurzen Abschnitt leicht an beide Flächen **A**. Schieben Sie das Rohr flach in Pfeilrichtung nach links bis zum ersten Kontakt mit **B** oder **C**. Der lange Abschnitt liegt frei. Prüfen Sie den Lichtspalt senkrecht von oben in der Mitte beider Fenster.

| Anlage | Biegewinkel | Einstellung der Anschlagschraube |
|:---|:---|:---|
| Kontakt an B, Spalt an C | Zu klein | Überstand verkürzen |
| Kontakt an B und C | Sollwinkel 7,58° | Kontermutter anziehen |
| Kontakt an C, Spalt an B | Zu groß | Überstand verlängern |

3. Wenn das Rohr an allen vier Stellen ohne Druck anliegt, markieren Sie beide Schnittstellen durch die Schlitze. Prüfen Sie die Maße nach [Schritt 5.1](../../../instruction/README_de.md#schritt-51-speisebox-und-gespeistes-element) und längen Sie das Rohr mit dem Rohrschneider ab.

**Erste Verwendung** Prüfen Sie die Lehre mit einem Probestück und einem Lineal. Legen Sie den kurzen geraden Abschnitt an das Lineal. Messen Sie an zwei Stellen im Abstand von 100mm entlang des Lineals jeweils senkrecht zur gleichen Seite des langen geraden Rohrabschnitts. Die Differenz soll **13,30mm** betragen.

---
---

## 日本語 (Japanese)

### パーツ
[tube_bender_stop.step](./tube_bender_stop.step) には、10mmパイプ用の手動ベンダーに取り付けるストッパーと押さえ板が入っています。ハンドルの金属管は外径16mmを想定しています。お手持ちの工具に仮組みしてください。

### 推奨印刷設定
* **材料**　PETG、ノズル径0.4mm、積層ピッチ0.2mm、壁5層、上面と底面各5層、ジャイロイド充填35%。
* **配置**　STEPファイルの向きで両部品を平置きします。サポートは不要です。
* **使用部品**　M4x40の六角穴付きボルト、M4平座金、M4六角ナット各4個。M6x60の全ねじ六角ボルト（ピッチ1mm）1本とM6六角ナット2個。

### 取り付けと調整
1. 目盛りを手前に向け、固定ハンドルを下、可動ハンドルを右に置きます。ストッパーの溝にM4ナットを4個入れます。かしめ部とグリップを避け、固定ハンドルの滑らかな部分を両側のV溝で挟みます。押さえ板側から平座金を付けたボルトを通します。
2. ストッパー先端の溝にM6ナットを1個入れます。もう1個を緩み止め用にボルトに通し、六角頭を可動ハンドルに向けて溝のナットにねじ込みます。ストッパーを固定ハンドルに沿って動かし、ボルトの頭が可動ハンドルの滑らかな金属部分に当たる位置に合わせます。M4ボルトを均等に締め、取り付け位置に印を付けます。
3. パイプは両端に余長を残し、短い側を可動ハンドル側に置きます。短い側が押し型の全長に掛かり、曲げる途中で調整ボルトに当たらないことを確認します。同じロットの端材で試し曲げを行い、ハンドルがボルトの頭に触れたら止めます。力を抜き、下記のゲージで角度を確認します。[給電素子のアーム](../../aluminum_pipe/driven_element_arm.step)のスプリングバック後の目標角度は **7.58°** です。
4. 荷重を抜いてから調整します。曲げ角度を大きくするにはボルトの突き出しを短くし、小さくするには長くします。六角頭を1面分回すと突き出しが0.17mm変わります。頭を固定し、緩み止めナットを溝のナットに締め付けます。もう1本の端材で角度と取り付け位置を確認します。

### 給電素子用の曲げ角度ゲージ
[driven_element_bend_gauge.step](./driven_element_bend_gauge.step) は外径10mmのパイプを切りそろえる前に、両側の直線部の曲げ角度を確認するゲージです。文字面を上にし、壁4層、ジャイロイド充填30%、サポートなしで一体印刷します。

1. 矢印が左を向くようにゲージを平らに置きます。スプリングバック後のパイプを短い側が左、長い側が右下になるように載せます。短い側が左端の基準面 **A** より先まで、長い側が **C** の横のけがき溝より先まで出ていることを確認します。
2. 短い直線部を2か所の **A** に軽く当てます。パイプを平らに保って矢印の方向に左へ滑らせ、**B** または **C** に触れたところで止めます。長い側は自然に載せたまま、真上から両方の窓の中央で隙間を確認します。

| 当たり方 | 曲げ角度 | 調整ボルトの突き出し |
|:---|:---|:---|
| B に接触、C に隙間 | 曲げ不足 | 短くする |
| B と C の両方に接触 | 目標角度 7.58° | 緩み止めナットを締める |
| C に接触、B に隙間 | 曲げ過ぎ | 長くする |

3. 4か所すべてに自然に接したら、2本のけがき溝から切断位置に印を付けます。[ステップ5.1](../../../instruction/README_ja.md#ステップ-51-給電ボックスと給電素子の組み立て) の寸法と照合してからパイプを取り外し、パイプカッターで両端を切りそろえます。

**初回の確認**　試し曲げしたパイプと直定規でゲージを確認します。短い直線部を直定規に当てます。定規に沿って100mm離れた2点から、長い直線部の同じ側の管壁まで垂直に測ります。測定値の差は **13.30mm** です。
