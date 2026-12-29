# Antenna Fabrication and Assembly Guide

## 1. Introduction

The modular H-frame is the default. Steps 3–6.3 build and feed the four inner Yagis. Step 6.4 adds the two outer columns for eight.

[H-frame assembly](#step-61--the-four-yagi-h-frame) · [Four-way feed](#step-63--feed-the-four-inner-yagis) · [Expand to eight](#step-64--extend-the-frame-to-eight-yagis) · [Packing](#step-65--packing)

[Tube dimensions](../CAD/aluminum_pipe/README.md#modular-h-frame-for-four-or-eight-yagis) · [Jig setup](../CAD/3d_print/drilling_jig/README.md#modular-spreader) · [Assembly models](../CAD/assembly/README.md#english) · [Original 1450 mm frame and jigs](./legacy-h-frame/README.md)

![Four 14-element Yagis on the two inner columns](../images/h_frame/array-4.png)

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
* 1/4″-20 UNC tap for a blind hole and thin-wall 8 mm socket (outside diameter up to 13.7 mm)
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

For the H-frame print the following set once. It serves both sizes. [Captive center clamp](../CAD/3d_print/power_divider_mount/CAPTIVE.md#english) · [spreader_drill_jig_modular.step](../CAD/3d_print/drilling_jig/spreader_drill_jig_modular.step) · [mast_drill_jig_hinge_modular.step](../CAD/3d_print/drilling_jig/mast_drill_jig_hinge_modular.step) · [mast_drill_jig_pin.step](../CAD/3d_print/drilling_jig/mast_drill_jig_pin.step)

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
| **Adapters** | `boom_sleeve.step` | 25x25x2.5mm Square Tube | 8 halves | Cut 25mm lengths. Split each lengthwise and trim to the STEP profile to make two U-shaped halves, each with a Ø5.2mm hole. Use two halves per T-connector. |

##### Modular H-frame

[Tube dimensions](../CAD/aluminum_pipe/README.md#modular-h-frame-for-four-or-eight-yagis) · [Jig setup](../CAD/3d_print/drilling_jig/README.md#modular-spreader) · [Assembly models](../CAD/assembly/README.md#english) · [Original 1450 mm frame and jigs](./legacy-h-frame/README.md)

| Part | Square tube × length (mm) | For four | Add for eight | Drilling jig |
|---|---|---|---|---|
| [Center tube](../CAD/aluminum_pipe/stacking_horizontal_spreader_center.step) | 30×30×1 × 188 | 1 | 0 | [Spreader](../CAD/3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [Inner segment](../CAD/aluminum_pipe/stacking_horizontal_spreader_inner.step) | 30×30×1 × 1016 | 2 | 0 | [Spreader](../CAD/3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [Outer segment](../CAD/aluminum_pipe/stacking_horizontal_spreader_outer.step) | 30×30×1 × 1016 | 0 | 2 | [Spreader](../CAD/3d_print/drilling_jig/spreader_drill_jig_modular.step) |
| [Mast](../CAD/aluminum_pipe/stacking_vertical_mast_modular.step) | 25×25×1 × 650 | 4 | 4 | [Hinge](../CAD/3d_print/drilling_jig/mast_drill_jig_hinge_modular.step) · [Button](../CAD/3d_print/drilling_jig/mast_drill_jig_pin.step) |

**Trial joint before cutting.** Fit the actual coupler, M8×40 lever and two offcuts together. With a 100 mm coupler, the drawing assumes 78 mm between side holes, 33 mm from each hole to its tube end and a 12 mm gap. Each tube enters 44 mm. If the coupler stops at 43 mm, the gap becomes 14 mm. Check the hole pitch, tube lengths and column spacing again before using the 33 mm stop.

Use a 5.2×12×15 mm steel bushing. Drill one wall from the outside. Remove the bushing and flip the jig and tube together through 180° without releasing the jaws. Secure the assembly and drill the opposite wall. For the hinge faces rotate the bare tube 90° relative to the coupling holes.

![Coupler stop, inner hinge datum window, outer hinge stop](../images/h_frame/spreader-drilling.png)

1. **Left, joint.** Use stop 33 and drill only the center position on both sides. Do this at both ends of the center and inner tubes and only at the inboard end of each outer tube.
2. **Middle, inner hinge.** Remove the stop. Mark 419.5 mm from the outboard end and align the line with the two points of the diamond. The 32.5 end of the jig points outboard. Drill the five positions on each face.
3. **Right, outer hinge.** Seat the free end against stop 32.5. Drill the same five positions on each face.

![Three hinge holes and one button hole at opposite ends of the same mast](../images/h_frame/mast-drilling.png)

Use the same two opposite faces for both ends of each 25 mm mast. At the hinge end drill two Ø5.2 mm holes 8 mm from the end, 7 mm either side of the centerline, and a third on the centerline at **29 mm**. The Ø6 mm button hole is centered 13 mm from the other end. Use the 6×12×15 mm bushing for the button. Deburr all holes.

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

For the 5 mm gap shown in this assembly, use the optional pair. The parts with the `_5mm` suffix have 2.5 mm shoulders. The original parts have 3.4 mm shoulders, totaling 6.8 mm. Keep the pairs separate and check both joints before riveting.

![Male and female caps entering the matching tubes and a section through the joint](../images/h_frame/boom-joint.png)

1.  **Line up the sections.** Lay them end to end with the element holes facing up. The 13.5mm pitch end of the middle section meets the rear section. Its 10mm pitch end meets the front section.
2.  **Fit the end caps.** Use one pair of [locating caps](../CAD/3d_print/boom_hinge/README.md#english) per joint. Insert the shank of `front` into the tube end facing forward and `rear` into the facing end of the next tube. The part that fits inside the tube is an 18x18mm square shank, 6mm long. The projection seats in the recess when the boom is straight.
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

![Bolt through element, mount and boom, wing nut underneath](../images/h_frame/element-mount.png)

1.  **Position the clip.** Fit `element_mount` over the boom with the operating groove perpendicular to it. Seat the labeled element in the groove. Align its center hole with the clip and the Ø3.3mm hole in the boom.
2.  **Secure the element.** Pass the partially threaded M3x40 screw through from the element side and fit the wing nut on the opposite face of the boom. Repeat for all 52 parasitic elements.
3.  **Fit the feed box.** Position the feed box on the boom with the N-type socket facing D12 and both arms bent towards the reflector. Pass the mounting screw through the **144.5mm** hole and secure it with the remaining wing nut. Measured along the boom, the centers of both tips should be **128mm** from the rear end (144.5 − 16.5).
4.  **Check the folded position.** Remove the feed box wing nut and lift off the feed box with both driven element arms attached. Loosen the wing nut on each parasitic element just enough to lift it out of its operating groove. Rotate the element into the angled storage groove and retighten by hand. Check the clearance between elements, especially where the reflector, D1 and D2 pass neighboring clips and screw heads. For operation, return the elements to their operating grooves before refitting the feed box.

![N socket facing forward and center-conductor marks on the left in both rows viewed from the rear](../images/h_frame/feed-orientation.png)

---

## 6. Part 4: Final Assembly

### Step 6.1 — The four-Yagi H-frame

Build the center two columns first. The diagrams show the orientation of the hardware. Check purchased parts against your own samples.

#### Center clamp and tripod plate

![Square nuts, four spring-loaded thumb screws and the retaining locknuts below](../images/h_frame/captive-clamp.png)

Only the two pairs of side holes belong in the center tube. The tripod thread goes in the lower printed jaw. The M5 screws pass beside the tube.

1. **Before riveting the couplers**, tap the 20 mm deep bottom hole 1/4″-20 UNC. Slide four M5 square nuts in from the ends. Center the lower jaw on the 188 mm tube. Leave 64 mm between each jaw edge and the corresponding cut end.
2. Put one WL10-20 spring in each seat. Point the upper stop toward D12. Pass the four M5×50 thumb screws through the springs and tighten in stages across the diagonals.
3. Hold each screw still and fit an M5 locknut from below, nylon end out. Leave about 2 mm of thread exposed. Check three free turns on the bench, then retighten. Fit the plate with **one 1/4″-20 UNC screw**. Check clearance at the four tips and the available thread depth.

[Captive center clamp](../CAD/3d_print/power_divider_mount/CAPTIVE.md#english) · [Corner test piece](../CAD/3d_print/power_divider_mount/captive_fit.step)

![Single plate screw and two couplers fixed to the short tube](../images/h_frame/tripod-plate.png)

#### Couplers and inner segments

Put one coupler on each end of the center tube. On the fixed half set one Ø5 mm blind rivet through each sidewall, four rivets in all. Select the grip range for the measured stack. The far half of each coupler and **both ends of both inner tubes** remain removable.

![Two opposite rivets on the fixed end, sliding end and screw through the gap](../images/h_frame/coupler.png)

The M8×40 lever screw crosses the **12 mm space between the tube ends**. Trial-fit an inner segment. Align the side holes on the sliding end and turn the lever to clamp. The screw stays clear of the tubes. Index the handle outward and check that the tube cannot slide or twist.

#### Hinges and masts

Use two left and two right 90° folding hinges. Place one above and one below each inner segment. Check that the arms fold inward and lock at 90°. The two leaves are shown separately to expose the holes. Keep the hinge intact.

![Five rivets on the spreader, three on the mast and the hinge release](../images/h_frame/hinge.png)

Set **five M5×6 blind rivets in the spreader and three in the mast** for each hinge, 32 total. Use the three holes on the face touching the moving leaf. Leave the holes in the other wall empty. Keep the release and spring free. Fit a V-spring at the other end of each mast and check the button in the Ø6 mm hole.

![Slide both inner segments into the central couplers and unfold the four masts](../images/h_frame/inner-frame.png)

With both sides supported, insert the inner tubes with their five-hole groups nearer the outer ends. Align and lock the couplers, unfold all four masts and check the latches. The spreader spans **2244 mm**. The mast axes are **1415 mm** apart. Check retention and tripod clearance at low height with an independent safety tether before adding the antennas.

### Step 6.2: Mounting the Yagis on the H-Frame

![Two half-sleeves, T-connector, spring button and wing fastener](../images/h_frame/boom-socket.png)

1.  **Trial-fit the T-connectors.** Use two `boom_sleeve` halves around each 20mm boom to fit a 25x25mm T-connector. With all the elements and feed boxes fitted, check the balance. Mark each connector center at the same distance from the rear end of its boom. The model places each T center 1438.5 mm from the rear cut face. Confirm the balance and the fit of the two M5×8 rivets on the actual sleeve and connector before drilling. These fitting holes are not predrilled in the boom STEP.
2.  **Mount the booms.** Fit the two Yagis with L boxes upright. Rotate each Yagi with an R box 180° about the boom axis. Support the boom, depress the button at the end of the mast and slide on the T-connector. Check that the button springs out to retain the connector. Tighten the M6x30 wing bolt and M6 wing nut.
3.  **Check retention.** Keep the boom supported. Loosen the wing bolt slightly, check that the button stops the connector from sliding off, then retighten. To remove the boom, support it, loosen the bolt and depress the button before sliding the connector off.
4.  **Check alignment.** The four booms should be parallel with all D12s pointing the same way. Corresponding elements should line up in the same plane across the array.
5.  **Verify feed polarity.** Before connecting the phasing lines, stand behind the reflectors and look towards D12. Check the center conductor marks from Step 5.1 on each Yagi. **All four marks should be to the left of their respective booms.**

In this layout the two L feed boxes go on the top row and the inverted R boxes on the bottom row. The boom axes are 1506 mm apart vertically.

![Two upright Yagis above the spreader and two inverted below](../images/h_frame/mount-yagis.png)

### Step 6.3 — Feed the four inner Yagis

Place the divider on the front and rear seats of the [center clamp](../CAD/3d_print/power_divider_mount/README.md#english), parallel to the booms and with its shoulder against the stop. Secure it with spring clips or straps. Viewed from the reflectors towards D12, the four branch jacks form an X, each pointing towards its Yagi. The common N jack faces the reflectors.

![Press the divider into the clips and seat the shoulder against the stop](../images/h_frame/divider-clips.png)

For an equal-split, in-phase four-way power divider, use four [phasing lines](https://dg7ybn.de/Phasing/Phasing.htm) of equal electrical length. The short coax sections from Step 4.1 are already part of the feed boxes.

![Rear view of the four phasing lines and the X pattern of the four branch ports](../images/h_frame/four-way.png)

1.  **Prepare the lines.** Measure the longest cable route from the divider to a feed box. Allow for connectors and movement of the tripod head. Make all four lines from the same reel of coax with matching terminations.
2.  **Compare phase.** Use a two-port VNA with the same calibration for all four lines. Measure S21 phase at 432MHz. Use one line as the reference. The phase difference for each of the other three should be close to 0°.
3.  **Connect the array.** Connect each phasing line to its feed box's N-type socket. Run it forward along the boom to the H-frame, then along the frame to a separate branch port on the power divider. Secure the lines clear of hinges, latches and retaining buttons.
4.  **Check the assembly.** Move the tripod head slowly through its range. Check cable slack and ground clearance at the rear of the booms. Measure SWR across the operating band at the common port of the divider. Disconnect the VNA and connect the main feedline.

### Step 6.4 — Extend the frame to eight Yagis

The green parts form the two outer columns. Keep the three inner spreader pieces and their four masts. With the array down and supported, remove the cables, divider and antennas before extending the frame.

![Attach the two green extensions to the free ends of the inner tubes](../images/h_frame/outer-frame.png)

1. **Build two outer sections.** On the inner end of each 1016 mm outer tube, rivet one coupler with two opposite rivets. The open end faces inward. Use four more hinges, two of each hand, and four more masts. The five-plus-three pattern in Step 6.1 takes another 32 rivets.
2. **Join the sections.** Slip each outer coupler over the bare end of its inner tube. Align the holes, check both 12 mm gaps and clamp the levers. Unfold the masts. The span is **4300 mm**, with **1415 mm** between adjacent columns and **1506 mm** between upper and lower boom axes.
3. **Fit the Yagis.** Make four more Yagis, two with L boxes and two with R boxes. Follow Step 6.2. The four upper Yagis are upright and the four lower ones inverted. Check parallel alignment and all eight center-conductor marks from the reflector end.

![Eight Yagis with the two outer columns in green](../images/h_frame/array-8.png)

**Eight-way feed requirement.** All eight driven elements need the same polarity and phase. Compare the complete paths from a common reference to the eight feed points at 432 MHz, including the divider network and cables. Step 6.3 shows only the four-way feed. No eight-way network or wiring diagram is specified here.

The load capacity of the extended assembly has not been verified. Check the frame, mounting plate, head and support for the complete load, balance and clearance before raising it.

### Step 6.5 — Packing

Support the frame and take off the cables, divider and Yagis. Remove the two outer sections first if fitted. Release the center levers and withdraw both inner tubes. Only then release each hinge and fold the mast toward the center. The center clamp and both couplers stay on the short tube. The two end couplers stay on the outer sections.

![Folded inner and outer segments and center module with both couplers retained](../images/h_frame/stow.png)
