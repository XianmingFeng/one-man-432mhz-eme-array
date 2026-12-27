# Antenna Fabrication and Assembly Guide

## 1. Introduction

This document provides a step-by-step guide for fabricating and assembling all components for the Portable 432MHz EME Yagi Array.

**Critical Note:** Please follow these steps in the specified order. Some steps (like 3D printing) are required to create tools (jigs) needed for later steps (like aluminum machining).

See the [Bill of Materials (BOM)](../README.md#bill-of-materials-bom) in the main README.

---

## 2. Required Tools

Before starting, ensure you have the following basic tools:

* 3D Printer
* Hand drill (pistol drill) or drill press
* Hand saw for square aluminum tube
* Tube bender and tubing cutter for 10mm OD aluminum tube
* Two 10mm open-end wrenches if using the adjustable stop
* Bench vise, steel rule, calipers and square
* Manual rivet gun
* Soldering iron for heat-set inserts and N-type sockets
* Hex keys and a multimeter
* Wire stripper / Coax cable cutter
* Crimping tool and dies for the RNB-1.25-4 lugs and N-type socket
* Two-port vector network analyzer (VNA), recommended for checking electrical length, phase and SWR
* Permanent marker

---

## 3. Part 1: Component Fabrication

This section covers the creation of all custom parts from raw materials.

### Step 3.1: 3D Printing

This is the **first** fabrication step. The 3D-printed parts, especially the drilling jigs, are required for the aluminum machining.

1.  Navigate to the `/CAD/3d_print/` directory.
2.  Read the [general printing recommendations](../README.md#general-recommendations).
3.  Check the print orientation and supports for each part. See [read_before_printing.md](../CAD/3d_print/element_mount/read_before_printing.md#english) for the element mount and the `README.md` in each of the other directories.
4.  Print all required parts, paying special attention to the parts in the `drilling_jig/` directory, which are needed for Step 3.2.
5.  For Step 5.1, the optional [stop and gauge](../CAD/3d_print/tube_bender_stop/README.md#english) can be used for all eight driven element arms. Print one bracket, one clamp plate and one gauge, and prepare the hardware listed in the printing instructions.

> **Note** For manual drilling, prepare the jigs and steel bushings according to the [printing instructions](../CAD/3d_print/drilling_jig/README.md#english).

### Step 3.2: Aluminum Machining

This step involves cutting and drilling all aluminum components for the elements, booms, and H-frame.

#### 3.2.1. Yagi Elements (Reflector & Directors)

Cut four tubes of each full length in the table from 8mm OD aluminum tube with a 1mm wall, 52 tubes in all. Square and deburr the ends. Group the tubes by element number and check that the four lengths in each group match.

1. **Locate the tube.** Assemble [element_drill_jig.step](../CAD/3d_print/drilling_jig/element_drill_jig.step) as shown in the [jig instructions](../CAD/3d_print/drilling_jig/README.md#2-parasitic-element-jig). Clamp both front feet to the bench over a sacrificial board. Leave clearance for the bit to break through. Select the stop position and slide the tube in from the opposite end until it just touches the stop. For initial setup, use the diamond window to check the midpoint of one marked test piece cut to the selected length. Seat the tube in the V-groove and press both rear tabs down. Check that both hooks are visible in their side windows and the tube cannot slide or turn.
2. **Drill.** Try an offcut first. With a hand drill and Ø3.3mm bit, use the single top bushing to **drill through both walls from one side in one pass**. Keep the tube clamped and in the same orientation. Ease off at breakthrough. Withdraw the bit and wait for the drill to stop. Press the rear tabs down lightly, squeeze them together until the two bumps touch and lift the rear about 12°. Release the tabs once both rear hooks clear the windows. Keep the front hooks engaged. Remove the tube, deburr the holes and clear the V-groove.
3. **Check the first tube at each setting.** Pass a Ø3.2mm straight pin through both walls. Measure from each end to the nearer edge of the hole. If the distances differ, loosen both rail screws and move the rail by half the difference. If the distance on the stop side is 0.6mm shorter, move the rail 0.3mm away from the bushing. If it is longer, move the rail toward the bushing by half the difference. Tighten both rail screws and check the next tube.
4. **Repeat.** Keep the stop locked for tubes of the same length. Open and close the fork by hand between tubes. If lengths vary, mark the actual midpoint of each tube. Remove the stop and align the mark with the top and bottom tips of the diamond window before clamping.

| Element (STEP) | Qty (per Yagi) | Diam (mm) | **Cut Full Length (mm)** (Final BC Length) | **Drilling Midpoint (mm)** (Half L) |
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

*The 10mm driven element (DE) is made in Step 5.1.*

#### 3.2.2. Yagi Booms & H-Frame

Cut and drill the square tubes according to the [aluminum machining instructions](../CAD/aluminum_pipe/README.md#english) and the corresponding STEP files.

**Manufacturing Recommendations:**
* **Manual (DIY):** Cut parts with a hand saw and use a drill press. Use the [drilling jigs](../CAD/3d_print/drilling_jig/README.md#english) listed below. Drill each tube wall separately from the outside.
* **Professional (CNC):** The `.step` files are CAM-ready and can be sent directly to a machining service for laser cutting or CNC milling.

**Machining Summary:**

| Module | Part File(s) | Material | Qty | Key Machining Notes |
|:---|:---|:---|:---|:---|
| **Yagi Booms** | `yagi_boom_front.step`<br>`yagi_boom_middle.step`<br>`yagi_boom_rear.step` | 20x20x1mm Square Tube | 4 of each<br>(12 total) | • Cut to length as per STEP file.<br>• At each element use `boom_element_drill_jig_3_3.step` on the mounting face and its opposite, then `boom_element_drill_jig_6.step` on the sides.<br>• **Hinges and latches** Use `hinge_drill_jig_17_5.step` on the element mounting faces. Rotate the tube 90° and use `hinge_drill_jig_10.step` or `hinge_drill_jig_13_5.step` on the same end. |
| **H-Frame** | `stacking_vertical_mast.step` | 25x25x1mm Square Tube | 4 | • Forms the two vertical legs.<br>• **Critical:** Use `mast_drill_jig_hinge.step` for the three hinge holes and `mast_drill_jig_pin.step` for the pin hole. |
| **H-Frame** | `stacking_horizontal_spreader.step` | 30x30x1mm Square Tube | 1 | • The central horizontal spine.<br>• **Critical:** Use `spreader_drill_jig.step` for hinge holes. |
| **Adapters** | `boom_sleeve.step` | 25x25x2.5mm Square Tube | 8 halves | Cut 25mm lengths. Split each lengthwise and trim to the STEP profile to make two U-shaped halves, each with a Ø5.2mm hole. Use two halves per T-connector. |

---

## 4. Part 2: Component Preparation

This section covers the preparation of off-the-shelf components before final assembly.

### Step 4.1: Coaxial Feedlines

Each feed box uses a $3/4\lambda$ section of SVY-50-3 coax between the driven element and the N-type socket. This section also serves as the balun. Make four in all.

1.  **Verify Velocity Factor (VF):** The VF for SVY-50-3 coax is approximately **0.66**. For best results, use a VNA to measure the precise VF of your specific coax cable.
2.  **Calculate Length:** The formula is: $(\text{Wavelength} \times 0.75) \times \text{VF}$.
    * Example calculation: $(69.4 \text{ cm} \times 0.75) \times 0.66 = \mathbf{34.353 \text{ cm}}$
3.  **Cut the coax.** Use the calculated length as a starting point and allow for the terminations at both ends. Use the same reference points and a VNA to trim all four sections to the same electrical length.
4.  **Prepare Ends (One Side):** On *one end* of each of the 4 cables:
    * Strip back ~1.5 cm of the outer jacket to expose the shield.
    * Carefully push the braided shield back, exposing the inner dielectric.
    * Strip back ~0.5 - 1 cm of the dielectric to expose the center core.
    * Twist the braided shield neatly into a single "pigtail."
5.  **Crimp Lugs:**
    * Crimp one **RNB-1.25-4** copper lug onto the center core.
    * Crimp one **RNB-1.25-4** copper lug onto the twisted shield pigtail.
    * You now have 4 coax cables, each with one end terminated in two lugs.

---

## 5. Part 3: Sub-Assembly

This section covers the assembly of the main modules.

### Step 5.1: Feed Box & Driven Element Assembly

#### Bending the Driven Element (DE)

Each Yagi has one driven element with two identical [arms](../CAD/aluminum_pipe/driven_element_arm.step). Make four pairs, eight arms in all, from 10mm OD aluminum tube with a 1mm wall. The inner end of each arm faces the feed point.

1.  **Lay out a full-size template.** Draw the boom centerline and a line perpendicular to it through the feed point. Mark the following points on both sides of the boom.

    | Point | Distance from the boom centerline, measured across the boom | Offset towards the reflector |
    |:---|---:|---:|
    | Center of the inner end face | 4mm | 0 |
    | Intersection of the two extended straight tube axes | 34mm | 0 |
    | Center of the outer end face | 158.05mm | 16.5mm |

2.  **Bend the tube.** Leave extra stock at **both ends**. Both arms bend towards the reflector in the same plane. The extended axes of the two straight sections meet 30mm from the finished inner end. The target angle of each arm after springback is $\arctan(16.5/(158.05-34)) \approx 7.58^\circ$. With a 20mm centerline bend radius, the arc starts 32.68mm from the boom centerline, or 28.68mm from the finished inner end.
    * **Make a trial bend.** If using the [adjustable stop](../CAD/3d_print/tube_bender_stop/tube_bender_stop.step), start with an offcut from the same batch. Place the short end on the moving handle side. It must cover the full length of the shoe and clear the stop bolt. Stop when the handle first touches the bolt head. Release the handle and remove the tube.
    * **Check the bend.** Lay the tube flat on the [bend gauge](../CAD/3d_print/tube_bender_stop/driven_element_bend_gauge.step), short end to the left and long end towards the lower right. Rest the short section against both **A** pads and slide it left until it just touches **B** or **C**. Let the long section rest freely. Retract the stop bolt if there is a gap at C, or extend it if there is a gap at B. When all four pads touch, tighten the locknut and check a second sample.
3.  **Trim both ends.** When using the gauge, keep all four pads in contact and mark both cuts through the slots. Align the straight sections with the full-size template and check both cut positions. Trim with a tubing cutter and deburr. The transverse distance between the centers of the end faces of one arm is 154.05mm. Lay the pair on the template with an **8mm** gap at the feed point. The centers of the two outer end faces should be **316.1mm** apart.
4.  **Clamp the arm.** Match the bend to the marking on the side clamp of the [driven element jig](../CAD/3d_print/drilling_jig/driven_element_drill_jig.step). Slide the short straight section in until it meets the stop. Lightly tighten the two screws next to the bushings, leaving the tube free to turn. Tighten the single screw at the other end until the long section seats against the reference face. Check that both straight sections touch the same face, then tighten the two screws next to the bushings alternately.
5.  **Drill both walls.** Secure the jig. Drill Ø3.3mm from the outside through the near wall only. Keep the arm clamped and flip the entire jig 180°. Secure it again and drill the other wall through the opposite bushing. The hole center is 4.95mm from the inner end.
6.  **Check the first arm.** Deburr both holes. Lay the bent tube flat with both straight sections touching the surface. Pass a close-fitting straight pin through the holes. Both ends of the pin should be the same height above the surface.

See [DG7YBN's GTV 70-14m bent dipole sketch](https://dg7ybn.de/432MHz/GTV70_14.htm#Performance) for the bend direction and reference points. The finished span here uses the [boom-corrected dimensions](../README.md#electrical-design--boom-correction) for this array.

#### Wiring the Feed Boxes

> **Check the feed polarity.** Two Yagis mount upright and two rotate 180° about their booms. To feed all four in phase, use two "Standard" (L) and two "Mirrored" (R) feed boxes as shown below. **After assembly, the center conductors should connect to the same side of each driven element.**

For wiring, place all four boxes with the rear covers facing you and the mounting screws pointing down. Left and right in the table are as seen from behind the reflector looking towards D12.

| Assembly Type | Quantity to Build | Wiring Configuration |
|:---|:---|:---|
| **"Standard" (L)** | 2 | **Center Core** $\rightarrow$ **Left** DE Half<br>**Shield** $\rightarrow$ **Right** DE Half |
| **"Mirrored" (R)** | 2 | **Center Core** $\rightarrow$ **Right** DE Half<br>**Shield** $\rightarrow$ **Left** DE Half |

1.  **Install the heat-set inserts.** Each [feed box](../CAD/3d_print/feed_box/README.md#english) takes ten M3x4x5 brass inserts. Fit one in the bottom and one in each side of the T-shaped `feed_box_isolator`, three in `feed_box_front` and four in `feed_box_rear`. The four boxes take **40 inserts** in all.
2.  **Fit the mounting screw.** Pass the M3x40 socket head screw down through the isolator. Tighten it through the bottom insert, leaving the threaded end projecting below the box to mount it on the boom.
3.  **Fit the arms.** Orient the isolator so its two side inserts face `feed_box_front`. Slide the inner ends of the tubes onto the isolator with both tips bent towards `feed_box_rear`. Align the holes.
4.  **Connect the coax.** Position the two lugs from Step 4.1 according to the L/R table. From the side opposite the inserts, pass each M3x8 button head screw through a lug and the tube wall into its insert. Route the free end of the coax through the cable openings and slip on the crimp ferrule. Solder the center conductor to the N-type socket's center contact and crimp the braid to the outer conductor.
5.  **Close the box.** Seat the arms in the grooves of `feed_box_middle` and `feed_box_rear` with the mounting screw projecting through the bottom. Seat the O-ring and align the N-type flange with the front cover. Keep the wires clear of the mating faces and fasten the three shell parts and socket with seven M3x24 screws.
6.  **Check and label.** Use a multimeter to check continuity from the center contact and the socket body to their respective arms. Check that the arms are insulated from one another. Label the box **L** or **R** and mark the arm connected to the center conductor.

---

### Step 5.2: Yagi Boom Assembly (Hinges & Latches)

The reflector is at the rear and D12 at the front. Each boom consists of three sections joined at two folding joints.

| Boom section | Tube length | Rear end side-hole pitch | Front end side-hole pitch |
|:---|---:|:---:|:---:|
| `yagi_boom_rear.step` | 997.5mm | — | 10mm |
| `yagi_boom_middle.step` | 895mm | 13.5mm | 10mm |
| `yagi_boom_front.step` | 997.5mm | 13.5mm | — |

1.  **Line up the sections.** Lay them end to end with the element holes facing up. The 13.5mm pitch end of the middle section meets the rear section. Its 10mm pitch end meets the front section.
2.  **Fit the end caps.** Use one pair of [locating caps](../CAD/3d_print/boom_hinge/README.md#english) per joint. Insert the shank of `boom_hinge_cap_front` into the tube end facing forward and `boom_hinge_cap_rear` into the facing end of the next tube. The part that fits inside the tube is an 18x18mm square shank, 6mm long. The projection seats in the recess when the boom is straight.
3.  **Trial-fit the hardware.** With the boom straight, measure **5mm between the cut aluminum faces** at each joint and **2900mm** overall. Fit two 20mm gooseneck hinges, one small double-spring latch and one A320B-0-2 catch per joint. Match the hole patterns and hold the hardware temporarily. Check that the sections fold together and line up when fully extended and latched.
4.  **Rivet the joints.** With the latches closed, measure both gaps with calipers. If a gap is too wide, check how far the shoulders of the two caps project beyond the tube ends. Once both gaps measure 5mm and the holes line up, set the M4x5 dome head blind rivets. Use 12 per joint, 24 per boom and 96 for the array. Cycle each latch and check the closed joint for play.

### Step 5.3: Fitting the Parasitic Elements and Feed Box

Each Yagi uses 13 `element_mount` clips, 13 partially threaded M3x40 screws and 13 M3 wing nuts. Allow one more M3 wing nut for the feed box.

Unfold and latch the boom. Measure all hole centers from the **rear cut face of the rear section**.

| Section | Elements from rear to front | Hole centers (mm) |
|:---|:---|:---|
| Rear | Refl, DE, D1, D2, D3, D4, D5 | 40, 144.5, 193, 286, 468, 681, 928 |
| Middle | D6, D7, D8 | 1192, 1477, 1764 |
| Front | D9, D10, D11, D12 | 2054, 2345, 2627, 2860 |

<img src="../images/element_mount.jpg" height="400">

1.  **Position the clip.** Fit `element_mount` over the boom with the operating groove perpendicular to it. Seat the labeled element in the groove. Align its center hole with the clip and the Ø3.3mm hole in the boom.
2.  **Secure the element.** Pass the partially threaded M3x40 screw through from the element side and fit the wing nut on the opposite face of the boom. Repeat for all 52 parasitic elements.
3.  **Fit the feed box.** Position the feed box on the boom with the N-type socket facing D12 and both arms bent towards the reflector. Pass the mounting screw through the **144.5mm** hole and secure it with the remaining wing nut. Measured along the boom, the centers of both tips should be **128mm** from the rear end (144.5 − 16.5).
4.  **Check the folded position.** Remove the feed box wing nut and lift off the feed box with both driven element arms attached. Loosen the wing nut on each parasitic element just enough to lift it out of its operating groove. Rotate the element into the angled storage groove and retighten by hand. Check the clearance between elements, especially where the reflector, D1 and D2 pass neighboring clips and screw heads. For operation, return the elements to their operating grooves before refitting the feed box.

---

## 6. Part 4: Final Assembly

### Step 6.1: H-Frame Assembly

<img src="../images/h_frame.jpg" width="400">

1.  **Lay out the tubes.** Lay the 1450mm spreader flat with two 650mm mast sections at each end. Point each mast's three Ø5.2mm holes towards the hinge and its Ø6mm hole outwards.
2.  **Trial-fit the hinges.** Arrange the two left-hand and two right-hand 90° folding table leg hinges as shown. Hold them temporarily and check that each mast folds in against the spreader and locks at 90° when extended.
3.  **Rivet the hinges.** Match the groups of three holes. Use three M5x6 dome head blind rivets on the spreader and three on the mast for each hinge, 24 in total.
4.  **Fit the retaining clips.** Insert a V-spring clip into the free end of each mast. The button should project through the Ø6mm hole 13mm from the end. Press and release each button to check its travel.
5.  **Mount the frame.** Center the spreader between the V-grooves of the [upper and lower mounting blocks](../CAD/3d_print/spreader_mount/README.md#english). Tighten the four corner fasteners evenly. Attach the lower block to the slotted quick-release plate and lock the plate into the tripod head.

### Step 6.2: Mounting the Yagis on the H-Frame

1.  **Trial-fit the T-connectors.** Use two `boom_sleeve` halves around each 20mm boom to fit a 25x25mm T-connector. With all the elements and feed boxes fitted, check the balance. Mark each connector center at the same distance from the rear end of its boom.
2.  **Mount the booms.** Fit the two Yagis with L boxes upright. Rotate each Yagi with an R box 180° about the boom axis. Support the boom, depress the button at the end of the mast and slide on the T-connector. Check that the button springs out to retain the connector. Tighten the M6x30 wing bolt and M6 wing nut.
3.  **Check retention.** Keep the boom supported. Loosen the wing bolt slightly, check that the button stops the connector from sliding off, then retighten. To remove the boom, support it, loosen the bolt and depress the button before sliding the connector off.
4.  **Check alignment.** The four booms should be parallel with all D12s pointing the same way. Corresponding elements should line up in the same plane across the array.
5.  **Verify feed polarity.** Before connecting the phasing lines, stand behind the reflectors and look towards D12. Check the center conductor marks from Step 5.1 on each Yagi. **All four marks should be to the left of their respective booms.**

### Step 6.3: Connecting the Phasing Lines

For an equal-split, in-phase four-way power divider, use four [phasing lines](https://dg7ybn.de/Phasing/Phasing.htm) of equal electrical length. The short coax sections from Step 4.1 are already part of the feed boxes.

1.  **Prepare the lines.** Measure the longest cable route from the divider to a feed box. Allow for connectors and movement of the tripod head. Make all four lines from the same reel of coax with matching terminations.
2.  **Compare phase.** Use a two-port VNA with the same calibration for all four lines. Measure S21 phase at 432MHz. Use one line as the reference. The phase difference for each of the other three should be close to 0°.
3.  **Connect the array.** Connect each phasing line to its feed box's N-type socket. Run it forward along the boom to the H-frame, then along the frame to a separate branch port on the power divider. Secure the lines clear of hinges, latches and retaining buttons.
4.  **Check the assembly.** Move the tripod head slowly through its range. Check cable slack and ground clearance at the rear of the booms. Measure SWR across the operating band at the common port of the divider. Disconnect the VNA and connect the main feedline.

<img src="../images/array_christmas_island.jpg" width="400">
