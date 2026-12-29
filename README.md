# Portable 432MHz (70cm) EME Yagi Array

**A portable 432 MHz EME array. Build the four center Yagis first, then add two outer columns on the same modular H-frame.**

---

[中文](/README_zh.md) | [Deutsch](/README_de.md) | [日本語](/README_ja.md)

[Assembly guide](./instruction/README.md) · [4-Yagi STEP](./CAD/assembly/Hstack.step) · [8-Yagi STEP](./CAD/assembly/Hstack_8.step) · [Drilling jigs](./CAD/3d_print/drilling_jig/README.md#modular-spreader) · [Captive center clamp](./CAD/3d_print/power_divider_mount/CAPTIVE.md#english) · [Original 1450 mm frame and jigs](./instruction/legacy-h-frame/README.md)

## Overview

This project provides an open-source design for a 432 MHz (70cm) EME (Earth-Moon-Earth) antenna array. 

The motivation for this design stems from a personal need: the inability to install permanent antennas at home required all amateur radio equipment to be designed around portability. This antenna system is the solution for operators who must travel to the field to get on the air.

While traditional EME arrays are often large and permanently installed, this design focuses on achieving the minimum required gain for EME while prioritizing **portability, light weight, and rapid, single-person operation.**

![Four 14-element Yagis on the two inner columns](./images/h_frame/array-4.png)

## Field use of the original four-Yagi array

The original four-Yagi array was used on the 2025 VK9QO Christmas Island expedition. Its packed weight including the bag was under 10 kg. These figures apply to that build. The modular frame and the eight-Yagi extension have not been weighed or load-tested as complete assemblies.

## Key Features

* **Transport.** The inner and outer sections are each 1016 mm long. Each pair of masts folds against its section. Both center couplers, the clamp and the plate stay on the 188 mm tube.

* **Tool-less Assembly:** No tools (screwdrivers, wrenches, etc.) are required for field setup or teardown. The entire process can be completed by hand.
* **Rapid Deployment & Takedown:** The design is optimized for speed. This is achieved by:
    * Minimizing the number of loose parts.
    * Keeping most components connected as a single unit during storage.
    * Utilizing a simple "unfold-and-lock" and "unlock-and-fold" mechanism for deployment and retraction.

## Design Philosophy: Accessibility & Low Cost

A primary goal of this project is to enable anyone to easily build this antenna system. The design intentionally avoids complex machining processes (like CNC milling) to lower the barrier to entry.

Builders should be able to complete the entire antenna with only the most basic tools:
* Hand drill (pistol drill)
* Hand saw
* 1/4″-20 UNC bottoming tap and thin-wall 8 mm socket for the center clamp
* Manual rivet gun
* Tube bender and tubing cutter for 10mm OD aluminum tube, with an optional [adjustable stop and bend gauge](./CAD/3d_print/tube_bender_stop/README.md#english) for the driven element arms
* 3D Printer (All required `.step` files are available in the [`/CAD/3d_print`](/CAD/3d_print) directory)

**A note on 3D Printers:** We understand that not everyone owns a 3D printer. However:
1.  The accessibility and affordability of a home 3D printer are significantly higher than that of a home CNC machine.
2.  Even if you don't own one, using a 3D printing service is vastly more cost-effective and accessible than commissioning CNC machined parts.

## 3D Printing Guidelines

All 3D printed parts are located in the `/CAD/3d_print` directory.

### General Recommendations
Most parts function as mechanical components and are under moderate stress. The following general settings are recommended for strength and durability:

* **Material:** PETG (or ABS/ASA for better weather/UV resistance)
* **Layer Height:** 0.2mm
* **Wall Thickness:** 4 Layers
* **Infill Density:** 25% (or higher)
* **Infill Pattern:** Cross Hatch / Gyroid / or similar strong pattern

### **Critical Instructions**
For the element mount, see [read_before_printing.md](./CAD/3d_print/element_mount/read_before_printing.md#english). The other parts have printing instructions in the `README.md` in each directory.

Before printing, check the following items in the instructions for each part.
* Print Orientation
* Support settings (e.g., which parts require supports and which must not have them)
* Part-specific hardware (like heat-set inserts)

Failure to follow these part-specific instructions may result in parts that do not fit or function correctly.

## Aluminum Pipe Machining

The `/CAD/aluminum_pipe` directory contains the CAD files for the 6063 aluminum tubes used in the folding Yagi booms, H-frame and antenna elements.

![Slide both inner segments into the central couplers and unfold the four masts](./images/h_frame/inner-frame.png)

[Tube lengths and hole positions](./CAD/aluminum_pipe/README.md#modular-h-frame-for-four-or-eight-yagis) · [spreader_drill_jig_modular.step](./CAD/3d_print/drilling_jig/spreader_drill_jig_modular.step) · [mast_drill_jig_hinge_modular.step](./CAD/3d_print/drilling_jig/mast_drill_jig_hinge_modular.step) · [mast_drill_jig_pin.step](./CAD/3d_print/drilling_jig/mast_drill_jig_pin.step)

### Manufacturing Methods
* **1. Manual (DIY) Machining:** Parts can be cut and drilled by hand. For this method, it is **ESSENTIAL** to 3D print and use the drilling jigs found in `/CAD/3d_print/drilling_jig/` to ensure all hinge and latch holes are aligned correctly.
* **2. Professional (CNC) Machining:** The provided `.step` files are CAM-ready and can be sent directly to a machining service for laser cutting or CNC milling.

### **Critical Instructions**
**A detailed, multi-lingual `README.md` with a full parts list, cutting dimensions, and drilling locations is located inside the [`/CAD/aluminum_pipe/`](/CAD/aluminum_pipe/) directory.**

You **MUST** read this file before cutting or drilling any metal. It contains all necessary specifications for the Yagi booms and H-frame components.

## Assembly Instructions

The guide covers printing the jigs, machining the tubes, bending the driven elements, wiring the feed boxes, assembling the folding booms and H-frame, fitting the elements and connecting the phasing lines.

**Please refer to the detailed Assembly Guide:**
**[`/instruction/README.md`](/instruction/README.md)** (English) |
**[`/instruction/README_zh.md`](/instruction/README_zh.md)** (中文) |
**[`/instruction/README_de.md`](/instruction/README_de.md)** (Deutsch) |
**[`/instruction/README_ja.md`](/instruction/README_ja.md)** (日本語)

Trial-fit one Yagi and check the folding joints and element positions before making the other three. Follow Step 5.1 to wire two standard and two mirrored feed boxes.

## Technical Specifications

* **Band:** 432 MHz (70cm)
* **Array** 2 × 2 Yagis, 14 elements each. Two more columns give a 4 × 2 mechanical layout.
* **Polarization:** Horizontal.
* **Spacing** 1415 mm between adjacent columns and 1506 mm between boom rows. The feed diagram and array simulations cover four Yagis.

### Theoretical Performance (Simulated)

**Single 14-el Yagi:**
* **Gain:** 16.38 dBi
* **Front-to-Back Ratio:** 33.02 dB
* **3dB Beamwidth (Horizontal):** 30.8°
* **3dB Beamwidth (Vertical):** 29.2°

**Full 2x2 Array:**
* **Gain:** 22.32 dBi
* **Front-to-Back Ratio:** 33.29 dB
* **3dB Beamwidth (Horizontal):** 14°
* **3dB Beamwidth (Vertical):** 13.2°
* **Antenna Temperature ($T_{ant}$):** 74.3 K
* **G/T Ratio:** 3.6 dB
> *Performance figures ($T_{ant}$, G/T) calculated assuming $T_{sky}$ = 27 K and $T_{earth}$ = 1800 K.*

## Mounting System (Tripod)

[Captive center clamp](./CAD/3d_print/power_divider_mount/CAPTIVE.md#english) · [divider_mount_captive.step](./CAD/3d_print/power_divider_mount/divider_mount_captive.step) · [captive_fit.step](./CAD/3d_print/power_divider_mount/captive_fit.step)

Mount the clamp on the 188 mm center tube before riveting the end couplers. The upper stop faces D12. Four M5×50 captive screws and their springs keep the two jaws together. The lower jaw takes one 1/4″-20 UNC screw through a slotted tripod plate. Check the available thread depth and lock the plate in the head.

![Single plate screw and two couplers fixed to the short tube](./images/h_frame/tripod-plate.png)

With the plate level, the booms point up 45° toward D12. Support and balance the assembly at low height and check that the boom tails clear the ground throughout the tilt range. Check the frame, plate, head and support under the intended load before raising it. The modular frame and clamp have no verified load rating.

## Design Details

### H-Frame Stacking System

The 2244 mm spreader uses a center tube and two inner tubes. Each end coupler is riveted to just one tube. To extend the span to 4300 mm, slide a 1016 mm outer segment with its own coupler onto each free end. Each 90° hinge takes five rivets on the spreader and three on the mast. The eight-Yagi guide covers mechanical assembly and the requirement for eight in-phase paths.

![Eight Yagis with the two outer columns in green](./images/h_frame/array-8.png)

[H-frame assembly](./instruction/README.md#step-61--the-four-yagi-h-frame) · [Four-way feed](./instruction/README.md#step-63--feed-the-four-inner-yagis) · [Expand to eight](./instruction/README.md#step-64--extend-the-frame-to-eight-yagis) · [Packing](./instruction/README.md#step-65--packing)

*The initial idea for this folding H-frame concept came from **BI1QGX**.*

### Modified 14-Element Yagi

The basic design of the 14-element Yagi is based on the **[GTV 70-14m by DG7YBN](https://dg7ybn.de/432MHz/GTV70_14.htm)**.
#### Electrical Design & Boom Correction

The electrical design adopts the data from DG7YBN and applies a Boom Correction (BC) factor to compensate for the effects of the conductive 20x20x1mm square aluminum boom. The elements are mounted 5mm above the boom (distance from the element's bottom to the boom's top surface).

The table below shows the original NEC free-space length (FL NEC), the final boom-corrected length (BC), and the required half-length (Half L) for element construction.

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

For a detailed explanation of the Boom Correction methodology, please visit [DG7YBN's BC page](https://dg7ybn.de/BC_numbers/BC.htm).

#### Mechanical Optimizations

In addition to the electrical design, this project introduces significant *mechanical* modifications to the original design to optimize it for portability and rapid assembly. These optimizations include:
* [Fit the two pairs of boom hinges and the spring latches](./instruction/README.md#step-52-yagi-boom-assembly-hinges--latches).
* [Feed box wiring and crimping](./instruction/README.md#wiring-the-feed-boxes). Fit the N-type socket first. Thread the other end through the housing and ferrite sleeve before crimping the lugs.
* A specialized element mounting system (see below).

#### Element Mount (The `element_mount` part)

A key feature of this design is the 3D-printed element mount (`element_mount.step`) used for all parasitic elements (reflectors and directors).

![Bolt through element, mount and boom, wing nut underneath](./images/h_frame/element-mount.png)

* **Dual-Slot Design:** The part features two slots. One slot holds the element perpendicular to the boom for operation. A second slot, at a near-perpendicular angle, is used to hold the element in its folded (stowed) position.
* **Folding for transport.** The storage groove runs at a slight angle (`parking_angle`) to the boom. When [folding one Yagi](./instruction/README.md#packing-one-yagi), check the reflector, D1 and D2 for contact with adjacent elements, clips and bolt heads.
* **General-Purpose Parametric Design:** This element mount is a universal, general-purpose design, suitable for many Yagi projects using square booms and round elements. It has been released as its own **parametric OpenSCAD project**.

For full details, parameters (to adapt it for your own boom size, element diameter, storage angle, etc.), and `.scad` files, please see the dedicated project repository:
**[https://github.com/XianmingFeng/yagi_element_mounting](https://github.com/XianmingFeng/yagi_element_mounting)**

## Bill of Materials (BOM)

The first table covers four Yagis and their T-connectors. To extend to eight, make a second set of the same parts. The H-frame table below counts the shared parts separately.

For the two 5 mm boom joints, select the `_5mm` trial versions of both caps listed below. The original pair measures 6.8 mm across the shoulders.

| Category                      | Part                                                 | Qty |
|:------------------------------|:-----------------------------------------------------|:----|
| Yagi Elements & Feedbox       | `element_mount` 3D Printed Part                      | 52  |
|                               | Socket Head Cap Screw (Half-thread) M3x40            | 52  |
|                               | Wing Nut M3                                          | 56  |
|                               | `feed_box_front` 3D Printed Part                     | 4   |
|                               | `feed_box_middle` 3D Printed Part                    | 4   |
|                               | `feed_box_rear` 3D Printed Part                      | 4   |
|                               | `feed_box_isolator` 3D Printed Part                  | 4   |
|                               | Button Head Hex Socket Screw M3x8                    | 8   |
|                               | Socket Head Cap Screw M3x40                          | 4   |
|                               | Knurled Brass Nut (Heat-set Insert) M3x4x5           | 40  |
|                               | Socket Head Cap Screw M3x24                          | 28  |
|                               | RNB-1.25-4 copper ring lugs, two per feed box · [Wiring](./instruction/README.md#wiring-the-feed-boxes) | 8   |
|                               | Ø8mm aluminum tube, 1mm wall ([reflectors and directors](CAD/aluminum_pipe/README.md#module-5--reflector-and-directors))     | 52  |
|                               | Ø10mm aluminum tube, 1mm wall ([driven element arms](CAD/aluminum_pipe/driven_element_arm.step))         | 8   |
|                               | SVY-50-3 coaxial cable sections, one per feed box    | 4   |
|                               | N-type flange socket, crimp ferrule and O-ring, one set per box | 4   |
|                               | [Fair-Rite 2631540002](https://fair-rite.com/product/round-cable-emi-suppression-cores-2631540002/) ferrite sleeve, one per feed box | 4   |
|                               | [Waterproof silicone sealant for the seams, coax openings and arm entries](./instruction/README.md#seal-both-seams-and-all-four-openings) | As needed |
|                               |                                                      |     |
| Yagi Boom Folding Mechanism   | Small Double Spring Toggle Latch (No lock hole)      | 8   |
|                               | Latch Catch A320B-0-2                                | 8   |
|                               | Iron Gooseneck Hinge 20mm                            | 16  |
|                               | Round Head Blind Rivet M4x5                          | 96  |
|                               | [boom_hinge_cap_front](./CAD/3d_print/boom_hinge/README.md#english) 3D Printed Part               | 8   |
|                               | [boom_hinge_cap_rear](./CAD/3d_print/boom_hinge/README.md#english) 3D Printed Part                | 8   |
| Boom-to-H-Frame Quick Release | Square Tube 2-Way T-Connector 25x25                  | 4   |
|                               | Wing Bolt M6x30                                      | 4   |
|                               | Wing Nut M6                                          | 4   |
|                               | V-Spring Clip F5mm Single Pin (Hollow), L:37mm H:8mm | 4   |
|                               | Round Head Blind Rivet M5x8                          | 8   |
|                               | `boom_sleeve` aluminum half-sleeves                  | 8   |

### Modular H-frame and center mount

| Part | Four Yagis | Add for eight | Total for eight |
|---|---|---|---|
| [188 mm center tube](./CAD/aluminum_pipe/stacking_horizontal_spreader_center.step) · 30×30×1 mm | 1 | 0 | 1 |
| [1016 mm inner segment](./CAD/aluminum_pipe/stacking_horizontal_spreader_inner.step) · 30×30×1 mm | 2 | 0 | 2 |
| [1016 mm outer segment](./CAD/aluminum_pipe/stacking_horizontal_spreader_outer.step) · 30×30×1 mm | 0 | 2 | 2 |
| [650 mm mast](./CAD/aluminum_pipe/stacking_vertical_mast_modular.step) · 25×25×1 mm | 4 | 4 | 8 |
| 90° folding hinge, left / right | 2 / 2 | 2 / 2 | 4 / 4 |
| M5×6 blind rivets, 5 + 3 per hinge | 32 | 32 | 64 |
| Coupler for 30×30 mm tube, pair of jaws | 2 | 2 | 4 |
| M8×40 adjustable clamping lever | 2 | 2 | 4 |
| Ø5 mm blind rivets, two per fixed joint end | 4 | 4 | 8 |
| [Captive clamp, upper and lower jaws](./CAD/3d_print/power_divider_mount/divider_mount_captive.step) | 1 | 0 | 1 |
| M5×50 fully threaded thumb screws | 4 | 0 | 4 |
| M5 square nuts, DIN 557 | 4 | 0 | 4 |
| M5 nylon insert locknuts, DIN 985 | 4 | 0 | 4 |
| WL10-20 compression springs | 4 | 0 | 4 |
| Slotted tripod plate with one 1/4″-20 UNC screw | 1 | 0 | 1 |

Select coupler rivets by the actual grip range. For the four-Yagi feed add one equal-split in-phase four-way divider and four electrically equal phasing lines. Secure it with two rubber-coated clips, two M3×10 flange screws and two M3 nuts, or use the strap option. [Divider mounting](./CAD/3d_print/power_divider_mount/README.md#english) · [Captive center clamp](./CAD/3d_print/power_divider_mount/CAPTIVE.md#english)

## Repository Contents

* **`/CAD`**: Contains all 3D model files.
    * **`/CAD/3d_print`** contains the `.step` files and printing instructions for each part.
    * **`/CAD/aluminum_pipe`**: Contains `.step` files for all aluminum tube/pipe components. This directory now also contains a detailed **`README.md`** with machining instructions. See the **Aluminum Pipe Machining** section above.
    * [/CAD/assembly](./CAD/assembly/README.md#english)　Four- and eight-Yagi frame assemblies and reference axes.
* [/images/h_frame](./images/h_frame)　Assembly views rendered from the models.
* **`/instruction`**: Contains the detailed step-by-step assembly guide (`README.md` and translations).
* **`LICENSE`**: The project's open-source license file.
* **`README.md`**: This file (English).
* **`README_zh.md`**: Chinese translation.
* **`README_de.md`**: German translation.
* **`README_ja.md`**: Japanese translation.

## Project Status

* **Available Now:**
    * Initial 3D CAD files (`.step`) for all 3D printed parts and aluminum components are available in the `/CAD` directory.
    * Detailed, part-specific printing instructions are available in each `/CAD/3d_print` subdirectory.
    * Detailed machining instructions for aluminum parts are available in the `/CAD/aluminum_pipe/` directory.
    * The [assembly guide](./instruction/README.md) covers fabrication, individual Yagis, the H-frame and phasing lines.
    * Electrical design data (element lengths and positions) are in this README.
    * A partial Bill of Materials (BOM) is now available.
* **To Be Added:**
    * Complete Bill of Materials (BOM) (e.g., specific aluminum pipe sizes, screws).
    * Simulation Files (e.g., EZNEC/4nec2).
    * Print-ready `.stl` files (recommended).
## Acknowledgements

* **DG7YBN** for the original [GTV 70-14m](https://dg7ybn.de/432MHz/GTV70_14.htm) antenna design and [Boom Correction methodology](https://dg7ybn.de/BC_numbers/BC.htm).
* **BI1QGX** for the foundational concept of the folding H-frame.

## License

Shield: [![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

This work is licensed under a
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg
