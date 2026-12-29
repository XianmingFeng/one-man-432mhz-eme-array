# Aluminum Pipe Machining Instructions

[English](#english) | [中文 (Chinese)](#中文-chinese) | [Deutsche (German)](#deutsche-german) | [日本語 (Japanese)](#日本語-japanese)

---

## English

### Overview
This directory contains STEP models of the 6063 aluminum square tubes for the folding Yagi booms and H-frame, the driven element arms, the reflector and the directors.

All parts must be precisely cut to length and drilled. The provided `.step` files are dimensionally accurate and can be used for both manual (DIY) manufacturing and professional CAM processing.

### General Manufacturing Recommendations

There are two primary methods to manufacture these parts:

**1. Manual (DIY) Machining**
* Parts can be cut to length with a hand saw and drilled using a hand drill or drill press.
* **Drilling Jigs (CRITICAL):** For all critical hole alignments (e.g., hinge and latch holes on the booms, hinge holes on the H-frame), it is **ESSENTIAL** to 3D print and use the corresponding drilling jigs available in the `../3d_print/drilling_jig/` directory. This ensures all folding components align and operate smoothly.
    * Use `hinge_drill_jig_17_5.step` (P17.5) on the boom element mounting face and its opposite. Turn the tube 90° and use `hinge_drill_jig_10.step` (P10) or `hinge_drill_jig_13_5.step` (P13.5) as listed below. All hinge and latch holes are Ø4.2mm.
    * Use [mast_drill_jig_hinge_modular.step](../3d_print/drilling_jig/mast_drill_jig_hinge_modular.step) for the hinge end and [mast_drill_jig_pin.step](../3d_print/drilling_jig/mast_drill_jig_pin.step) for the pin end of each vertical mast.
    * [spreader_drill_jig_modular.step](../3d_print/drilling_jig/spreader_drill_jig_modular.step) — One jig for the joint and hinge holes in all three spreader parts.
* For the tube ends, seat the cut end against the stop. Drill one wall at a time from the outside. Remove the bushing and turn the tube and jig together 180° to drill the opposite wall.

**2. Professional (CNC) Machining**
* The `.step` files provided are **CAM-ready**.
* You can send these files directly to a machining service (e.g., for laser cutting or CNC milling) for professional and highly accurate manufacturing.

---

### Bill of Materials (BOM) & Machining Details

Quantities in Modules 1, 3, 4 and 5 cover four Yagis. Double them for eight. For Module 2 use the separate expansion column.

#### Module 1: Yagi Antenna Booms (4 Assemblies total)
These components assemble to create four individual, three-section, foldable 14-element Yagis.

| Part File (STEP)        | Material              | Qty (per Array) | Description & Machining Notes                                                                                                                                                                                                                                                     |
|:------------------------|:----------------------|:----------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `yagi_boom_front.step`  | 20x20x1mm Square Tube | 4               | **Front Boom Section.** <br> • **Element Holes:** D9–D12 (151.5, 442.5, 724.5, 957.5 mm) <br> • **Hinge/Latch Holes:** Densely clustered holes at the joint end for folding hinges and latches. <br> • **Jig:** Rear end, P17.5 then P13.5. |
| `yagi_boom_middle.step` | 20x20x1mm Square Tube | 4               | **Middle Boom Section.** <br> • **Element Holes:** D6–D8 (189.5, 474.5, 761.5 mm) <br> • **Hinge/Latch Holes:** Densely clustered holes at the ends for folding hinges and latches. <br> • **Jig:** Rear end, P17.5 then P13.5. Front end, P17.5 then P10. |
| `yagi_boom_rear.step`   | 20x20x1mm Square Tube | 4               | **Rear Boom Section.** <br> • **Element Holes:** Refl, DE, D1–D5 (40, 144.5, 193, 286, 468, 681, 928 mm) <br> • **Hinge/Latch Holes:** Densely clustered holes at the joint end for folding hinges and latches. <br> • **Jig:** Front end, P17.5 then P10. |

**Boom element holes**

Measure each hole center from the **rear cut end of that section**, towards D12. The rear end faces the reflector. Use a square to scribe a transverse line on the side of the tube at each position. Drill all Ø3.3mm holes in a section before changing jigs. Try the first pair on an offcut and check that the bushings stay seated when turned over and that the Ø3.2mm pin slides through both holes.

1. **Mounting face and opposite face** Slide [boom_element_drill_jig_3_3.step](../3d_print/drilling_jig/boom_element_drill_jig_3_3.step) along the tube until the line passes through both tips of the diamond window. Tighten the screws alternately and recheck the line. Secure the jig and drill one wall from the outside with a Ø3.3mm bit. Keep the jaws tight, turn the tube and jig over together and secure them again. Drill the other wall through the second bushing.
2. **Side holes** Deburr the holes, rotate the tube 90° and fit [boom_element_drill_jig_6.step](../3d_print/drilling_jig/boom_element_drill_jig_6.step). Pass a Ø3.2mm pin through the side openings and both Ø3.3mm holes. Tighten the screws, **withdraw the pin** and drill the two Ø6mm holes from the outside, one wall at a time.

---
#### Module 2

##### Modular H-frame for four or eight Yagis

[Hstack.step](../assembly/Hstack.step) · [Hstack_8.step](../assembly/Hstack_8.step) · [Jig setup](../3d_print/drilling_jig/README.md#modular-spreader) · [Original 1450 mm frame and jigs](../../instruction/legacy-h-frame/README.md)

Build the two inner columns first. To add two outer columns, keep the center tube and both inner segments. The hole patterns distinguish the two 1016 mm parts. Mark the outboard end of each before drilling.

| Part | Square tube × length (mm) | For four | Add for eight | Drilling jig |
|---|---|---|---|---|
| [Center tube](./stacking_horizontal_spreader_center.step) | 30×30×1 × 188 | 1 | 0 | [Spreader](../3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [Inner segment](./stacking_horizontal_spreader_inner.step) | 30×30×1 × 1016 | 2 | 0 | [Spreader](../3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [Outer segment](./stacking_horizontal_spreader_outer.step) | 30×30×1 × 1016 | 0 | 2 | [Spreader](../3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [Mast](./stacking_vertical_mast_modular.step) | 25×25×1 × 650 | 4 | 4 | [Hinge](../3d_print/drilling_jig/mast_drill_jig_hinge_modular.step) · [Button](../3d_print/drilling_jig/mast_drill_jig_pin.step) |

**Trial joint before cutting.** Fit the actual coupler, M8×40 lever and two offcuts together. With a 100 mm coupler, the drawing assumes 78 mm between side holes, 33 mm from each hole to its tube end and a 12 mm gap. Each tube enters 44 mm. If the coupler stops at 43 mm, the gap becomes 14 mm. Check the hole pitch, tube lengths and column spacing again before using the 33 mm stop.

**Side faces, Ø5.2 mm.** Drill on the centerline 33 mm from both ends of the center tube and of each inner segment. On the outer segments drill only the end facing the center. The holes in the inner tubes serve for alignment. Leave them free of rivets.

**Top and bottom faces, Ø5.2 mm.** Measure from the outboard end toward the center. Each pair straddles the centerline. Repeat all five holes on the opposite face. The center tube has no hinge holes.

| Tube | Pair, ±7 mm | Center hole | Pair, ±10.5 mm |
|---|---|---|---|
| Inner | 403 mm | 419.5 mm | 455 mm |
| Outer | 16 mm | 32.5 mm | 68 mm |

Use the same two opposite faces for both ends of each 25 mm mast. At the hinge end drill two Ø5.2 mm holes 8 mm from the end, 7 mm either side of the centerline, and a third on the centerline at **29 mm**. The Ø6 mm button hole is centered 13 mm from the other end.

---

#### Module 3: Interface & Adapter Parts
This part serves as a shim or sleeve to ensure a tight fit between the booms and the mounting connectors.

| Part File (STEP)   | Material                | Qty (per Array) | Description & Machining Notes                                                                                                                                                                                                                                                                         |
|:-------------------|:------------------------|:----------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [boom_sleeve.step](./boom_sleeve.step) | 25×25×2.5 mm | 8 | One file represents one half. Cut four 25 mm blanks and split each along its length. Finish to the U-profile and Ø5.2 mm hole in the model. Two halves per T-connector. Make eight more halves for eight Yagis. Use two M5×8 blind rivets, one on each side through the plate, half-sleeve and adjacent boom wall. [Drilling and riveting](../../instruction/README.md#step-62-mounting-the-yagis-on-the-h-frame) |

---
#### Module 4 — Driven element arms (4 pairs)

| Part File (STEP) | Material | Qty (per Array) | Description & Machining Notes |
|:---|:---|:---|:---|
| [driven_element_arm.step](./driven_element_arm.step) | Ø10mm round tube, 1mm wall | 8 | **Finished arm.** Leave both ends long, bend 7.58° towards the reflector on a 20mm centerline radius, then trim both ends. Drill a Ø3.3mm hole in each wall, 4.95mm from the inner end, with the hole axis in the bend plane. |

For hand bending, one [adjustable stop and bend gauge](../3d_print/tube_bender_stop/README.md#english) can be used for all eight arms. Set the stop with an offcut from the same batch. Check the 7.58° bend after springback and mark both cuts through the gauge slots.

The model shares the feed box origin. The positive Y axis points towards D12. Both arm tips bend towards the reflector (−Y). Rotate a copy 180° about the Y axis through the feed point for the other arm. The Ø8mm bore fits over the hexagonal ends of `feed_box_isolator`, which measure 8.10mm across the corners. This gives 0.05mm of radial interference at each corner.

---
#### Module 5 — Reflector and directors

Each Yagi uses one reflector and twelve directors. Cut four of each length from 8mm OD aluminum tube with a 1mm wall (6mm ID). Select the element number on the [parasitic element jig](../3d_print/drilling_jig/README.md#2-parasitic-element-jig). Seat the tube lightly against the stop and clamp it. Guide a Ø3.3mm bit through the single bushing and drill through both walls from one side in one pass. On the first tube at each setting, check that the hole is equidistant from both ends.

| Part File (STEP) | Element | Cut length (mm) | Hole center from either end (mm) | Qty (per Array) |
|:---|:---|---:|---:|---:|
| [reflector.step](./reflector.step) | Refl | 330.7 | 165.35 | 4 |
| [director_01.step](./director_01.step) | D1 | 311.7 | 155.85 | 4 |
| [director_02.step](./director_02.step) | D2 | 306.7 | 153.35 | 4 |
| [director_03.step](./director_03.step) | D3 | 294.7 | 147.35 | 4 |
| [director_04.step](./director_04.step) | D4 | 288.7 | 144.35 | 4 |
| [director_05.step](./director_05.step) | D5 | 284.7 | 142.35 | 4 |
| [director_06.step](./director_06.step) | D6 | 281.7 | 140.85 | 4 |
| [director_07.step](./director_07.step) | D7 | 277.2 | 138.6 | 4 |
| [director_08.step](./director_08.step) | D8 | 273.7 | 136.85 | 4 |
| [director_09.step](./director_09.step) | D9 | 270.7 | 135.35 | 4 |
| [director_10.step](./director_10.step) | D10 | 268.7 | 134.35 | 4 |
| [director_11.step](./director_11.step) | D11 | 266.7 | 133.35 | 4 |
| [director_12.step](./director_12.step) | D12 | 258.7 | 129.35 | 4 |

The models share the boom coordinate system. Each tube runs along X, with its centerline 19mm above the boom axis. The gap between the tube and the boom is 5mm.

---
---

## 中文 (Chinese)

### 概览
此目录包含折叠式八木主梁和 H 型框架所用的 6063 铝合金方管，以及激励振子半臂、反射器和引向器的成品 STEP 模型。

所有零件都必须被精确地切割到指定长度并钻孔。所提供的 `.step` 文件尺寸精确，既可用于手动 (DIY) 制造，也可直接用于专业的 CAM 加工。

### 通用制造建议

有两种主要方法来制造这些零件：

**1. 手动 (DIY) 加工**
* 可以使用手锯切割长度，并使用手电钻或台钻钻孔。
* **钻孔夹具 (关键):** 对于所有关键的孔位对齐（例如，主梁上的铰链和锁扣孔，H 型框架上的铰链孔），**必须** 3D 打印并使用 `../3d_print/drilling_jig/` 目录中相应的钻孔夹具。这能确保所有折叠部件正确对齐且运行顺畅。
    * 八木主梁的铰链孔和锁扣孔均为 Ø4.2mm。先用 `hinge_drill_jig_17_5.step` (P17.5) 钻振子安装面和对面的孔。将方管转 90°，按下表选用 `hinge_drill_jig_10.step` (P10) 或 `hinge_drill_jig_13_5.step` (P13.5) 钻侧面的孔。
    * 立杆 的铰链端使用 [mast_drill_jig_hinge_modular.step](../3d_print/drilling_jig/mast_drill_jig_hinge_modular.step)，弹珠端使用 [mast_drill_jig_pin.step](../3d_print/drilling_jig/mast_drill_jig_pin.step)。
    * [spreader_drill_jig_modular.step](../3d_print/drilling_jig/spreader_drill_jig_modular.step) — 一套钻模加工中央短管、内段和外段的对接孔及铰链孔。
* 加工管端孔时，将方管切口抵住夹具内的挡面。每次从外向内钻一层管壁，钻好一面后取出钻套，将方管连同夹具一起翻转 180°，再钻另一面。

**2. 专业 (CNC) 加工**
* 此目录中提供的 `.step` 文件是**符合 CAM 加工标准**的。
* 您可以将这些文件直接发送给机械加工服务商 (例如，激光切割或 CNC 铣削)，以进行专业且高精度的制造。

---

### 物料清单 (BOM) 与加工详情

模块 1、3、4、5 按四根八木列出用量，制作八根时数量加倍。模块 2 的 H 型架按表内的增配数量备料。

#### 模块 1: 八木天线主梁 (Yagi Booms) (共 4 套)
这些组件用于组装成四根独立、三段式、可折叠的 14 单元八木天线。

| 零件文件 (STEP)             | 材料           | 阵列所需数量 | 描述与加工说明                                                                                                                                              |
|:------------------------|:-------------|:-------|:-----------------------------------------------------------------------------------------------------------------------------------------------------|
| `yagi_boom_front.step`  | 20x20x1mm 方管 | 4      | **主梁 - 前段。** <br> • **振子孔:** D9–D12 (151.5、442.5、724.5、957.5 mm) <br> • **铰链/锁扣孔:** 接头端密集的孔洞，用于安装折叠铰链和弹簧锁扣。 <br> • **夹具:** 后端先用 P17.5，再用 P13.5。 |
| `yagi_boom_middle.step` | 20x20x1mm 方管 | 4      | **主梁 - 中段。** <br> • **振子孔:** D6–D8 (189.5、474.5、761.5 mm) <br> • **铰链/锁扣孔:** 两端密集的孔洞，用于安装折叠铰链和弹簧锁扣。 <br> • **夹具:** 后端先用 P17.5，再用 P13.5。前端先用 P17.5，再用 P10。 |
| `yagi_boom_rear.step`   | 20x20x1mm 方管 | 4      | **主梁 - 后段。** <br> • **振子孔:** Refl、DE、D1–D5 (40、144.5、193、286、468、681、928 mm) <br> • **铰链/锁扣孔:** 接头端密集的孔洞，用于安装折叠铰链和弹簧锁扣。 <br> • **夹具:** 前端先用 P17.5，再用 P10。 |

**主梁振子孔**

上表的振子孔位从**各段方管的后端面**量至孔中心。朝向反射器的一端为后端。按表中尺寸，用角尺在方管侧面划横线。先用同规格的余料试钻一组，确认翻面时钻套不会掉出，Ø3.2mm 定位销能顺畅穿过两壁的孔。每段的 Ø3.3mm 孔全部钻完后再换夹具。

1. **振子安装面和对面**　沿方管滑动 [boom_element_drill_jig_3_3.step](../3d_print/drilling_jig/boom_element_drill_jig_3_3.step)，使划线对准菱形窗口的上、下两个尖角。交替拧紧两颗螺钉，复核划线。固定好夹具，用 Ø3.3mm 钻头从外向内钻透一层管壁。保持夹紧，将方管连同夹具翻转 180°，重新固定后从另一只钻套钻对面。
2. **两侧孔**　清除孔口毛刺，将方管转 90°，换上 [boom_element_drill_jig_6.step](../3d_print/drilling_jig/boom_element_drill_jig_6.step)。将 Ø3.2mm 定位销穿过夹具两侧的开口和方管上已钻好的两个 Ø3.3mm 孔。拧紧螺钉，**抽出定位销**，按同样的方法从两侧分别钻 Ø6mm 孔。

---
#### 模块 2

##### 分段式 H 型架（四阵列、八阵列）

[Hstack.step](../assembly/Hstack.step) · [Hstack_8.step](../assembly/Hstack_8.step) · [钻模用法](../3d_print/drilling_jig/README.md#分段式水平梁) · [1450 mm 整梁版及配套钻模](../../instruction/legacy-h-frame/README_zh.md)

先做中间两列。扩到八阵列时保留中央短管和两根内段，在左右各加一根外段。内、外段都是 1016 mm，孔位不同，应先标出各自朝外的一端。

| 零件 | 方管规格 × 长度（mm） | 四阵列 | 扩至八阵列另加 | 钻孔夹具 |
|---|---|---|---|---|
| [中央短管](./stacking_horizontal_spreader_center.step) | 30×30×1 × 188 | 1 | 0 | [横梁](../3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [内段](./stacking_horizontal_spreader_inner.step) | 30×30×1 × 1016 | 2 | 0 | [横梁](../3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [外段](./stacking_horizontal_spreader_outer.step) | 30×30×1 × 1016 | 0 | 2 | [横梁](../3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [立杆](./stacking_vertical_mast_modular.step) | 25×25×1 × 650 | 4 | 4 | [铰链](../3d_print/drilling_jig/mast_drill_jig_hinge_modular.step) · [弹珠](../3d_print/drilling_jig/mast_drill_jig_pin.step) |

**下料前先试一处接头。** 用两段余料装上实物对接夹和 M8×40 可调位手柄。图中按夹长 100 mm、侧孔中心距 78 mm 设计。两侧孔心各距管端 33 mm，管端相距 12 mm，每端插入 44 mm。若实物每端只能插入 43 mm，管端间隙会变成 14 mm。此时应重新核对孔距、管长和列距，暂不使用 33 mm 挡位。

**前、后侧面，对接孔 Ø5.2 mm。** 中央短管和内段两端都钻，外段只钻靠内的一端。孔心在中线上，距端面 33 mm。内段两端的孔只用于对位，均不铆接。

**上、下表面，铰链孔 Ø5.2 mm。** 从朝外的端面向中央量。双孔的偏距分别从中线向两侧量，每面五孔。中央短管不钻铰链孔。

| 管件 | 双孔，偏距 ±7 mm | 中孔 | 双孔，偏距 ±10.5 mm |
|---|---|---|---|
| 内段 | 403 mm | 419.5 mm | 455 mm |
| 外段 | 16 mm | 32.5 mm | 68 mm |

每根 25 mm 立杆的两端在同一对相对面上钻孔。铰链端距端面 8 mm 处在中线两侧各偏 7 mm 钻一孔，距端面 **29 mm** 处在中线上钻一孔，三孔均为 Ø5.2 mm。另一端沿中线距端面 13 mm 钻 Ø6 mm 弹珠孔。

---

#### 模块 3: 转接与适配零件
此零件用作垫片或套筒，以确保主梁和安装连接件之间紧密配合。

| 零件文件 (STEP)        | 材料             | 阵列所需数量 | 描述与加工说明                                                                                                                                                    |
|:-------------------|:---------------|:-------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| [boom_sleeve.step](./boom_sleeve.step) | 25×25×2.5 mm | 8 | 文件为一片。取四段 25 mm 长的方管，每段纵向剖成两片，按图修成 U 形并加工 Ø5.2 mm 孔。每个 T 形接头用两片。扩至八阵列另做八片。 两颗 M5×8 抽芯铆钉分装在两侧，各穿过夹板、半衬套及本侧主梁管壁。[配钻和铆接图](../../instruction/README_zh.md#步骤-62将八木天线安装到-h-型框架) |

---
#### 模块 4　激励振子半臂（共 4 对）

| 零件文件 (STEP) | 材料 | 阵列所需数量 | 描述与加工说明 |
|:---|:---|:---|:---|
| [driven_element_arm.step](./driven_element_arm.step) | Ø10mm 圆管，壁厚 1mm | 8 | **激励振子半臂成品。** 两头留长，按管中心线半径 R20mm 向反射器方向弯曲 7.58°，弯好后再修齐两端。距内端面 4.95mm，在两侧管壁各钻一个 Ø3.3mm 孔，两孔同轴，孔轴线位于弯曲平面内。 |

手动弯管时，8 根半臂可共用一套[弯管器限位器和弯曲检具](../3d_print/tube_bender_stop/README.md#中文-chinese)。先用同批余料试弯，调好限位器。卸力回弹后，用检具检查 7.58° 弯角，再从两处划线槽标出切口。

半臂与馈电盒共用坐标原点。Y 轴正向指向 D12，两臂均向反射器方向（−Y）弯曲。复制一件，绕经过馈电中心的 Y 轴旋转 180°，即为另一臂。铝管内径 Ø8mm，`feed_box_isolator` 两侧六角插头的对角尺寸为 8.10mm，棱角处单边过盈 0.05mm。

---
#### 模块 5 反射器和引向器

每根八木用 1 根反射器和 12 根引向器。选用外径 8mm、壁厚 1mm、内径 6mm 的铝管，按下表每种长度各切 4 根。用[无源振子钻孔夹具](../3d_print/drilling_jig/README.md#2-无源振子钻孔夹具)按编号选挡，管端轻抵挡面后夹紧。用 Ø3.3mm 钻头从同一侧经一只钻套一次钻透两层管壁。每次换挡，先核对首件孔心到两端的距离是否相等。

| 零件文件 (STEP) | 振子 | 切割全长 (mm) | 端面至孔中心 (mm) | 阵列所需数量 |
|:---|:---|---:|---:|---:|
| [reflector.step](./reflector.step) | Refl | 330.7 | 165.35 | 4 |
| [director_01.step](./director_01.step) | D1 | 311.7 | 155.85 | 4 |
| [director_02.step](./director_02.step) | D2 | 306.7 | 153.35 | 4 |
| [director_03.step](./director_03.step) | D3 | 294.7 | 147.35 | 4 |
| [director_04.step](./director_04.step) | D4 | 288.7 | 144.35 | 4 |
| [director_05.step](./director_05.step) | D5 | 284.7 | 142.35 | 4 |
| [director_06.step](./director_06.step) | D6 | 281.7 | 140.85 | 4 |
| [director_07.step](./director_07.step) | D7 | 277.2 | 138.6 | 4 |
| [director_08.step](./director_08.step) | D8 | 273.7 | 136.85 | 4 |
| [director_09.step](./director_09.step) | D9 | 270.7 | 135.35 | 4 |
| [director_10.step](./director_10.step) | D10 | 268.7 | 134.35 | 4 |
| [director_11.step](./director_11.step) | D11 | 266.7 | 133.35 | 4 |
| [director_12.step](./director_12.step) | D12 | 258.7 | 129.35 | 4 |

反射器和引向器与主梁共用坐标系。铝管平行于 X 轴，管中心线比主梁中心线高 19mm，管底距主梁上表面 5mm。

---
---

## Deutsche (German)

### Übersicht
Dieses Verzeichnis enthält STEP-Modelle der Vierkantrohre aus der Aluminiumlegierung 6063 für die klappbaren Yagi-Booms und den H-Rahmen sowie der fertigen Dipolhälften, des Reflektors und der Direktoren.

Alle Teile müssen präzise auf Länge zugeschnitten und gebohrt werden. Die bereitgestellten `.step`-Dateien sind maßgenau und können sowohl für die manuelle (DIY) Fertigung als auch für die professionelle CAM-Verarbeitung verwendet werden.

### Allgemeine Fertigungsempfehlungen

Es gibt zwei Hauptmethoden, um diese Teile herzustellen:

**1. Manuelle (DIY) Bearbeitung**
* Teile können mit einer Handsäge auf Länge geschnitten und mit einer Handbohrmaschine oder Ständerbohrmaschine gebohrt werden.
* **Bohrschablonen (ENTSCHEIDEND):** Für alle kritischen Lochausrichtungen (z. B. Scharnier- und Riegellöcher an den Booms, Scharnierlöcher am H-Rahmen) ist es **UNERLÄSSLICH**, die entsprechenden Bohrschablonen aus dem Verzeichnis `../3d_print/drilling_jig/` in 3D zu drucken und zu verwenden. Dies stellt sicher, dass alle Klappkomponenten ausgerichtet sind und reibungslos funktionieren.
    * Verwenden Sie `hinge_drill_jig_17_5.step` (P17.5) für die Elementseite des Booms und die Gegenseite. Drehen Sie das Rohr um 90° und verwenden Sie je nach Rohrende `hinge_drill_jig_10.step` (P10) oder `hinge_drill_jig_13_5.step` (P13.5) gemäß der Tabelle. Alle Scharnier- und Riegelbohrungen am Boom haben Ø4,2mm.
    * Verwenden Sie am vertikalen Mast [mast_drill_jig_hinge_modular.step](../3d_print/drilling_jig/mast_drill_jig_hinge_modular.step) für das Scharnier und [mast_drill_jig_pin.step](../3d_print/drilling_jig/mast_drill_jig_pin.step) für den Sicherungsstift am anderen Ende.
    * [spreader_drill_jig_modular.step](../3d_print/drilling_jig/spreader_drill_jig_modular.step) — Eine Lehre für alle Verbinder- und Scharnierbohrungen der drei Traversenteile.
* Für die Bohrungen an den Rohrenden schieben Sie das Rohr bis zum Anschlag ein. Bohren Sie jede Rohrwand einzeln von außen. Entnehmen Sie die Bohrbuchse und drehen Sie das Rohr mit der Bohrlehre um 180°, um die gegenüberliegende Wand zu bohren.

**2. Professionelle (CNC) Bearbeitung**
* Die bereitgestellten `.step`-Dateien sind **CAM-fähig**.
* Sie können diese Dateien direkt an einen Bearbeitungsservice (z. B. zum Laserschneiden oder CNC-Fräsen) senden, um sie professionell und präzise fertigen zu lassen.

---

### Stückliste (BOM) & Bearbeitungsdetails

Die Stückzahlen der Module 1, 3, 4 und 5 gelten für vier Yagis. Für acht verdoppeln. Bei Modul 2 die Spalte für die Erweiterung verwenden.

#### Modul 1: Yagi-Antennenbäume (Insgesamt 4 Baugruppen)
Diese Komponenten werden zu vier einzelnen, dreiteiligen, faltbaren 14-Element-Yagis zusammengebaut.

| Bauteildatei (STEP)     | Material               | Menge (pro Array) | Beschreibung & Bearbeitungshinweise                                                                                                                                                                                                                                                                                            |
|:------------------------|:-----------------------|:------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `yagi_boom_front.step`  | 20x20x1mm Vierkantrohr | 4                 | **Vorderer Boom-Abschnitt.** <br> • **Elementlöcher:** D9–D12 (151,5 / 442,5 / 724,5 / 957,5 mm) <br> • **Scharnier-/Riegellöcher:** Eng beieinanderliegende Bohrungen am Gelenkende für Klappscharniere und Riegel. <br> • **Bohrschablone:** Am hinteren Ende erst P17.5, dann P13.5. |
| `yagi_boom_middle.step` | 20x20x1mm Vierkantrohr | 4                 | **Mittlerer Boom-Abschnitt.** <br> • **Elementlöcher:** D6–D8 (189,5 / 474,5 / 761,5 mm) <br> • **Scharnier-/Riegellöcher:** Dichte Lochgruppen an den Enden für Klappscharniere und Riegel. <br> • **Bohrschablone:** Am hinteren Ende erst P17.5, dann P13.5. Am vorderen Ende erst P17.5, dann P10. |
| `yagi_boom_rear.step`   | 20x20x1mm Vierkantrohr | 4                 | **Hinterer Boom-Abschnitt.** <br> • **Elementlöcher:** Refl, DE, D1–D5 (40 / 144,5 / 193 / 286 / 468 / 681 / 928 mm) <br> • **Scharnier-/Riegellöcher:** Eng beieinanderliegende Bohrungen am Gelenkende für Klappscharniere und Riegel. <br> • **Bohrschablone:** Am vorderen Ende erst P17.5, dann P10. |

**Elementbohrungen am Boom**

Messen Sie die Lochmitten in der Tabelle vom **hinteren Ende des jeweiligen Rohrabschnitts** aus in Richtung D12. Das hintere Ende zeigt zum Reflektor. Reißen Sie jede Position mit einem Winkel quer auf der Seitenfläche an. Bohren Sie das erste Lochpaar zur Probe in ein Reststück. Prüfen Sie, ob die Buchsen beim Wenden fest sitzen und der Stift Ø3,2mm durch beide Bohrungen gleitet. Bohren Sie alle Ø3,3mm-Löcher eines Abschnitts, bevor Sie die Lehre wechseln.

1. **Elementseite und Gegenseite** Verschieben Sie [boom_element_drill_jig_3_3.step](../3d_print/drilling_jig/boom_element_drill_jig_3_3.step), bis der Anriss durch die obere und untere Spitze des rautenförmigen Fensters verläuft. Ziehen Sie beide Schrauben abwechselnd an und prüfen Sie den Anriss. Spannen Sie die Lehre fest und bohren Sie mit Ø3,3mm von außen durch eine Rohrwand. Lassen Sie das Rohr in der Lehre eingespannt. Drehen Sie beides um 180°, spannen Sie die Lehre erneut fest und bohren Sie durch die zweite Buchse.
2. **Seitenflächen** Entgraten Sie die Bohrungen und drehen Sie das Rohr um 90°. Setzen Sie [boom_element_drill_jig_6.step](../3d_print/drilling_jig/boom_element_drill_jig_6.step) an. Schieben Sie den Stift Ø3,2mm durch beide seitlichen Öffnungen der Lehre und die beiden Ø3,3mm-Bohrungen im Rohr. Ziehen Sie die Schrauben an und **entfernen Sie den Stift**. Bohren Sie die beiden Ø6mm-Löcher wie oben einzeln von außen.

---
#### Modul 2

##### Teilbarer H-Rahmen für vier oder acht Yagis

[Hstack.step](../assembly/Hstack.step) · [Hstack_8.step](../assembly/Hstack_8.step) · [Bohrlehre einrichten](../3d_print/drilling_jig/README.md#teilbare-traverse) · [Ursprünglicher 1450-mm-Rahmen mit Bohrlehren](../../instruction/legacy-h-frame/README_de.md)

Zuerst die beiden inneren Spalten bauen. Für zwei weitere Spalten bleiben Mittelstück und Innenstücke erhalten. Die 1016 mm langen Innen- und Außenstücke haben unterschiedliche Bohrbilder. Vor dem Bohren jeweils das äußere Ende kennzeichnen.

| Bauteil | Vierkantrohr × Länge (mm) | Für vier | Zusätzlich für acht | Bohrlehre |
|---|---|---|---|---|
| [Mittelstück](./stacking_horizontal_spreader_center.step) | 30×30×1 × 188 | 1 | 0 | [Traverse](../3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [Innenstück](./stacking_horizontal_spreader_inner.step) | 30×30×1 × 1016 | 2 | 0 | [Traverse](../3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [Außenstück](./stacking_horizontal_spreader_outer.step) | 30×30×1 × 1016 | 0 | 2 | [Traverse](../3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [Mast](./stacking_vertical_mast_modular.step) | 25×25×1 × 650 | 4 | 4 | [Scharnier](../3d_print/drilling_jig/mast_drill_jig_hinge_modular.step) · [Knopf](../3d_print/drilling_jig/mast_drill_jig_pin.step) |

**Vor dem Zuschnitt eine Verbindung erproben.** Zwei Reststücke mit Verbinder und M8×40-Klemmhebel montieren. Die Zeichnung setzt 100 mm Verbinderlänge, 78 mm Lochabstand und je 33 mm vom Loch zum Rohrende voraus. Bei 12 mm Spalt beträgt die Einstecktiefe 44 mm je Seite. Bei nur 43 mm ergibt sich ein Spalt von 14 mm. Dann vor dem Einsatz des 33-mm-Anschlags Lochabstände, Rohrlängen und Spaltenabstand neu prüfen.

**Vorder- und Rückseite, Ø5,2 mm.** Am Mittelstück und an beiden Innenstücken jeweils 33 mm von beiden Enden auf der Mittellinie bohren. Bei den Außenstücken nur am inneren Ende bohren. Die Löcher der Innenstücke dienen zum Ausrichten und bleiben frei von Nieten.

**Ober- und Unterseite, Ø5,2 mm.** Vom äußeren Rohrende zur Mitte messen. Lochpaare symmetrisch zur Mittellinie setzen. Die fünf Bohrungen auf der Gegenseite wiederholen. Das Mittelstück hat keine Scharnierbohrungen.

| Rohr | Lochpaar ±7 mm | Mittelloch | Lochpaar ±10,5 mm |
|---|---|---|---|
| Innenstück | 403 mm | 419,5 mm | 455 mm |
| Außenstück | 16 mm | 32,5 mm | 68 mm |

An beiden Enden jedes 25-mm-Masts dasselbe Paar gegenüberliegender Flächen bearbeiten. Am Scharnierende zwei Bohrungen Ø5,2 mm im Abstand von 8 mm zur Stirnfläche und je 7 mm beidseits der Mittellinie setzen. Die dritte Bohrung Ø5,2 mm liegt mittig bei **29 mm**. Am anderen Ende mittig bei 13 mm für den Federknopf mit Ø6 mm bohren.

---

#### Modul 3: Schnittstellen- & Adapterteile
Dieses Teil dient als Distanzstück oder Hülse, um einen festen Sitz zwischen den Booms und den Montageverbindern zu gewährleisten.

| Bauteildatei (STEP) | Material                 | Menge (pro Array) | Beschreibung & Bearbeitungshinweise                                                                                                                                                                                                                                                            |
|:--------------------|:-------------------------|:------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [boom_sleeve.step](./boom_sleeve.step) | 25×25×2.5 mm | 8 | Die Datei zeigt eine Schale. Vier 25 mm lange Stücke längs teilen. U-Profil und Bohrung Ø5,2 mm nach Modell fertigen. Zwei Schalen je T-Verbinder. Für acht Yagis acht weitere Schalen anfertigen. Von jeder Seite einen Blindniet M5×8 durch Platte, Halbschale und die anliegende Boomwand setzen. [Bohren und Vernieten](../../instruction/README_de.md#schritt-62-yagis-am-h-rahmen-montieren) |

---
#### Modul 4 — Dipolhälften (4 Paare)

| Bauteildatei (STEP) | Material | Menge (pro Array) | Beschreibung & Bearbeitungshinweise |
|:---|:---|:---|:---|
| [driven_element_arm.step](./driven_element_arm.step) | Rundrohr Ø10mm, Wandstärke 1mm | 8 | **Fertige Dipolhälfte.** An beiden Enden Übermaß lassen, das Rohr mit einem Biegeradius von 20mm an der Rohrachse um 7,58° zum Reflektor biegen und dann beide Enden ablängen. In jede Rohrwand 4,95mm von der inneren Stirnfläche entfernt ein Loch Ø3,3mm bohren. Die gemeinsame Bohrungsachse liegt in der Biegeebene. |

Beim Biegen von Hand genügt für alle acht Dipolhälften ein Satz aus [verstellbarem Anschlag und Biegelehre](../3d_print/tube_bender_stop/README.md#deutsche-german). Den Anschlag mit einem Probestück derselben Charge einstellen. Nach dem Rückfedern den Biegewinkel von 7,58° prüfen und beide Schnittstellen durch die Schlitze der Lehre markieren.

Dipolhälfte und Speisebox haben denselben Koordinatenursprung. Die positive Y-Achse zeigt in Richtung D12. Beide Dipolenden sind zum Reflektor (−Y) hin gebogen. Für die zweite Hälfte eine Kopie um 180° um die Y-Achse durch den Speisepunkt drehen. Die Sechskantzapfen an `feed_box_isolator` messen 8,10mm über Eck. Bei 8mm Rohrinnendurchmesser beträgt das radiale Übermaß an jeder Ecke 0,05mm.

---
#### Modul 5 — Reflektor und Direktoren

Jede Yagi hat einen Reflektor und zwölf Direktoren. Aus Aluminiumrohr mit 8mm Außendurchmesser, 1mm Wandstärke und 6mm Innendurchmesser je vier Stück pro Länge zuschneiden. An der [Bohrlehre für Parasitärelemente](../3d_print/drilling_jig/README.md#2-bohrlehre-für-parasitärelemente) die passende Stufe wählen, das Rohr leicht anlegen und festspannen. Den Ø3,3mm-Bohrer durch die einzige Buchse führen und beide Rohrwände von derselben Seite in einem Arbeitsgang durchbohren. Beim ersten Rohr jeder Stufe den gleichen Abstand der Bohrungsmitte zu beiden Enden prüfen.

| Bauteildatei (STEP) | Element | Zuschnittlänge (mm) | Abstand vom Rohrende zur Bohrungsmitte (mm) | Menge (pro Array) |
|:---|:---|---:|---:|---:|
| [reflector.step](./reflector.step) | Refl | 330,7 | 165,35 | 4 |
| [director_01.step](./director_01.step) | D1 | 311,7 | 155,85 | 4 |
| [director_02.step](./director_02.step) | D2 | 306,7 | 153,35 | 4 |
| [director_03.step](./director_03.step) | D3 | 294,7 | 147,35 | 4 |
| [director_04.step](./director_04.step) | D4 | 288,7 | 144,35 | 4 |
| [director_05.step](./director_05.step) | D5 | 284,7 | 142,35 | 4 |
| [director_06.step](./director_06.step) | D6 | 281,7 | 140,85 | 4 |
| [director_07.step](./director_07.step) | D7 | 277,2 | 138,6 | 4 |
| [director_08.step](./director_08.step) | D8 | 273,7 | 136,85 | 4 |
| [director_09.step](./director_09.step) | D9 | 270,7 | 135,35 | 4 |
| [director_10.step](./director_10.step) | D10 | 268,7 | 134,35 | 4 |
| [director_11.step](./director_11.step) | D11 | 266,7 | 133,35 | 4 |
| [director_12.step](./director_12.step) | D12 | 258,7 | 129,35 | 4 |

Die Modelle verwenden das Koordinatensystem des Booms. Die Rohre verlaufen parallel zur X-Achse. Ihre Achsen liegen 19mm über der Boomachse. Zwischen Rohrunterkante und Boomoberseite bleiben 5mm Abstand.

---
---

## 日本語 (Japanese)

### 概要
このディレクトリには、折りたたみ式八木ブームとHフレームに使う6063アルミ合金角パイプと、加工済みの給電素子のアーム、反射器、導波器のSTEPモデルが入っています。

すべての部品は、指定された長さに正確に切断し、穴あけ加工する必要があります。提供される `.step` ファイルは寸法が正確であり、手動 (DIY) での製造と、専門的なCAM（キャム）加工の両方に使用できます。

### 一般的な製造推奨事項

これらの部品を製造するには、主に2つの方法があります。

**1. 手動 (DIY) 加工**
* 部品は手鋸で長さに切断し、ハンドドリルやボール盤で穴をあけることができます。
* **穴あけ治具 (重要):** すべての重要な穴の位置合わせ（例: ブームのヒンジやラッチの穴、Hフレームのヒンジ穴）には、`../3d_print/drilling_jig/` ディレクトリにある対応する穴あけ治具を3Dプリントして**必ず使用**してください。これにより、すべての折りたたみコンポーネントが正しく位置合わせされ、スムーズに動作することが保証されます。
    * 八木ブームのヒンジ穴とラッチ穴はすべてØ4.2mmです。エレメント取付面とその反対面には `hinge_drill_jig_17_5.step` (P17.5) を使用します。角パイプを90°回し、側面には下表に従って `hinge_drill_jig_10.step` (P10) または `hinge_drill_jig_13_5.step` (P13.5) を使用します。
    * 垂直マストのヒンジ側には [mast_drill_jig_hinge_modular.step](../3d_print/drilling_jig/mast_drill_jig_hinge_modular.step)、ピン側には [mast_drill_jig_pin.step](../3d_print/drilling_jig/mast_drill_jig_pin.step) を使用します。
    * [spreader_drill_jig_modular.step](../3d_print/drilling_jig/spreader_drill_jig_modular.step) — 中央管、内側管、外側管の継手穴とヒンジ穴を1組の治具で加工します。
* 端部の穴を加工するときは、角パイプの切断面を治具の突き当てに合わせます。外側から片側の管壁だけに穴を開け、ブッシュを抜いてから治具ごと180°回し、反対側も外側から加工します。

**2. 専門業者 (CNC) 加工**
* 提供されている `.step` ファイルは**CAM対応**です。
* これらのファイルを（レーザーカットやCNCフライス加工などの）機械加工サービスに直接送信して、専門的かつ高精度に製造してもらうことができます。

---

### 部品表 (BOM) と加工詳細

モジュール1、3、4、5は八木4基分です。8基なら数量を倍にします。モジュール2のフレームは追加分の列を参照します。

#### モジュール 1: 八木アンテナブーム (Yagi Booms) (合計 4 セット)
これらのコンポーネントは、4本（それぞれ3セクションで構成される）の折りたたみ式14エレメント八木アンテナを組み立てるために使用されます。

| パーツファイル (STEP)          | 材質             | アレイあたりの数量 | 説明と加工ノート                                                                                                                                                                                        |
|:------------------------|:---------------|:----------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `yagi_boom_front.step`  | 20x20x1mm 角パイプ | 4         | **ブーム - フロントセクション。** <br> • **エレメント用の穴:** D9–D12 (151.5、442.5、724.5、957.5 mm) <br> • **ヒンジ/ラッチ用の穴:** 接合端に集中している穴は、折りたたみヒンジとラッチ用。 <br> • **治具:** 後端は P17.5、次に P13.5。 |
| `yagi_boom_middle.step` | 20x20x1mm 角パイプ | 4         | **ブーム - ミドルセクション。** <br> • **エレメント用の穴:** D6–D8 (189.5、474.5、761.5 mm) <br> • **ヒンジ/ラッチ用の穴:** 両端に集中している穴は、折りたたみヒンジとラッチ用。 <br> • **治具:** 後端は P17.5、次に P13.5。前端は P17.5、次に P10。 |
| `yagi_boom_rear.step`   | 20x20x1mm 角パイプ | 4         | **ブーム - リアセクション。** <br> • **エレメント用の穴:** Refl、DE、D1–D5 (40、144.5、193、286、468、681、928 mm) <br> • **ヒンジ/ラッチ用の穴:** 接合端に集中している穴は、折りたたみヒンジとラッチ用。 <br> • **治具:** 前端は P17.5、次に P10。 |

**ブームのエレメント取付穴**

表の寸法は、**各パイプの後端面**から穴の中心までの距離です。反射器側を後端とし、D12 に向かって測ります。差し金を使い、各位置でパイプの側面に長手方向と直角にけがき線を引きます。同じ角パイプの端材で試し、裏返してもブッシュが抜けず、Ø3.2mm のピンが両方の穴に滑らかに通ることを確認します。各パイプの Ø3.3mm 穴をすべて加工してから治具を替えます。

1. **エレメント取付面とその反対面**　[boom_element_drill_jig_3_3.step](../3d_print/drilling_jig/boom_element_drill_jig_3_3.step) をパイプに沿って動かし、ひし形の窓の上下の頂点をけがき線に合わせます。2本のボルトを交互に締め、位置を再確認します。治具を固定し、Ø3.3mm のドリルで外側から片側の管壁だけに穴を開けます。ボルトを締めたままパイプを治具ごと180°回し、再度固定して反対側のブッシュからもう一方の管壁を加工します。
2. **両側面**　バリを取り、パイプを90°回して [boom_element_drill_jig_6.step](../3d_print/drilling_jig/boom_element_drill_jig_6.step) に替えます。治具両側の開口部と加工済みの2か所の Ø3.3mm 穴に Ø3.2mm の位置決めピンを通します。ボルトを締め、**ピンを抜いてから**、同じ手順で左右の Ø6mm 穴をそれぞれ外側から加工します。

---
#### モジュール 2

##### 分割式Hフレーム（4基・8基）

[Hstack.step](../assembly/Hstack.step) · [Hstack_8.step](../assembly/Hstack_8.step) · [治具の使い方](../3d_print/drilling_jig/README.md#分割式水平スプレッダー) · [1450 mm一体型と専用治具](../../instruction/legacy-h-frame/README_ja.md)

中央の2列を先に組みます。8基に拡張するときは中央管と両側の内側管をそのまま使います。内側管と外側管は同じ1016 mmでも穴位置が異なります。穴あけの前に外向きの端を決めて印を付けます。

| 部品 | 角パイプ × 長さ（mm） | 4基分 | 8基への追加分 | 穴あけ治具 |
|---|---|---|---|---|
| [中央管](./stacking_horizontal_spreader_center.step) | 30×30×1 × 188 | 1 | 0 | [水平管](../3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [内側管](./stacking_horizontal_spreader_inner.step) | 30×30×1 × 1016 | 2 | 0 | [水平管](../3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [外側管](./stacking_horizontal_spreader_outer.step) | 30×30×1 × 1016 | 0 | 2 | [水平管](../3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [マスト](./stacking_vertical_mast_modular.step) | 25×25×1 × 650 | 4 | 4 | [ヒンジ](../3d_print/drilling_jig/mast_drill_jig_hinge_modular.step) · [ボタン](../3d_print/drilling_jig/mast_drill_jig_pin.step) |

**切断前に継手を仮組みします。** 端材2本と実際の継手、M8×40の位置調整式レバーを組み合わせます。図面は継手長100 mm、側面の穴間隔78 mm、各管端から穴中心まで33 mmで、管端の隙間は12 mm、片側の差し込み量は44 mmです。片側43 mmまでしか入らないと隙間は14 mmになります。この場合は33 mmのストッパーを使う前に穴間隔、管長、列間隔を再確認します。

**前面と背面の継手穴はØ5.2 mm。** 中央管と内側管は両端、外側管は中央に向く端だけ、端面から33 mmの中心線上に開けます。内側管の両端の穴は位置合わせ用です。リベットは打ちません。

**上下面のヒンジ穴はØ5.2 mm。** 外側の端面から中央に向かって測ります。2穴は中心線から左右に等距離です。反対側にも同じ5穴を開けます。中央管にヒンジ穴はありません。

| 管 | 2穴、左右7 mm | 中央穴 | 2穴、左右10.5 mm |
|---|---|---|---|
| 内側管 | 403 mm | 419.5 mm | 455 mm |
| 外側管 | 16 mm | 32.5 mm | 68 mm |

25 mm角のマストは両端とも同じ一対の対向面に加工します。ヒンジ側は端面から8 mm、中心線の左右7 mmに各1穴、端面から**29 mm**の中心線上に1穴、いずれもØ5.2 mmです。反対側は端面から13 mmの中心線上にØ6 mmのボタン穴を開けます。

---

#### モジュール 3: インターフェースとアダプター部品
この部品は、ブームと取り付けコネクタ間の確実な固定を保証するためのシム（詰め物）またはスリーブとして機能します。

| パーツファイル (STEP)     | 材質               | アレイあたりの数量 | 説明と加工ノート                                                                                                                                                                   |
|:-------------------|:-----------------|:----------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [boom_sleeve.step](./boom_sleeve.step) | 25×25×2.5 mm | 8 | 図面は片側1枚分です。長さ25 mmの角パイプ4個を縦に二分し、図面のU形に仕上げØ5.2 mmの穴を開けます。T字継手1個に2枚使います。8基にはさらに8枚追加します。 左右からM5×8ブラインドリベットを各1本、側板、半割スリーブ、同じ側のブームの管壁に通します。[穴あけとリベット留め](../../instruction/README_ja.md#ステップ-62-八木アンテナをhフレームに取り付ける) |

---
#### モジュール 4　給電素子のアーム（4組）

| パーツファイル (STEP) | 材質 | アレイあたりの数量 | 説明と加工ノート |
|:---|:---|:---|:---|
| [driven_element_arm.step](./driven_element_arm.step) | 外径10mm、肉厚1mmの丸パイプ | 8 | **アームの完成形。** 両端に余長を残し、パイプ中心線の曲げ半径を20mmとして反射器側に7.58°曲げてから、両端を切りそろえます。内端面から4.95mmの位置で両側の管壁にそれぞれ Ø3.3mm の穴を開けます。2つの穴の共通軸は曲げ平面内にあります。 |

手動で曲げる場合は、8本のアームに同じ[調整式ストッパーと曲げ角度ゲージ](../3d_print/tube_bender_stop/README.md#日本語-japanese)を使えます。同じロットの端材で試し曲げをしてストッパーを調整します。スプリングバック後の角度が7.58°になっていることをゲージで確認し、2本のけがき溝から切断位置に印を付けます。

アームと給電ボックスの原点は共通です。Y軸の正方向がD12側で、両アームの先端は反射器側（−Y）に曲がります。アームを複製し、給電中心を通る Y 軸の周りに180°回転させると反対側のアームになります。パイプの内径は8mm、`feed_box_isolator` 両端の六角部の対角寸法は8.10mmで、各角の半径方向の締め代は0.05mmです。

---
#### モジュール 5 反射器と導波器

八木アンテナ1基に反射器1本と導波器12本を使います。外径8mm、肉厚1mm、内径6mmのアルミパイプを下表の長さに各4本ずつ切ります。[無給電素子用ドリルジグ](../3d_print/drilling_jig/README.md#2-無給電素子用ドリルジグ)で素子番号に合う段を選び、端面をストッパーに軽く当てて固定します。Ø3.3mm のドリル刃を1個のブッシュに通し、同じ側から一度に両側の管壁を貫通させます。各段の1本目で穴の中心から両端までの距離が等しいことを確認します。

| 部品ファイル (STEP) | 素子 | 切断全長 (mm) | 端面から穴の中心まで (mm) | アレイ全体の数量 |
|:---|:---|---:|---:|---:|
| [reflector.step](./reflector.step) | Refl | 330.7 | 165.35 | 4 |
| [director_01.step](./director_01.step) | D1 | 311.7 | 155.85 | 4 |
| [director_02.step](./director_02.step) | D2 | 306.7 | 153.35 | 4 |
| [director_03.step](./director_03.step) | D3 | 294.7 | 147.35 | 4 |
| [director_04.step](./director_04.step) | D4 | 288.7 | 144.35 | 4 |
| [director_05.step](./director_05.step) | D5 | 284.7 | 142.35 | 4 |
| [director_06.step](./director_06.step) | D6 | 281.7 | 140.85 | 4 |
| [director_07.step](./director_07.step) | D7 | 277.2 | 138.6 | 4 |
| [director_08.step](./director_08.step) | D8 | 273.7 | 136.85 | 4 |
| [director_09.step](./director_09.step) | D9 | 270.7 | 135.35 | 4 |
| [director_10.step](./director_10.step) | D10 | 268.7 | 134.35 | 4 |
| [director_11.step](./director_11.step) | D11 | 266.7 | 133.35 | 4 |
| [director_12.step](./director_12.step) | D12 | 258.7 | 129.35 | 4 |

各素子のモデルはブームと同じ座標系を使っています。パイプはX軸に平行で、中心軸はブームの中心軸より19mm上にあります。パイプ下面とブーム上面の間隔は5mmです。
