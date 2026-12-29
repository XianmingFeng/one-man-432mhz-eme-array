# Original four-Yagi H-frame · 1450 mm

[English](./README.md) | [中文](./README_zh.md) | [Deutsch](./README_de.md) | [日本語](./README_ja.md)

[Modular frame and common Yagi instructions](../README.md) · [Original revision](https://github.com/XianmingFeng/one-man-432mhz-eme-array/tree/0c882439c993069b2203e9e993ba80faaa275b54)

This version uses a single spreader and the original two-piece tripod mount. Use the matching four masts and the two original hinge jigs in this table. The Ø6 mm button jig is common to both frames.

## Matching parts and drilling

| STEP model | Stock | Quantity | Jigs and settings |
|---|---|---|---|
| [Spreader](../../CAD/aluminum_pipe/stacking_horizontal_spreader.step) | 30×30×1 × 1450 mm | 1 | [Three holes per face](../../CAD/3d_print/drilling_jig/spreader_drill_jig.step) |
| [Mast](../../CAD/aluminum_pipe/stacking_vertical_mast.step) | 25×25×1 × 650 mm | 4 | [Hinge](../../CAD/3d_print/drilling_jig/mast_drill_jig_hinge.step) · [Button](../../CAD/3d_print/drilling_jig/mast_drill_jig_pin.step) |
| [spreader_mount_upper](../../CAD/3d_print/spreader_mount/spreader_mount_upper.step) · [spreader_mount_lower](../../CAD/3d_print/spreader_mount/spreader_mount_lower.step) | PETG | 1 + 1 | [Print settings](../../CAD/3d_print/spreader_mount/README.md#english) |

Drill one wall at a time and turn the tube over with the jig still clamped. On each end of the spreader, place one Ø5.2 mm hole at 22.5 mm on center and two at 58 mm, offset ±10.5 mm. Repeat on the opposite face. On each mast, the Ø5.2 mm pair is 8 mm from the hinge end at ±7 mm. The third hole is on center at **24.5 mm**. Drill Ø6 mm at 13 mm from the other end, on the same opposing faces.

Use a slotted plate longer than 80 mm with compatible 1/4-inch tripod screws. The hinges take 24 M5×6 blind rivets in total.

### Step 6.1: H-Frame Assembly

![One-piece 1450 mm spreader with the original three-plus-three rivet pattern](../../images/h_frame/legacy-frame.png)

1.  **Lay out the tubes.** Lay the 1450mm spreader flat with two 650mm mast sections at each end. Point each mast's three Ø5.2mm holes towards the hinge and its Ø6mm hole outwards.
2.  **Trial-fit the hinges.** Arrange the two left-hand and two right-hand 90° folding table leg hinges as shown. Hold them temporarily and check that each mast folds in against the spreader and locks at 90° when extended.
3.  **Rivet the hinges.** Match the groups of three holes. Use three M5x6 dome head blind rivets on the spreader and three on the mast for each hinge, 24 in total.
4.  **Fit the retaining clips.** Insert a V-spring clip into the free end of each mast. The button should project through the Ø6mm hole 13mm from the end. Press and release each button to check its travel.
5.  **Mount the frame.** Center the spreader between the V-grooves of the [upper and lower mounting blocks](../../CAD/3d_print/spreader_mount/README.md#english). Tighten the four corner fasteners evenly. Attach the lower block to the slotted quick-release plate and lock the plate into the tripod head.
