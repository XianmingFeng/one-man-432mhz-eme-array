# Printing Instructions

[English](#english) | [中文 (Chinese)](#中文-chinese) | [Deutsche (German)](#deutsche-german) | [日本語 (Japanese)](#日本語-japanese)

---

## English

This directory contains three types of drilling jigs:
1.  **Driven Element Jig:** `driven_element_drill_jig.step`
2.  **Parasitic Element Jig:** `element_drill_jig.step`
3.  **Square Tube Jigs** (Yagi booms and H-frame)

Please use the specific settings for each part.

### 1. Driven Element Jig

* **Part** [driven_element_drill_jig.step](./driven_element_drill_jig.step) contains the body and side clamp.
* **Purpose** The side clamp holds the short and long straight sections of the tube against the same reference face on the body. The two coaxial bushings guide the drill in the plane of the bend.
* **Hardware** Three M3x24mm socket head screws, three M3 hex nuts and two 3.3x10x15mm steel drill bushings (ID x OD x length).
* **Assembly** Fit the side clamp with the three screws and nuts. Press the bushings into the Ø10.2mm bores from opposite sides. Each bore is 11mm deep, leaving 4mm of the bushing exposed. Check that both bushings stay in place when the jig is turned over and that a close-fitting straight pin slides through both. Remove the pin.
* **Bushing removal** Grip each bushing through the side openings and pull it straight out. For a tight fit, remove the tube and use the long end of a 2.5mm hex key. Push out the upper bushing through the lower angled hole in the end face and the lower bushing through the upper hole.

#### Recommended Print Settings

| Parameter           | Value       |
|:--------------------|:------------|
| **Material**        | PETG        |
| **Nozzle Diameter** | 0.4mm       |
| **Layer Height**    | 0.2mm       |
| **Wall Thickness**  | 4 Layers    |
| **Top Layers**      | 5 Layers    |
| **Bottom Layers**   | 5 Layers    |
| **Infill Density**  | 30%         |
| **Infill Pattern**  | Gyroid      |

#### Orientation & Supports
* **Orientation** Use the orientation in the STEP file. The bushing bores run along the printer’s Z-axis. Print the side clamp with the lettering against the bed.
* **Supports:** **Not required.**

---

### 2. Parasitic Element Jig

* **Parts** [element_drill_jig.step](./element_drill_jig.step) contains the body, fork clamp, adjustable rail and reversible stepped stop. The V-groove centers the Ø8mm tube. The fork holds it down on both sides of the hole. One steel bushing guides the hand drill through both walls in one pass.
* **Hardware** One 3.3x10x15mm steel drill bushing (ID x OD x length), three M3x24mm socket head screws, three M3 hex nuts and two M3 flat washers (7mm OD, 0.5mm thick).
* **Bushing** Seat the bushing from above in the Ø10.2mm bore. The seat is 11mm deep, leaving 4mm exposed. Check that the bushing stays put and a Ø3.3mm bit slides freely with the drill disconnected. To remove the bushing, take out the tube and pull the bushing straight up. If tight, push against its end face with a Ø5mm flat-ended rod through the Ø9mm clearance hole underneath.
* **Fitting the printed fork** With the tube removed, clear the two front bridges and the notches in the fork of any loose strands. Face the arrows up, straddle the bushing tower and raise the rear of the fork to about 38° above the base. Feed both upturned hooks forward under the bridges until the tips emerge on the far side. Lower the rear so that each bridge sits in a notch. Use the reverse motion for removal.
* **Front pivots** The flat at the bottom of each notch bears against the underside of its bridge. The raised tip catches the outer face of the bridge if the fork is pulled back. The ledge below the arm limits downward travel. No pivot pins or screws are required.
* **Rear hooks** Each hook projects 3.2mm from the spring arm and is 2.4mm thick at the tip. With both arms at rest, each hook overlaps the upper lip of its window by 2.65mm.
* **Lock and release** Insert an Ø8mm offcut and press both rear tabs down. Check each side window for a fully engaged hook. To release, press down lightly, pinch the tabs in the direction of the arrows until the two center bumps touch. Lift the rear about 12°, keeping both front hooks engaged. Keep the tabs pinched until both rear hooks clear the windows. Store the clamp open.
* **Fit check** The two pads have 0.6mm of nominal preload on Ø8mm stock. Before drilling, check that the tube cannot slide or rotate. Stop if a hook fails to engage, the clamp needs excessive force or the arms show cracks or stress whitening.
* **Rail** Rest the rail and body on the same flat surface. Pass two screws with washers through the rail slots into the nuts at the back. Start with the screws centered in the slots. The rail allows about ±3mm of adjustment along the tube.
* **Stop** Seat the third nut under the rail. Place the stop lettering up, with the triangle beside the chosen label pointing toward the bushing. Engage the matching notch on the rail key. Push the stop gently away from the bushing, hold it flat and tighten the third screw through the aligned hole. R is the reflector and D1–D12 are the directors. Remove the stop screw before changing settings. For the second row, rotate the stop 180° with the lettering facing up. Both D6 positions give the same length.

#### Recommended Print Settings

| Parameter           | Value       |
|:--------------------|:------------|
| **Material**        | PETG        |
| **Nozzle Diameter** | 0.4mm       |
| **Layer Height**    | 0.2mm       |
| **Wall Thickness**  | 4 Layers    |
| **Top Layers**      | 5 Layers    |
| **Bottom Layers**   | 5 Layers    |
| **Infill Density**  | 30%         |
| **Infill Pattern**  | Gyroid      |

#### Orientation & Supports
* **Orientation** Use the STEP orientation. The bushing seat and rail key face up. The face of the fork marked with arrows and the lettering on the stop face the print bed.
* **Supports:** **Not required.**

---

### 3. Square Tube Jigs

#### Element holes in the 20x20mm boom

* [boom_element_drill_jig_3_3.step](./boom_element_drill_jig_3_3.step) — Two 3.3x10x15mm steel drill bushings for the element mounting face and the opposite face.
* [boom_element_drill_jig_6.step](./boom_element_drill_jig_6.step) — Two 6x12x15mm steel drill bushings for the side holes and one Ø3.2x70mm straight pin for locating the jig.
* **Assembly** Fit the steps on the two halves together. Use two M3x24mm socket head screws and two M3 hex nuts per jig. The inclined screws draw the jaws against all four faces of the tube.
* **Bushings** Press the two steel bushings into the Ø10.2mm or Ø12.2mm bores until they seat. The two flats keep the jig level when turned over. Grip the 6mm of steel exposed on both sides of the bushing in the straight slot and pull straight out. If it is tight, separate the jaws and push against the steel rim through the small offset hole with a 2.5mm hex key.

#### Tube ends

* **Parts:**
    * `hinge_drill_jig_17_5.step` Boom, element mounting face and opposite face (P17.5)
    * `hinge_drill_jig_10.step` Side holes at the front ends of the rear and middle boom sections (P10)
    * `hinge_drill_jig_13_5.step` Side holes at the rear ends of the middle and front boom sections (P13.5)
    * [mast_drill_jig_hinge_modular.step](./mast_drill_jig_hinge_modular.step) Vertical mast, hinge end
    * [mast_drill_jig_pin.step](./mast_drill_jig_pin.step) Vertical mast, pin end
    * [spreader_drill_jig_modular.step](./spreader_drill_jig_modular.step) Center tube, inner segments and outer segments
* **Note:** Each tube end jig has two halves and uses four M3x24mm socket head screws and four M3 hex nuts.
* **Steel drill bushings:** Use 4.2x10x15mm for the boom hinges and latches, 5.2x12x15mm for the H-frame hinges and 6x12x15mm for the mast pin holes (ID x OD x length).

#### Masts for the modular frame

Use the same two opposite faces for both ends of each 25 mm mast. At the hinge end drill two Ø5.2 mm holes 8 mm from the end, 7 mm either side of the centerline, and a third on the centerline at **29 mm**. The Ø6 mm button hole is centered 13 mm from the other end.

![Three hinge holes and one button hole at opposite ends of the same mast](../../../images/h_frame/mast-drilling.png)

#### Modular spreader

[spreader_drill_jig_modular.step](./spreader_drill_jig_modular.step) contains two jaws and one removable stop. Assemble the jaws with four M3x24mm socket head screws and nuts. Use a 5.2x12x15mm steel bushing. Keep the marked faces down for printing and lay the stop flat as supplied.

Read the views from left to right. Use one bushing, moving it from hole to hole. The seat is 11 mm deep, leaving 4 mm exposed. The green arrow points to the outboard end.

![Coupler stop, inner hinge datum window, outer hinge stop](../../../images/h_frame/spreader-drilling.png)

* **33** — Insert the stop in the opening marked 33. Push the tube up to it and drill only the single center hole on each side. Use it on both ends of the 188mm center tube and each inner segment, and on the joint end of each outer segment.
* **Inner segment** — Remove the stop. Mark a line 419.5mm from the outboard end of the tube. Point the 32.5 mark outwards and align the line with both tips of the diamond window. Tighten alternately and recheck. Drill all five positions on both hinge faces.
* **32.5** — Insert the stop at 32.5. Seat the free end of an outer segment against it. Drill the five holes on each of the two hinge faces.

The hinge and coupler holes are on adjacent faces. Turn the tube 90° between setups. Hold the jig securely, drill one wall at a time and remove the bushing before turning the clamped assembly over. Both sides use the same datum. Try the coupler and hinge on offcuts first.

For the 1450 mm frame only, use `mast_drill_jig_hinge.step` (24.5 mm) and `spreader_drill_jig.step` (three holes). [Original 1450 mm frame and jigs](../../../instruction/legacy-h-frame/README.md)

#### Recommended Print Settings

| Parameter           | Value       |
|:--------------------|:------------|
| **Material**        | PETG        |
| **Nozzle Diameter** | 0.4mm       |
| **Layer Height**    | 0.2mm       |
| **Wall Thickness**  | 4 Layers    |
| **Top Layers**      | 5 Layers    |
| **Bottom Layers**   | 5 Layers    |
| **Infill Density**  | 30%         |
| **Infill Pattern**  | Gyroid      |

#### Orientation & Supports
* **Orientation:** Print both halves with the marked faces on the print bed and the bushing holes parallel to the Z-axis.
* **Supports:** **Not required.**

---
---

## 中文 (Chinese)

此文件夹包含三种类型的钻孔夹具：
1.  **激励振子夹具:** `driven_element_drill_jig.step`
2.  **无源振子夹具:** `element_drill_jig.step`
3.  **方管钻孔夹具** (八木主梁和 H 型框架)

请对不同零件使用对应的特定设置。

### 1. 激励振子钻孔夹具

* **零件**　[driven_element_drill_jig.step](./driven_element_drill_jig.step) 内含夹具体和侧压板。
* **用途**　侧压板将铝管的长、短两段直管压紧在夹具体的同一基准面上。两侧钻套同轴，孔轴线在铝管的弯曲平面内。
* **配件**　M3x24mm 杯头内六角螺钉 3 颗，M3 六角螺母 3 颗，3.3x10x15mm 钢钻套 2 只（内径 x 外径 x 高度）。
* **安装**　用 3 颗螺钉和螺母装上侧压板。将两只钻套从两面分别压入 Ø10.2mm 的圆孔，孔深 11mm，钻套露出 4mm。翻转夹具，确认钻套无明显晃动且不会掉出。用一根与钻套内孔滑配的直销试穿两只钻套，确认顺畅后抽出。
* **取出钻套**　从两侧开口捏住钻套，沿孔轴线拔出。配合较紧时，先取下铝管，用 2.5mm 内六角扳手的长端从夹具端面的下斜孔顶出上钻套，从上斜孔顶出下钻套。

#### 推荐打印参数

| 参数       | 数值                 |
|:---------|:-------------------|
| **材料**   | PETG               |
| **喷嘴直径** | 0.4mm              |
| **层高**   | 0.2mm              |
| **壁厚**   | 4 层                |
| **顶部层数** | 5 层                |
| **底部层数** | 5 层                |
| **填充密度** | 30%                |
| **填充图案** | 螺旋体 (Gyroid)      |

#### 打印方向与支撑
* **打印方向**　按 STEP 文件中的方向摆放。夹具体的钻套孔沿打印机 Z 轴，侧压板的刻字面朝下。
* **支撑:** **无须开启支撑。**

---

### 2. 无源振子钻孔夹具

* **零件**　[element_drill_jig.step](./element_drill_jig.step) 内含底座、叉形快扣压板、可调挡尺和双向阶梯挡块。底座上的 V 槽定位 Ø8mm 圆管，压板的两个压脚分列钻孔两侧。手电钻从上方通过一只钢钻套，一次钻透两层管壁。
* **配件**　3.3x10x15mm 钢钻套 1 只（内径 x 外径 x 高度），M3x24mm 杯头内六角螺钉和 M3 六角螺母各 3 个，M3 平垫圈 2 片（外径 7mm、厚 0.5mm）。
* **钻套**　从上方把钻套压入 Ø10.2mm 的座孔，孔深 11mm，钻套露出 4mm。确认钻套坐到底且无松动。手电钻断电后，检查 Ø3.3mm 钻头能否顺畅穿过钻套。拆卸时先取出铝管，沿轴线拔出钻套。配合较紧时，从底部 Ø9mm 让刀孔插入 Ø5mm 平头圆杆，抵住钻套端面顶出。
* **装拆压板**　先取出铝管，清理底座前端两道横梁下方和压板凹槽里的毛丝。压板箭头朝上，两臂跨在钻套座两旁。将尾端抬到与底座约成 38°，两只朝上的回钩从管槽一侧斜向前穿过横梁下方。钩头露出后放低尾端，让两道横梁分别落入凹槽。拆卸时按相反顺序操作。
* **前支点**　凹槽底面向上顶住横梁底面，回钩挡住横梁外侧，防止压板向尾端滑出。插舌下方的挡台限制下沉。两处支点都无需销轴或螺钉。
* **后卡钩**　每只卡钩从弹臂外侧伸出 3.2mm，钩尖厚 2.4mm。两臂回弹到位后，每侧与卡窗上沿的设计搭接量为 2.65mm。
* **扣紧与松开**　放入一段 Ø8mm 铝管余料，同时按下尾部两块捏片，从左右卡窗确认两只卡钩都已扣住。换管时先轻压尾端卸力，顺箭头向内捏至两个凸点相碰，再抬起尾端约 12°。两只后钩都退出卡窗后再松开捏片，前钩保持挂在横梁上。用完后松开存放。
* **试装**　两个压脚对 Ø8mm 圆管的设计预压量为 0.6mm。钻孔前先试推、试转铝管。管子松动、单侧未扣住、扣合费力或弹臂出现发白、裂纹时，先停止使用。
* **挡尺**　将挡尺与底座放在同一平面。两颗螺钉各套一片平垫圈，从挡尺的两个长孔穿入，背面装螺母。先在长孔中间锁紧，沿管轴可微调约 ±3mm。
* **选挡**　把第三颗螺母装入挡尺底面。挡块刻字朝上，将所选编号旁的三角尖对准钻套，把对应的槽扣在挡尺的定位凸台上。将挡块轻推向远离钻套的一端，压平后从对应孔穿入第三颗螺钉锁紧。R 为反射器，D1–D12 为引向器。换挡时先卸下挡块螺钉。换边时保持刻字朝上，水平转动挡块 180°。两边的 D6 等长。

#### 推荐打印参数

| 参数       | 数值                 |
|:---------|:-------------------|
| **材料**   | PETG               |
| **喷嘴直径** | 0.4mm              |
| **层高**   | 0.2mm              |
| **壁厚**   | 4 层                |
| **顶部层数** | 5 层                |
| **底部层数** | 5 层                |
| **填充密度** | 30%                |
| **填充图案** | 螺旋体 (Gyroid)      |

#### 打印方向与支撑
* **打印方向**　按 STEP 文件中的方向平放。底座的钻套孔朝上，挡尺的凸台朝上，压板的箭头面和挡块的刻字面贴打印板。
* **支撑:** **无须开启支撑。**

---

### 3. 方管钻孔夹具

#### 20x20mm 主梁振子孔

* [boom_element_drill_jig_3_3.step](./boom_element_drill_jig_3_3.step)　加工振子安装面和对面的孔。用 3.3x10x15mm 钢钻套 2 只。
* [boom_element_drill_jig_6.step](./boom_element_drill_jig_6.step)　加工两侧的孔。用 6x12x15mm 钢钻套 2 只，另备 Ø3.2x70mm 光杆 1 根作定位销。
* **装夹**　将两半夹具斜面上的台阶对合。每套用 2 颗 M3x24mm 杯头内六角螺钉和 2 颗 M3 六角螺母。交替拧紧斜向螺钉，使夹具贴紧方管的四个面。
* **钻套**　钻套孔分别为 Ø10.2mm 和 Ø12.2mm。将钻套压到底，翻面时由两边的平面支撑夹具。取出时，沿贯通直槽从两侧捏住露出的 6mm 套身，沿孔轴线拔出。配合较紧时，分开两半夹具，用 2.5mm 内六角扳手从内侧的偏心小孔顶出钻套。

#### 方管端部

* **零件:**
    * `hinge_drill_jig_17_5.step` 主梁振子安装面及其对面 (P17.5)
    * `hinge_drill_jig_10.step` 主梁后段和中段前端的侧孔 (P10)
    * `hinge_drill_jig_13_5.step` 主梁中段和前段后端的侧孔 (P13.5)
    * [mast_drill_jig_hinge_modular.step](./mast_drill_jig_hinge_modular.step) 垂直梁铰链端
    * [mast_drill_jig_pin.step](./mast_drill_jig_pin.step) 垂直梁销孔端
    * [spreader_drill_jig_modular.step](./spreader_drill_jig_modular.step) 中央短管、内段、外段
* **注意:** 每套管端夹具分上、下两件，使用 4 颗 M3x24mm 杯头内六角螺钉和 4 颗 M3 六角螺母。
* **钢钻套:** 主梁铰链孔和锁扣孔使用 4.2x10x15mm，H 型架铰链孔使用 5.2x12x15mm，垂直梁销孔使用 6x12x15mm（内径 x 外径 x 高度）。

#### 分段式 H 型架立杆

每根 25 mm 立杆的两端在同一对相对面上钻孔。铰链端距端面 8 mm 处在中线两侧各偏 7 mm 钻一孔，距端面 **29 mm** 处在中线上钻一孔，三孔均为 Ø5.2 mm。另一端沿中线距端面 13 mm 钻 Ø6 mm 弹珠孔。

![立杆两端的铰链三孔和弹珠单孔](../../../images/h_frame/mast-drilling.png)

#### 分段式水平梁

[spreader_drill_jig_modular.step](./spreader_drill_jig_modular.step) 内含上下两片夹具及一块挡片。用 4 颗 M3x24mm 杯头内六角螺栓和 4 颗 M3 六角螺母装夹，用 5.2x12x15mm 钢钻套。打印时两片夹具刻字面朝下，挡片按文件中的方向平放。

下图从左向右对应三种装夹方法。每次用一只钻套，钻完一孔再换到下一孔。钻套座深 11 mm，装到底后外露 4 mm。绿箭头指向内段的外端。

![从左到右为对接孔挡位、内段铰链划线对窗、外段铰链挡位](../../../images/h_frame/spreader-drilling.png)

* **33**　将挡片插入刻有 33 的槽内。管端抵紧挡片，每面只钻正中一孔。188mm 短管和内段两端均用此挡，外段只钻与内段对接的一端。
* **内段五孔组**　抽出挡片。从内段靠外的管端量取 419.5mm，在侧面划一条横线。夹具刻有 32.5 的一端朝外，横线对准菱形窗口的上、下尖角。交替拧紧螺栓，复核划线后在两面各钻 5 个孔。
* **32.5**　将挡片插入刻有 32.5 的槽内。外段的自由端抵紧挡片，在铰链安装面和对面各钻 5 个孔。

对接孔和铰链孔在相邻的两个面上，换工序时应将方管转 90°。固定好夹具，每次从外向内钻一层管壁。取出钻套，保持夹紧，将方管连同夹具翻转 180°，再固定好钻另一面。正式加工前应用余料试钻，装上对接夹和铰链核对孔位。

仅 1450 mm 整梁版用 `mast_drill_jig_hinge.step`（中孔 24.5 mm）和 `spreader_drill_jig.step`（三孔）。 [1450 mm 整梁版及配套钻模](../../../instruction/legacy-h-frame/README_zh.md)

#### 推荐打印参数

| 参数       | 数值                 |
|:---------|:-------------------|
| **材料**   | PETG               |
| **喷嘴直径** | 0.4mm              |
| **层高**   | 0.2mm              |
| **壁厚**   | 4 层                |
| **顶部层数** | 5 层                |
| **底部层数** | 5 层                |
| **填充密度** | 30%                |
| **填充图案** | 螺旋体 (Gyroid)      |

#### 打印方向与支撑
* **打印方向:** 将上、下两件的刻字面朝下放置在打印床上，钻套孔的轴线与打印机的 Z 轴平行。
* **支撑:** **无须开启支撑。**

---
---

## Deutsche (German)

Dieses Verzeichnis enthält drei Arten von Bohrlehren:
1.  **Bohrlehre für Erregerelement:** `driven_element_drill_jig.step`
2.  **Bohrlehre für Parasitärelemente:** `element_drill_jig.step`
3.  **Bohrlehren für Vierkantrohre** (Yagi-Booms und H-Rahmen)

Bitte verwenden Sie die spezifischen Einstellungen für jedes Bauteil.

### 1. Bohrlehre für Erregerelement

* **Bauteile** [driven_element_drill_jig.step](./driven_element_drill_jig.step) enthält den Grundkörper und die seitliche Spannleiste.
* **Zweck** Die Spannleiste drückt den kurzen und den langen geraden Rohrabschnitt an dieselbe Bezugsfläche des Grundkörpers. Die beiden fluchtenden Bohrbuchsen führen den Bohrer in der Biegeebene.
* **Zubehör** Drei Innensechskant-Zylinderschrauben M3x24mm, drei M3-Sechskantmuttern und zwei Stahlbohrbuchsen 3,3x10x15mm (Innen-Ø x Außen-Ø x Länge).
* **Montage** Montieren Sie die Spannleiste mit den drei Schrauben und Muttern. Drücken Sie die Buchsen von beiden Seiten in die Bohrungen mit Ø10,2mm. Bei 11mm Bohrtiefe stehen die Buchsen 4mm vor. Prüfen Sie, ob beide Buchsen beim Wenden fest sitzen. Schieben Sie einen passenden geraden Stift zur Kontrolle durch beide Buchsen und ziehen Sie ihn wieder heraus.
* **Bohrbuchsen ausbauen** Greifen Sie die Buchsen durch die seitlichen Aussparungen und ziehen Sie sie gerade heraus. Bei festem Sitz nehmen Sie das Rohr heraus. Drücken Sie mit dem langen Schenkel eines 2,5mm-Innensechskantschlüssels durch die untere Schrägbohrung an der Stirnseite die obere Buchse heraus. Für die untere Buchse verwenden Sie die obere Schrägbohrung.

#### Empfohlene Druckeinstellungen

| Parameter            | Wert        |
|:---------------------|:------------|
| **Material**         | PETG        |
| **Düsendurchmesser** | 0.4mm       |
| **Schichthöhe**      | 0.2mm       |
| **Wandstärke**       | 4 Schichten |
| **Obere Schichten**  | 5 Schichten |
| **Untere Schichten** | 5 Schichten |
| **Fülldichte**       | 30%         |
| **Füllmuster**       | Gyroid      |

#### Ausrichtung & Stützstrukturen
* **Ausrichtung** Übernehmen Sie die Ausrichtung aus der STEP-Datei. Die Bohrungen für die Buchsen verlaufen parallel zur Z-Achse des Druckers. Die beschriftete Seite der Spannleiste liegt auf dem Druckbett.
* **Stützstrukturen:** **Nicht erforderlich.**

---

### 2. Bohrlehre für Parasitärelemente

* **Bauteile** [element_drill_jig.step](./element_drill_jig.step) enthält den Grundkörper, die Spannpratze mit zwei Armen, die verstellbare Schiene und den beidseitigen Stufenanschlag. Das Prisma zentriert das Ø8mm-Rohr. Die beiden Arme drücken es neben der Bohrstelle fest. Eine einzige Stahlbohrbuchse führt den Bohrer durch beide Rohrwände.
* **Zubehör** Eine Stahlbohrbuchse 3,3x10x15mm (Innen- x Außendurchmesser x Länge), drei M3x24mm-Zylinderschrauben mit Innensechskant, drei M3-Sechskantmuttern und zwei M3-Unterlegscheiben (Ø7mm außen, 0,5mm dick).
* **Bohrbuchse** Die Buchse von oben bis zum Anschlag in die Ø10,2mm-Bohrung einsetzen. Bei 11mm Sitztiefe stehen 4mm über. Den festen Sitz der Buchse und den freien Lauf des Ø3,3mm-Bohrers bei getrennter Stromversorgung prüfen. Zum Ausbau das Rohr herausnehmen und die Buchse gerade herausziehen. Falls sie klemmt, mit einem flach endenden Ø5mm-Stift von unten durch die Ø9mm-Freibohrung gegen die Stirnfläche drücken.
* **Spannpratze montieren** Rohr herausnehmen und lose Fäden unter den beiden vorderen Stegen und in den Aussparungen der Pratze entfernen. Die Pfeile zeigen nach oben, die Arme liegen beiderseits des Buchsenhalters. Die Pratze hinten auf etwa 38° zur Grundfläche anheben. Beide nach oben gerichteten Haken von der Rohrnut aus schräg nach vorn unter den Stegen durchschieben. Sobald die Spitzen außen hervortreten, die Pratze absenken, bis beide Stege in den Aussparungen sitzen. Zum Ausbau in umgekehrter Reihenfolge vorgehen.
* **Vordere Auflager** Der Boden jeder Aussparung drückt von unten gegen den Steg. Die Hakenspitze greift außen um den Steg und verhindert das Herausziehen nach hinten. Der Absatz unter dem Arm begrenzt das Absenken. Die Auflager kommen ohne Achsstifte und Schrauben aus.
* **Hintere Rasthaken** Jeder Haken steht 3,2mm über die Außenseite des Federarms vor und ist an der Spitze 2,4mm dick. Bei vollständig eingerasteten Armen beträgt die Überdeckung mit dem oberen Fensterrand je Seite 2,65mm.
* **Verriegeln und lösen** Ein Ø8mm-Probestück einlegen und beide Griffflächen hinten herunterdrücken. In beiden seitlichen Fenstern prüfen, ob die Haken vollständig eingerastet sind. Zum Lösen leicht nach unten drücken, die Griffe in Pfeilrichtung zusammendrücken, bis sich die beiden Nocken berühren. Die Pratze hinten um etwa 12° anheben. Die Griffe erst loslassen, wenn beide Rasthaken aus den Fenstern heraus sind. Beide vorderen Haken bleiben eingehängt. Entspannt lagern.
* **Passprobe** Bei Ø8mm Rohrdurchmesser ist an den beiden Druckflächen ein Federweg von 0,6mm vorgesehen. Das Rohr darf sich weder verschieben noch verdrehen. Bei unvollständiger Verriegelung, zu hohem Kraftaufwand, Rissen oder Weißbruch an den Federarmen die Lehre nicht verwenden.
* **Schiene** Schiene und Grundkörper auf eine ebene Unterlage legen. Zwei Schrauben mit je einer Unterlegscheibe durch die Langlöcher stecken und mit den rückseitigen Muttern verschrauben. In der Mitte der Langlöcher beginnen. Der Verstellweg entlang der Rohrachse beträgt etwa ±3mm.
* **Anschlag** Die dritte Mutter von unten in die Schiene einsetzen. Den Anschlag mit der Beschriftung nach oben aufsetzen. Das Dreieck neben der gewählten Kennung zeigt zur Bohrbuchse. Die passende Nut auf den Steg der Schiene setzen. Den Anschlag leicht von der Buchse wegschieben, flach andrücken und mit der dritten Schraube im fluchtenden Loch sichern. R steht für den Reflektor, D1–D12 für die Direktoren. Zum Umstellen die Anschlagschraube herausnehmen. Für die zweite Reihe den Anschlag mit der Schrift nach oben um 180° drehen. Beide D6-Stufen haben dasselbe Maß.

#### Empfohlene Druckeinstellungen

| Parameter            | Wert        |
|:---------------------|:------------|
| **Material**         | PETG        |
| **Düsendurchmesser** | 0.4mm       |
| **Schichthöhe**      | 0.2mm       |
| **Wandstärke**       | 4 Schichten |
| **Obere Schichten**  | 5 Schichten |
| **Untere Schichten** | 5 Schichten |
| **Fülldichte**       | 30%         |
| **Füllmuster**       | Gyroid      |

#### Ausrichtung & Stützstrukturen
* **Ausrichtung** Die Lage in der STEP-Datei übernehmen. Buchsensitz und Steg der Schiene zeigen nach oben. Die mit Pfeilen markierte Seite der Spannpratze und die Beschriftung des Anschlags liegen auf dem Druckbett.
* **Stützstrukturen:** **Nicht erforderlich.**

---

### 3. Bohrlehren für Vierkantrohre

#### Elementbohrungen im 20x20mm-Boom

* [boom_element_drill_jig_3_3.step](./boom_element_drill_jig_3_3.step) — Für die Elementseite und die Gegenseite. Zwei Stahlbohrbuchsen 3,3x10x15mm.
* [boom_element_drill_jig_6.step](./boom_element_drill_jig_6.step) — Für die beiden Seitenflächen. Zwei Stahlbohrbuchsen 6x12x15mm und ein glatter Stift Ø3,2x70mm zum Ausrichten.
* **Montage** Fügen Sie die Absätze an den Schrägflächen der beiden Hälften zusammen. Verwenden Sie pro Lehre zwei Innensechskantschrauben M3x24mm und zwei M3-Sechskantmuttern. Ziehen Sie die schräg sitzenden Schrauben abwechselnd an, bis die Backen an allen vier Rohrflächen anliegen.
* **Bohrbuchsen** Drücken Sie die Buchsen bis zum Anschlag in die Bohrungen mit Ø10,2mm bzw. Ø12,2mm. Beim Wenden liegt die Lehre auf den beiden ebenen Auflageflächen. In der durchgehenden geraden Nut liegen auf beiden Seiten der Buchse 6mm frei. Fassen Sie die Buchse dort mit Daumen und Zeigefinger und ziehen Sie sie gerade heraus. Bei festem Sitz trennen Sie die Hälften und drücken die Buchse mit einem 2,5mm-Innensechskantschlüssel durch die kleine versetzte Bohrung von innen heraus.

#### Rohrenden

* **Bauteile:**
    * `hinge_drill_jig_17_5.step` Boom, Elementseite und Gegenseite (P17.5)
    * `hinge_drill_jig_10.step` Seitliche Bohrungen am vorderen Ende des hinteren und des mittleren Boom-Abschnitts (P10)
    * `hinge_drill_jig_13_5.step` Seitliche Bohrungen am hinteren Ende des mittleren und des vorderen Boom-Abschnitts (P13.5)
    * [mast_drill_jig_hinge_modular.step](./mast_drill_jig_hinge_modular.step) Vertikaler Mast, Scharnierende
    * [mast_drill_jig_pin.step](./mast_drill_jig_pin.step) Vertikaler Mast, Sicherungsstift
    * [spreader_drill_jig_modular.step](./spreader_drill_jig_modular.step) Mittelstück sowie Innen- und Außenstücke
* **Hinweis:** Jede Bohrlehre für Rohrenden besteht aus zwei Hälften. Pro Lehre werden vier Innensechskantschrauben M3x24mm und vier Sechskantmuttern M3 benötigt.
* **Stahlbohrbuchsen:** Verwenden Sie 4,2x10x15mm für Scharniere und Riegel am Boom, 5,2x12x15mm für die Scharniere des H-Rahmens und 6x12x15mm für die Sicherungsstifte der Masten (Innen-Ø x Außen-Ø x Länge).

#### Maststücke des teilbaren Rahmens

An beiden Enden jedes 25-mm-Masts dasselbe Paar gegenüberliegender Flächen bearbeiten. Am Scharnierende zwei Bohrungen Ø5,2 mm im Abstand von 8 mm zur Stirnfläche und je 7 mm beidseits der Mittellinie setzen. Die dritte Bohrung Ø5,2 mm liegt mittig bei **29 mm**. Am anderen Ende mittig bei 13 mm für den Federknopf mit Ø6 mm bohren.

![Drei Scharnierbohrungen und eine Federknopfbohrung an den beiden Mastenden](../../../images/h_frame/mast-drilling.png)

#### Teilbare Traverse

[spreader_drill_jig_modular.step](./spreader_drill_jig_modular.step) enthält zwei Backen und einen herausnehmbaren Anschlag. Vier Innensechskantschrauben M3x24mm mit Muttern und eine Stahlbohrbuchse 5,2x12x15mm verwenden. Die beschrifteten Flächen der Backen nach unten legen, den Anschlag wie in der Datei flach drucken.

Die Bilder von links nach rechts lesen. Eine Bohrbuchse von Bohrung zu Bohrung umsetzen. Bei 11 mm Sitztiefe stehen 4 mm über. Der grüne Pfeil zeigt zum äußeren Ende des Innenstücks.

![Anschlag für Verbinder, Sichtfenster am Innenstück und Anschlag am Außenstück](../../../images/h_frame/spreader-drilling.png)

* **33** — Anschlag bei 33 einstecken. Das Rohr bis zum Anschlag einschieben. Auf jeder Seite nur durch die einzelne mittlere Bohrung bohren. Dies gilt für beide Enden des 188mm langen Mittelstücks und der Innenstücke sowie für das Verbindungsende der Außenstücke.
* **Innenstück** — Anschlag herausziehen. Vom äußeren Ende 419,5mm abmessen und seitlich einen Querstrich anreißen. Die Markierung 32.5 weist nach außen. Den Strich an den beiden Spitzen des Rautenfensters ausrichten. Schrauben abwechselnd anziehen, Ausrichtung prüfen und beidseitig je fünf Löcher bohren.
* **32.5** — Anschlag bei 32.5 einsetzen. Das freie Ende des Außenstücks anschlagen. Auf der Scharnierseite und der gegenüberliegenden Seite je fünf Löcher bohren.

Die Verbinder- und Scharnierbohrungen liegen auf benachbarten Flächen. Das Rohr beim Wechsel um 90° drehen. Die Vorrichtung sichern, jeweils nur eine Wand durchbohren und die Buchse herausnehmen. Rohr und Vorrichtung eingespannt um 180° wenden und erneut sichern. Verbinder und Scharnier zunächst an Reststücken prüfen.

Nur für die 1450-mm-Traverse sind `mast_drill_jig_hinge.step` (24,5 mm) und `spreader_drill_jig.step` (drei Löcher) vorgesehen. [Ursprünglicher 1450-mm-Rahmen mit Bohrlehren](../../../instruction/legacy-h-frame/README_de.md)

#### Empfohlene Druckeinstellungen

| Parameter            | Wert        |
|:---------------------|:------------|
| **Material**         | PETG        |
| **Düsendurchmesser** | 0.4mm       |
| **Schichthöhe**      | 0.2mm       |
| **Wandstärke**       | 4 Schichten |
| **Obere Schichten**  | 5 Schichten |
| **Untere Schichten** | 5 Schichten |
| **Fülldichte**       | 30%         |
| **Füllmuster**       | Gyroid      |

#### Ausrichtung & Stützstrukturen
* **Ausrichtung:** Legen Sie beide Teile mit der Beschriftung nach unten auf das Druckbett. Die Achsen der Buchsenbohrungen verlaufen parallel zur Z-Achse.
* **Stützstrukturen:** **Nicht erforderlich.**

---
---

## 日本語 (Japanese)

このディレクトリには3種類のドリルジグ（穿孔治具）が含まれています。
1.  **給電素子用ドリルジグ:** `driven_element_drill_jig.step`
2.  **無給電素子用ドリルジグ:** `element_drill_jig.step`
3.  **角パイプ用ドリルジグ** (八木ブームとHフレーム)

各パーツに適した設定を使用してください。

### 1. 給電素子用ドリルジグ

* **パーツ**　[driven_element_drill_jig.step](./driven_element_drill_jig.step) に本体と側面の押さえ板が入っています。
* **用途**　押さえ板でパイプの短い直線部と長い直線部を本体の同じ基準面に押し当てます。両側のブッシュは同軸で、穴の軸はパイプの曲げ面内にあります。
* **使用部品**　M3x24mmの六角穴付きボルト3本、M3六角ナット3個、3.3x10x15mmの鋼製ドリルブッシュ2個（内径 x 外径 x 長さ）。
* **組み立て**　ボルトとナット各3個で押さえ板を取り付けます。両側からØ10.2mmの穴にブッシュを押し込みます。穴の深さは11mmで、ブッシュが4mm出ます。治具を裏返してもブッシュにがたつきがなく、抜け落ちないことを確認します。内径に合う真っすぐなピンを両方のブッシュに通し、滑らかに動くことを確認して引き抜きます。
* **ブッシュの取り外し**　両側の切り欠きからブッシュをつまんで真っすぐ引き抜きます。固い場合はパイプを抜き、2.5mmの六角レンチの長い方を本体端面の下側の斜め穴に差し込んで上のブッシュを押し出します。下のブッシュは上側の斜め穴から押し出します。

#### 推奨印刷設定

| パラメータ      | 値                    |
|:-----------|:---------------------|
| **素材**     | PETG                 |
| **ノズル径**   | 0.4mm                |
| **積層ピッチ**  | 0.2mm                |
| **壁の厚さ**   | 4 層                  |
| **上部レイヤー** | 5 層                  |
| **底部レイヤー** | 5 層                  |
| **充填密度**   | 30%                  |
| **充填パターン** | ジャイロイド (Gyroid)    |

#### 配置とサポート
* **配置**　STEPファイルの向きで印刷します。本体のブッシュ穴をプリンターのZ軸に平行にし、押さえ板は刻印面を下にします。
* **サポート:** **不要です。**

---

### 2. 無給電素子用ドリルジグ

* **部品**　[element_drill_jig.step](./element_drill_jig.step) には本体、二股の押さえ板、調整レール、両側に段のあるストッパーが入っています。V溝で Ø8mm のパイプの中心を合わせ、穴の両脇を押さえ板で固定します。上側の鋼製ブッシュ1個でハンドドリルを案内し、両側の管壁を一度に貫通させます。
* **必要な金具**　鋼製ドリルブッシュ 3.3x10x15mm（内径 x 外径 x 長さ）1個、M3x24mm 六角穴付きボルト3本、M3 六角ナット3個、M3 平座金2枚（外径7mm、厚さ0.5mm）。
* **ブッシュ**　上から Ø10.2mm の取付穴の底まで差し込みます。穴の深さは11mmで、ブッシュが4mm突き出ます。がたつきがなく、電源を切り離した状態で Ø3.3mm のドリル刃が滑らかに通ることを確認します。取り外すときはパイプを抜き、ブッシュを真上に引き抜きます。固い場合は、底面の Ø9mm の逃げ穴から先端が平らな Ø5mm の丸棒を入れ、ブッシュの端面を押します。
* **押さえ板の着脱**　パイプを抜き、本体手前の2本の横桟の下と押さえ板のくぼみから糸引きを取り除きます。矢印を上にしてブッシュ台を両側から挟み、押さえ板の奥を底面に対して約38°持ち上げます。上向きのフック2つをパイプの溝側から手前に向け、横桟の下に斜めに通します。先端が手前に出たら奥を下げ、左右のくぼみに横桟を収めます。取り外しは逆の手順です。
* **手前の支点**　くぼみの底面が横桟を下から押し上げ、上向きの先端が横桟の外側に掛かって奥への抜けを防ぎます。アーム下の段で沈み込みを制限します。支点に軸ピンやねじは不要です。
* **奥のフック**　各フックはばね部の外側から3.2mm突き出し、先端の厚さは2.4mmです。左右のばね部が元の位置に戻ると、窓の上縁との掛かり代は片側2.65mmになります。
* **固定と解除**　Ø8mm の端材を通し、奥のつまみ2か所を同時に押し下げます。左右の窓から両方のフックが掛かったことを確認します。解除するときは軽く押し下げ、矢印に沿って2つの突起が触れるまでつまみを内側に寄せ、手前のフックを掛けたまま奥を約12°持ち上げます。奥のフックが両方とも窓から抜けたら、つまみを離します。保管時はロックを外します。
* **試し締め**　Ø8mm のパイプを固定するとき、2か所の押さえ部のたわみは設計上0.6mmです。穴あけ前に、パイプがずれたり回ったりしないことを確かめます。片方でもフックが掛からない場合、過度な力が要る場合、ばね部に白化や亀裂がある場合は使用を中止します。
* **レール**　本体とレールを同じ平面に置きます。平座金を付けたボルト2本をレールの長穴に通し、裏側のナットで固定します。最初は長穴の中央で締めます。パイプの軸方向に約 ±3mm 調整できます。
* **ストッパー**　残りのナットをレールの底面に入れます。刻印を上にし、使用する番号の横の三角印をブッシュに向け、対応する溝をレールの突起にはめます。ブッシュから離れる方向に軽く押し当て、浮かないように押さえて、位置の合う穴に残りのボルトを通して固定します。R は反射器、D1–D12 は導波器です。段を変えるときはストッパーのボルトを外します。反対側を使うときは刻印を上にしたまま水平に180°回します。両側の D6 は同じ長さです。

#### 推奨印刷設定

| パラメータ      | 値                    |
|:-----------|:---------------------|
| **素材**     | PETG                 |
| **ノズル径**   | 0.4mm                |
| **積層ピッチ**  | 0.2mm                |
| **壁の厚さ**   | 4 層                  |
| **上部レイヤー** | 5 層                  |
| **底部レイヤー** | 5 層                  |
| **充填密度**   | 30%                  |
| **充填パターン** | ジャイロイド (Gyroid)    |

#### 配置とサポート
* **配置**　STEP ファイルの向きで配置します。本体のブッシュ取付穴とレールの突起を上にし、押さえ板の矢印がある面とストッパーの刻印面をプリントベッドに付けます。
* **サポート:** **不要です。**

---

### 3. 角パイプ用ドリルジグ

#### 20x20mm ブームのエレメント取付穴

* [boom_element_drill_jig_3_3.step](./boom_element_drill_jig_3_3.step)　エレメント取付面とその反対面に使用します。3.3x10x15mm の鋼製ドリルブッシュを2個用意します。
* [boom_element_drill_jig_6.step](./boom_element_drill_jig_6.step)　左右の側面に使用します。6x12x15mm の鋼製ドリルブッシュ2個と、位置決め用に Ø3.2x70mm の丸棒1本を用意します。
* **組み立て**　上下の斜面の段差をかみ合わせます。治具1組につき M3x24mm の六角穴付きボルト2本と M3 六角ナット2個を使います。斜めに通したボルトを交互に締め、治具を角パイプの4面に密着させます。
* **ブッシュ**　取付穴はそれぞれ Ø10.2mm と Ø12.2mm です。ブッシュを奥まで押し込みます。裏返すと治具の両端の平面が作業台に当たります。取り外すときは、端から端まで通った直線の溝に沿ってブッシュの両側に指を入れ、6mm 露出した部分をつまんで真っすぐ引き抜きます。固い場合は治具を上下に分け、内側の中心からずれた小穴に 2.5mm の六角レンチを差し込み、ブッシュの縁を押して抜きます。

#### 角パイプの端部

* **パーツ:**
    * `hinge_drill_jig_17_5.step` ブームのエレメント取付面とその反対面 (P17.5)
    * `hinge_drill_jig_10.step` ブーム後部と中央部の前端側面 (P10)
    * `hinge_drill_jig_13_5.step` ブーム中央部と前部の後端側面 (P13.5)
    * [mast_drill_jig_hinge_modular.step](./mast_drill_jig_hinge_modular.step) 垂直マストのヒンジ側
    * [mast_drill_jig_pin.step](./mast_drill_jig_pin.step) 垂直マストのピン側
    * [spreader_drill_jig_modular.step](./spreader_drill_jig_modular.step) 中央管、内側管、外側管
* **注意:** 端部用の治具は上下2つのパーツで構成されます。1組につきM3x24mmの六角穴付きボルト4本とM3六角ナット4個を使用します。
* **鋼製ドリルブッシュ:** ブームのヒンジ穴とラッチ穴には4.2x10x15mm、Hフレームのヒンジ穴には5.2x12x15mm、垂直マストのピン穴には6x12x15mmを使用します（内径 x 外径 x 長さ）。

#### 分割式のマスト

25 mm角のマストは両端とも同じ一対の対向面に加工します。ヒンジ側は端面から8 mm、中心線の左右7 mmに各1穴、端面から**29 mm**の中心線上に1穴、いずれもØ5.2 mmです。反対側は端面から13 mmの中心線上にØ6 mmのボタン穴を開けます。

![マスト両端のヒンジ用3穴とボタン用1穴](../../../images/h_frame/mast-drilling.png)

#### 分割式水平スプレッダー

[spreader_drill_jig_modular.step](./spreader_drill_jig_modular.step) には上下の治具と着脱式のストッパーが入っています。M3x24mmの六角穴付きボルトとナットを各4個、5.2x12x15mmの鋼製ドリルブッシュを使います。上下の治具は刻印面を下にし、ストッパーはファイルの向きで平らに印刷します。

図は左から順に3通りの使い方を示します。ブッシュは1個を順に移します。座の深さは11 mmで4 mmが外に出ます。緑の矢印は内側管の外端を示します。

![継手用ストッパー、内側管の窓合わせ、外側管用ストッパー](../../../images/h_frame/spreader-drilling.png)

* **33**　33の溝にストッパーを入れ、管端を当てます。両面とも中央の1か所だけを加工します。188mmの中央管と内側管は両端、外側管は接続側の端だけに使います。
* **内側管の5穴**　ストッパーを抜き、外側の管端から419.5mmの位置に横線を引きます。32.5の刻印を外に向け、ひし形窓の上下の頂点に線を合わせます。ボルトを交互に締め、線を再確認して両面を各5か所加工します。
* **32.5**　32.5の溝にストッパーを入れ、外側管の自由端を当てます。ヒンジ面と反対面に各5か所の穴を加工します。

ジョイント穴とヒンジ穴は隣り合う面にあります。工程を変えるときは角パイプを90°回します。治具を固定し、外から片側の管壁だけを貫通させます。ブッシュを抜き、締めたまま管ごと180°反転して再固定し、反対側を加工します。最初に端材で試し、ジョイントとヒンジの穴位置を確認します。

`mast_drill_jig_hinge.step`（中央穴24.5 mm）と`spreader_drill_jig.step`（3穴）は1450 mm一体型専用です。 [1450 mm一体型と専用治具](../../../instruction/legacy-h-frame/README_ja.md)

#### 推奨印刷設定

| パラメータ      | 値                    |
|:-----------|:---------------------|
| **素材**     | PETG                 |
| **ノズル径**   | 0.4mm                |
| **積層ピッチ**  | 0.2mm                |
| **壁の厚さ**   | 4 層                  |
| **上部レイヤー** | 5 層                  |
| **底部レイヤー** | 5 層                  |
| **充填密度**   | 30%                  |
| **充填パターン** | ジャイロイド (Gyroid)    |

#### 配置とサポート
* **配置:** 上下とも刻印面を下にしてプリントベッドに置き、ブッシュ穴の軸をプリンターのZ軸と平行にしてください。
* **サポート:** **不要です。**
