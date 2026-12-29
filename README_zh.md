# 便携式 432MHz (70cm) EME 八木天线阵列

**便携式 432 MHz EME 八木阵列。默认使用分段式 H 型架，先装中间四根八木，再向两侧扩至八根。**

---

[English](/README.md) | [Deutsch](/README_de.md) | [日本語](/README_ja.md)

[图解装配](./instruction/README_zh.md) · [四阵列 STEP](./CAD/assembly/Hstack.step) · [八阵列 STEP](./CAD/assembly/Hstack_8.step) · [钻孔夹具](./CAD/3d_print/drilling_jig/README.md#分段式水平梁) · [防脱式中央夹具](./CAD/3d_print/power_divider_mount/CAPTIVE.md#中文-chinese) · [1450 mm 整梁版及配套钻模](./instruction/legacy-h-frame/README_zh.md)

## 项目简介

本项目是一个用于 432MHz (70cm) 波段的 EME (月面反射) 天线阵列的开源设计方案。

本设计的初衷源于一个个人需求：由于家中楼顶不允许安装固定架设的天线，我所有的业余无线电操作都必须在户外进行，因此所有设备都必须围绕便携化 (portable) 进行设计。本天线系统便是为此类必须到野外架台的爱好者提供的解决方案。

传统的 EME 天线阵列通常非常庞大且为固定架设，但本设计的重点不同：它旨在满足 EME 通联最低增益需求的前提下，优先实现**便携性、轻量化以及单人快速操作**。

![分段式 H 型架中间两列的四根十四单元八木](./images/h_frame/array-4.png)

## 原四阵列的野外使用记录

2025 年 VK9QO 圣诞岛远征使用了原四阵列，连同渔具包的收纳重量在 10 kg 以内。该记录只对应当时的配置。分段式 H 型架及八阵列扩展后的整套重量与承载能力尚未实测。

## 主要特点

* **分段收纳**　内段和外段管长均为 1016 mm，各自的一对立杆可折回。中央夹具、快装板和两副对接夹留在 188 mm 短管上。
* **免工具装拆：** 野外**部署和拆卸**完全徒手进行，不需要任何螺丝刀或扳手。
* **快速部署与撤离：** 以快速拆装为核心设计。这是通过以下方式实现的：
    * 尽量减少零散部件。
    * 使大部分部件在收纳时保持连接为一个整体。
    * 部署和撤离时，仅需简单的“展开锁定”和“解锁折叠”操作。

## 设计理念：易于制作与低成本

本设计的初衷是让所有人都能简单地制造出该天线系统。因此，在设计上尽量避免了复杂的机加工（如CNC）以降低制作门槛。

读者只需要拥有最基础的工具即可完成天线的制作：
* 手枪钻
* 手锯
* 中央夹具用 1/4″-20 UNC 盲孔丝锥及 8 mm 薄壁套筒
* 手动拉铆枪
* 适用于 Ø10mm 铝管的弯管器和切管器，可配合[弯管器限位器和激励振子弯曲检具](./CAD/3d_print/tube_bender_stop/README.md#中文-chinese)使用
* 3D 打印机 (所有必需的 `.step` 文件均位于 [`/CAD/3d_print`](/CAD/3d_print) 目录下)

**关于3D打印机的说明：** 我们明白并不是所有人都拥有3D打印机，但：
1.  在家拥有一台3D打印机的门槛，显而易见地低于拥有一台CNC机床。
2.  即便没有3D打印机，寻找3D打印服务商代为打印的成本，也远低于CNC加工的成本。

## 3D 打印指南

所有 3D 打印零件均位于 `/CAD/3d_print` 目录中。

### 通用打印建议
本项目中大多数 3D 打印件作为结构件，承受中等强度的应力。为确保强度和耐用性，建议使用以下通用设置：

* **材料:** PETG (或 ABS/ASA，以获得更好的耐候性/抗紫外线能力)
* **层高:** 0.2mm
* **壁厚:** 4 层
* **填充密度:** 25% (或更高)
* **填充图案:** 交叉层叠 (Cross Hatch) / 陀螺仪 (Gyroid) / 或其他高强度填充

### **重要提示**
振子安装扣请参阅 [read_before_printing.md](./CAD/3d_print/element_mount/read_before_printing.md#中文-chinese)。其余零件的打印说明位于各自目录的 `README.md` 中。

打印前，请在相应的说明中核对以下各项。
* 打印方向 (Orientation)
* 支撑设置 (例如：哪些区域必须有支撑，哪些区域绝对不能有支撑)
* 特定零件所需的额外硬件 (例如：热熔铜螺母)

如果不遵循这些特定零件的打印说明，可能导致零件无法正确安装或无法正常工作。

## 铝管加工指南

`/CAD/aluminum_pipe` 目录收录了折叠式八木主梁、H 型框架和各振子的 6063 铝合金管材模型。

![两根内段插入中央对接夹，展开四根立杆](./images/h_frame/inner-frame.png)

[方管长度和孔位](./CAD/aluminum_pipe/README.md#分段式-h-型架四阵列八阵列) · [spreader_drill_jig_modular.step](./CAD/3d_print/drilling_jig/spreader_drill_jig_modular.step) · [mast_drill_jig_hinge_modular.step](./CAD/3d_print/drilling_jig/mast_drill_jig_hinge_modular.step) · [mast_drill_jig_pin.step](./CAD/3d_print/drilling_jig/mast_drill_jig_pin.step)

### 制造方法
* **1. 手动 (DIY) 加工:** 您可以手动切割和钻孔。使用此方法时，**必须** 3D 打印并使用位于 `/CAD/3d_print/drilling_jig/` 中的钻孔夹具，以确保所有铰链和锁扣孔都能精确对齐。
* **2. 专业 (CNC) 加工:** 所提供的 `.step` 文件均符合 CAM 标准，可直接发送给机械加工服务商进行激光切割或 CNC 铣削。

### **重要提示**
**一份详细的、多语言的 `README.md` 文件（包含完整的零件清单、切割尺寸和钻孔位置）位于 [`/CAD/aluminum_pipe/`](/CAD/aluminum_pipe/) 目录中。**

在切割或钻孔任何金属材料之前，您**必须**阅读此文件。它包含了八木主梁和 H 型框架组件所有必要的规格信息。

## 装配指南

装配指南从打印钻孔夹具和加工铝管开始，依次介绍激励振子弯制、馈电盒接线、主梁折叠机构、振子安装、H 型框架总装和相位线连接。

**请参考详细的装配指南:**
**[`/instruction/README.md`](/instruction/README.md)** (英文) |
**[`/instruction/README_zh.md`](/instruction/README_zh.md)** (中文) |
**[`/instruction/README_de.md`](/instruction/README_de.md)** (德文) |
**[`/instruction/README_ja.md`](/instruction/README_ja.md)** (日文)

建议先试装一根八木，核对折叠接头和振子位置，再制作其余三根。四个馈电盒按步骤 5.1 制作，正装和倒装各两个。

## 技术规格

* **工作波段：** 432 MHz (70cm)
* **阵列配置**　2 列 × 2 排，每根八木 14 单元。机械结构可扩至 4 列 × 2 排。
* **极化方式：** 水平极化。
* **主梁中心距**　相邻两列 1415 mm，上下两排 1506 mm。馈电图和阵列仿真数据适用于四阵列。

### 理论性能 (模拟数据)

**单根 14 单元八木:**
* **增益:** 16.38 dBi
* **前后比 (F/B):** 33.02 dB
* **水平主瓣3dB宽度:** 30.8°
* **垂直主瓣3dB宽度:** 29.2°

**2x2 阵列:**
* **增益:** 22.32 dBi
* **前后比 (F/B):** 33.29 dB
* **水平主瓣3dB宽度:** 14°
* **垂直主瓣3dB宽度:** 13.2°
* **天线温度 ($T_{ant}$):** 74.3 K
* **G/T 值:** 3.6 dB
> *性能数据 ($T_{ant}$, G/T) 是基于天空温度 ($T_{sky}$) 27 K 和地面温度 ($T_{earth}$) 1800 K 计算得出。*

## 安装系统 (三脚架)

[防脱式中央夹具](./CAD/3d_print/power_divider_mount/CAPTIVE.md#中文-chinese) · [divider_mount_captive.step](./CAD/3d_print/power_divider_mount/divider_mount_captive.step) · [captive_fit.step](./CAD/3d_print/power_divider_mount/captive_fit.step)

先将防脱式夹具装在 188 mm 中央短管上，挡块朝 D12，再铆两端的对接夹。上、下夹体由四颗 M5×50 手拧螺丝连接，四角各有一只压簧和一颗防脱螺母。用一颗 1/4″-20 UNC 螺丝穿过长槽快装板，拧入下夹体。核对螺纹旋入深度，将快装板锁在云台上。

![一颗螺丝固定快装板，两副对接夹铆在中央短管上](./images/h_frame/tripod-plate.png)

快装板水平时，八木主梁向 D12 端上仰 45°。先在低处托稳并调平衡，检查俯仰全行程中主梁尾端的离地间隙。分段式 H 型架与夹具的承载能力尚未实测。升高前应按实际载荷核对架体、快装板、云台和支架。

## 设计详情

### 分段式 H 型架

四阵列横梁由中央短管和两根内段组成，全长 2244 mm。每副对接夹只铆住一端。扩展时在两侧各接一根带对接夹的 1016 mm 外段，总长 4300 mm。每只 90° 折叠铰链在横梁上铆五颗，在立杆上铆三颗。八阵列部分说明机械装配和八路同相要求。

![八阵列总图，绿色为外加的两列](./images/h_frame/array-8.png)

[四阵列总装](./instruction/README_zh.md#步骤-61-组装四阵列-h-型架) · [四路馈电](./instruction/README_zh.md#步骤-63-四阵列馈电) · [扩至八阵列](./instruction/README_zh.md#步骤-64-扩至八阵列) · [收纳](./instruction/README_zh.md#步骤-65-拆卸和收纳)

*H形折叠框架的最初想法来自于 **BI1QGX**。*

### 改进型14单元八木

14 单元八木的基本设计基于 **[DG7YBN 设计的 GTV 70-14m](https://dg7ybn.de/432MHz/GTV70_14.htm)** 型号天线。

#### 电气设计与主梁修正

八木的电气设计采用了DG7YBN提供的数据，并通过增加主梁修正系数 (Boom Correction, BC) 对导电的铝方管主梁的影响进行修正。

本设计主梁采用 20x20x1mm 的铝方管，振子底端距离主梁表面 5mm。下表列出了原始的 NEC 自由空间长度 (FL NEC)、修正后的主梁长度 (BC) 以及用于制作的最终振子半长 (Half L)。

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

关于主梁修正系数相关的知识，请参阅 [DG7YBN的说明网页](https://dg7ybn.de/BC_numbers/BC.htm)。

#### 机械结构优化

除电气设计外，本项目还对原始设计进行了重大的*机械结构*修改，以优化其便携性和快速组装能力。这些优化包括：
* [主梁两处铰链和双簧搭扣的装配顺序](./instruction/README_zh.md#步骤-52八木主梁装配铰链与锁扣)。
* [馈电盒穿线与压接顺序](./instruction/README_zh.md#馈电盒接线)。先接 N 型座，另一端穿完外壳和磁管再压接。
* 一套专门的振子安装系统 (见下文)。

#### 振子安装扣 (The `element_mount` 零件)

本项目的一个关键设计是用于固定所有无源振子（反射器和引向器）的3D打印安装扣 (`element_mount.step`)。

![螺栓穿过振子、振子扣和主梁，下方装蝶形螺母](./images/h_frame/element-mount.png)

* **双槽设计:** 该零件具有两个圆弧槽。一个槽用于在“工作状态”时将振子固定在垂直于主梁的位置。另一个近乎垂直的槽用于在“收纳状态”时固定折叠后的振子。
* **折叠收纳**　收纳槽与主梁略成夹角（`parking_angle`）。[试折单根八木](./instruction/README_zh.md#收纳单根八木)时，检查反射器、D1 和 D2 是否碰到相邻振子、安装扣或螺栓头。
* **通用参数化设计:** 这个振子安装扣是一个通用的设计，适用于许多使用方管主梁和圆管振子的八木天线项目。它已经作为一个独立的 **参数化 OpenSCAD 项目** 发布。

关于此设计的完整详情、参数（用于适配您自己的主梁宽度、振子直径、收纳角度等）和 `.scad` 文件，请参见其独立的项目仓库：
**[https://github.com/XianmingFeng/yagi_element_mounting](https://github.com/XianmingFeng/yagi_element_mounting)**

## 物料清单 (BOM)

第一张表列出四根八木和四套 T 形接头的用料，扩到八阵列时再备一套。下方的 H 型架表单独列出共用件和增配数量。

主梁两处接缝均按 5 mm 装配时，表中两种定位端盖都选带 `_5mm` 的试配件。原规格一对合计 6.8 mm。

| 类别         | 零件                              | 数量 |
|:-----------|:--------------------------------|:---|
| 八木振子与馈电盒   | `element_mount` 3D 打印件          | 52 |
|            | 杯头内六角半牙塞打螺栓 M3x40               | 52 |
|            | 蝶形螺母 M3                         | 56 |
|            | `feed_box_front` 3D 打印件          | 4  |
|            | `feed_box_middle` 3D 打印件         | 4  |
|            | `feed_box_rear` 3D 打印件           | 4  |
|            | `feed_box_isolator` 3D 打印件       | 4  |
|            | 圆头内六角螺栓 M3x8                    | 8  |
|            | 杯头内六角螺栓 M3x40                   | 4  |
|            | 滚花铜螺母 M3x4x5                    | 40 |
|            | 杯头内六角螺栓 M3x24                   | 28 |
|            | RNB-1.25-4 铜环形端子（每盒 2 只） · [穿线与压接](./instruction/README_zh.md#馈电盒接线) | 8  |
|            | Ø8mm 铝管，壁厚 1mm（[反射器和引向器](CAD/aluminum_pipe/README.md#模块-5-反射器和引向器)）        | 52 |
|            | Ø10mm 铝管，壁厚 1mm（[激励振子半臂](CAD/aluminum_pipe/driven_element_arm.step)）         | 8  |
|            | SVY-50-3 同轴线（每盒一段）        | 4  |
|            | N 型法兰座、压接套管及防水 O 形圈（每盒 1 套） | 4  |
|            | [Fair-Rite 2631540002](https://fair-rite.com/product/round-cable-emi-suppression-cores-2631540002/) 穿心磁管（每盒 1 只） · [采购参考](https://item.taobao.com/item.htm?id=555062849668) | 4  |
|            | [防水硅胶（盒体拼缝、馈线孔和振子管根）](./instruction/README_zh.md#合盖后密封两道接缝和四个开口) | 适量 |
|            |                                 |    |
| 八木折叠机构     | 双弹簧扣锁 小号无锁孔                     | 8  |
|            | 锁扣勾 A320B-0-2                   | 8  |
|            | 铁鸡嘴铰链 20mm                      | 16 |
|            | 圆头抽芯拉铆钉 M4x5                    | 96 |
|            | [boom_hinge_cap_front](./CAD/3d_print/boom_hinge/README.md#中文-chinese) 3D 打印件 | 8  |
|            | [boom_hinge_cap_rear](./CAD/3d_print/boom_hinge/README.md#中文-chinese) 3D 打印件   | 8  |
| 主梁H形架快装拆机构 | 方管两通T字连接头 25x25                 | 4  |
|            | 蝶形螺栓 M6x30                      | 4  |
|            | 蝶形螺母 M6                         | 4  |
|            | V形弹簧 F5mm 单头空心 珠高8长37           | 4  |
|            | 圆头抽芯拉铆钉 M5x8                    | 8  |
|            | `boom_sleeve` 铝制半衬套           | 8  |

### 分段式 H 型架和中央夹具

| 零件 | 四阵列 | 扩至八阵列另加 | 八阵列合计 |
|---|---|---|---|
| [188 mm 中央短管](./CAD/aluminum_pipe/stacking_horizontal_spreader_center.step) · 30×30×1 mm | 1 | 0 | 1 |
| [1016 mm 内段](./CAD/aluminum_pipe/stacking_horizontal_spreader_inner.step) · 30×30×1 mm | 2 | 0 | 2 |
| [1016 mm 外段](./CAD/aluminum_pipe/stacking_horizontal_spreader_outer.step) · 30×30×1 mm | 0 | 2 | 2 |
| [650 mm 立杆](./CAD/aluminum_pipe/stacking_vertical_mast_modular.step) · 25×25×1 mm | 4 | 4 | 8 |
| 90° 折叠桌腿铰链，左 / 右 | 2 / 2 | 2 / 2 | 4 / 4 |
| M5×6 圆头抽芯铆钉，每只铰链 5 + 3 颗 | 32 | 32 | 64 |
| 30×30 mm 方管对接夹，两片为一副 | 2 | 2 | 4 |
| M8×40 外螺纹可调位手柄 | 2 | 2 | 4 |
| Ø5 mm 抽芯铆钉，每副对接夹固定端两颗 | 4 | 4 | 8 |
| [防脱式中央夹具，上下各一件为一副](./CAD/3d_print/power_divider_mount/divider_mount_captive.step) | 1 | 0 | 1 |
| M5×50 全牙滚花手拧螺丝 | 4 | 0 | 4 |
| M5 方螺母，DIN 557 | 4 | 0 | 4 |
| M5 尼龙圈自锁螺母，DIN 985 | 4 | 0 | 4 |
| WL10-20 圆线压簧 | 4 | 0 | 4 |
| 长槽快装板，配一颗 1/4″-20 UNC 螺丝 | 1 | 0 | 1 |

对接夹铆钉按实测叠厚选择夹持范围。四阵列馈电另备一只四路等分同相功分器和四根等电气长度相位线。固定功分器用两只包胶弹性管夹、两颗 M3×10 法兰头螺丝和两颗 M3 螺母，也可选绑带。 [功分器安装](./CAD/3d_print/power_divider_mount/README.md#中文-chinese) · [防脱式中央夹具](./CAD/3d_print/power_divider_mount/CAPTIVE.md#中文-chinese)

## 仓库内容

* **`/CAD`**: 包含所有 3D 模型文件。
    * **`/CAD/3d_print`** 包含 3D 打印零件的 `.step` 文件和各零件的打印说明。
    * **`/CAD/aluminum_pipe`**: 包含所有铝管/方管部件的 `.step` 文件。此目录现在也包含一份详细的 **`README.md`** 加工说明。详情请参见上方的 **“铝管加工指南”** 章节。
    * [/CAD/assembly](./CAD/assembly/README.md#中文-chinese)　四阵列、八阵列总装 STEP 文件及坐标基准。
* [/images/h_frame](./images/h_frame)　由三维模型绘制的装配图。
* **`/instruction`**: 包含详细的分步装配指南 (`README.md` 和各语言翻译版本)。
* **`LICENSE`**: 本项目的开源许可协议文件。
* **`README.md`**: 英文版 README。
* **`README_zh.md`**: 中文翻译版 (本文)。
* **`README_de.md`**: 德文翻译版。
* **`README_ja.md`**: 日文翻译版。

## 项目状态

* **已提供：**
    * 用于 3D 打印和铝管部件的 3D CAD 原始文件 (`.step`) 已上传至 `/CAD` 目录。
    * 详细的、针对特定零件的打印说明已添加至 `/CAD/3d_print` 的各个子目录中。
    * 详细的铝管加工说明已添加至 `/CAD/aluminum_pipe/` 目录中。
    * [装配指南](./instruction/README_zh.md) 已涵盖零件加工、单根八木装配、H 型架总装和相位线连接。
    * 电气设计数据 (振子长度和位置) 已包含在本 README 中。
    * 部分物料清单 (BOM) 已提供。
* **待补充：**
    * 完整的物料清单 (BOM) (例如：铝管、螺丝的具体规格)。
    * 天线模拟文件 (如 EZNEC/4nec2)。
    * 用于直接打印的 `.stl` 文件 (推荐)。

## 致谢

* **DG7YBN** 感谢其 [GTV 70-14m](https://dg7ybn.de/432MHz/GTV70_14.htm) 天线的基础设计和 [主梁修正 (BC) 方法](https://dg7ybn.de/BC_numbers/BC.htm)。
* **BI1QGX** 感谢其 H 形架折叠概念的启发。

## 开源许可

徽章: [![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

本作品采用
[知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议][cc-by-nc-sa]。

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg
