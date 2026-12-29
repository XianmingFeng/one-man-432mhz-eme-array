# 四阵列 H 型架 · 1450 mm 整梁版

[English](./README.md) | [中文](./README_zh.md) | [Deutsch](./README_de.md) | [日本語](./README_ja.md)

[分段版与八木通用装配说明](../README_zh.md) · [原版文档和文件](https://github.com/XianmingFeng/one-man-432mhz-eme-array/tree/0c882439c993069b2203e9e993ba80faaa275b54)

本版使用一根 1450 mm 整梁及原配的两片式三脚架夹具。应配用下表中的立杆和两套铰链钻模。Ø6 mm 弹珠孔钻模与分段版通用。

## 配套零件及钻孔

| 零件模型 | 管材或材料 | 数量 | 钻模及打印说明 |
|---|---|---|---|
| [水平梁](../../CAD/aluminum_pipe/stacking_horizontal_spreader.step) | 30×30×1 × 1450 mm | 1 | [单面三孔](../../CAD/3d_print/drilling_jig/spreader_drill_jig.step) |
| [立杆](../../CAD/aluminum_pipe/stacking_vertical_mast.step) | 25×25×1 × 650 mm | 4 | [铰链端](../../CAD/3d_print/drilling_jig/mast_drill_jig_hinge.step) · [弹珠端](../../CAD/3d_print/drilling_jig/mast_drill_jig_pin.step) |
| [spreader_mount_upper](../../CAD/3d_print/spreader_mount/spreader_mount_upper.step) · [spreader_mount_lower](../../CAD/3d_print/spreader_mount/spreader_mount_lower.step) | PETG | 1 + 1 | [打印说明](../../CAD/3d_print/spreader_mount/README.md#中文-chinese) |

钻孔时每次钻一面，保持夹紧，将管和钻模一起翻面。横梁两端从端面向内量，22.5 mm 处沿中线一孔，58 mm 处距中线左右各 10.5 mm 一孔，上下面各三孔。立杆铰链端 8 mm 处距中线左右各 7 mm 一孔，中孔在 **24.5 mm** 处。上述孔均为 Ø5.2 mm。另一端 13 mm 处在同一对相对面上各钻一个 Ø6 mm 弹珠孔。

快装板使用长度超过 80 mm 的长槽型，配 1/4 英寸三脚架螺丝。四只铰链共用 24 颗 M5×6 圆头抽芯铆钉。

### 步骤 6.1：H 型框架装配

![1450 mm 整根水平梁与每只铰链的两组三孔](../../images/h_frame/legacy-frame.png)

1.  **摆放方管**　将 1450mm 长的水平梁平放，左右两端各放两根 650mm 长的垂直梁。垂直梁有三个 Ø5.2mm 孔的一端朝向铰链，带 Ø6mm 孔的一端朝外。
2.  **试装铰链**　90° 折叠桌腿铰链分左、右两种，各用 2 只。按图摆放，先临时固定。检查四根垂直梁能否向水平梁收拢，展开时能否在 90° 锁止。
3.  **铆接**　对准水平梁和垂直梁上的三孔组，用 M5x6 圆头抽芯拉铆钉固定。每只铰链在水平梁和垂直梁上各用 3 颗，共用 24 颗。
4.  **安装防脱弹簧**　在每根垂直梁的外端装入一只 V 形弹簧，使弹珠从距管端 13mm 的 Ø6mm 孔中弹出。逐一按下并松开弹珠，确认能自由回弹。
5.  **安装快装板**　用[上下两片水平梁夹具](../../CAD/3d_print/spreader_mount/README.md#中文-chinese)的两个 V 形槽夹住水平梁中部，均匀拧紧四角的紧固件。将下夹体固定到三脚架的长槽快装板上，装入云台并锁紧。
