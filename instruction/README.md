# Antenna Fabrication and Assembly Guide

## 1. Introduction

The modular H-frame is the default. Steps 3–6.3 build and feed the four inner Yagis. Step 6.4 adds the two outer columns for eight.

[Feed box wiring](#wiring-the-feed-boxes) · [Boom joints](#step-52-yagi-boom-assembly-hinges--latches) · [Folding one Yagi](#packing-one-yagi) · [Mounting the Yagis](#step-62-mounting-the-yagis-on-the-h-frame)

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

**Two different cable lengths are involved.** Each feed box takes a short section of SVY-50-3 coax, **three quarters of a guided wavelength** long. End A connects to the N-type socket, B to the arms. The four 50 Ω phasing lines between the divider and the boxes are cut to suit the longest route and phase-matched in [Step 6.3](#step-63--feed-the-four-inner-yagis).

From the center out, the cable has **one center conductor, a dielectric, a braided shield and an insulating outer jacket**. The upper lead in the right-hand view is the braid twisted into a pigtail.

![Coax cross section, stepped cutaway and the braid gathered to one side of the insulated center conductor](../images/h_frame/feed-coax.png)

#### Measure the short section between the ends of the shield

1. **Calculate a starting length.** The [DG7YBN GTV 70-14m design](https://dg7ybn.de/432MHz/GTV70_14.htm) uses three quarter wavelengths in the cable. Use the velocity factor VF of your reel at the operating frequency. With f in MHz and L in millimeters, `L = 0.75 × 299792.458 × VF / f`. At 432 MHz with VF = 0.66, one guided wavelength is about 458.0 mm. **Three quarters is about 343.5 mm**, a one-way phase lag of 270°.
2. **Tune a separate sample from the same reel.** Perform an open, short and load calibration on one VNA port. Move the reference plane to the near end of the sample shield, accounting for adapter and fixture delay. Cut the far end square and leave it open with no contact between center and braid. Sweep, for example, from 100 to 500 MHz. On an impedance or Smith chart, find the low-resistance points where reactance crosses zero. The first should be near 144 MHz. **Tune the second to 432 MHz.** Do not look for a minimum in SWR.
3. **Transfer the result to the four blanks.** If the second crossing is below 432 MHz, the sample is long. Trim the open end a little at a time and recheck. If it is above target, use a longer sample. Estimate the new length by multiplying the sample length by the measured frequency and dividing by the target frequency. A 350 mm sample with a second crossing at 424 MHz gives about 343.5 mm. Approach that estimate in small cuts.

![Green spans the intact shield. The two orange dimensions are the end preparation allowances.](../images/h_frame/feed-length.png)

**Measure the green span from the end of the braid at the N socket to the point where the braid separates at B.** On an offcut, prepare each end for your actual parts. Measure from the original cut faces to those two marks. **Blank length = tuned shield length + A allowance + B allowance + trimming margin.** If the two allowances total 24 mm, start with 367.5 mm plus the margin. The drawing is shortened for clarity. Count the stripping allowances only once.

To estimate this reel’s VF, multiply 4 by the sample length in mm and the frequency of the second low-resistance crossing in MHz, then divide by (3 × 299792.458).

> **Cut and mark only.** Leave both ends of the four blanks intact. Fit the socket at A first when [wiring the feed boxes](#wiring-the-feed-boxes). The test sample has no allowance at its open end. If you can calibrate only to the N mating face, connector delay remains in the reading. Use that setup for relative comparisons only.

[DG7YBN on practical trimming](https://dg7ybn.de/Building/Building.htm) · [Open-circuit impedance test](https://practicalantennas.com/measurements/measuring-feedline/measure-velocity/). A 3/4-wave line and a 1/4-wave line give the same ideal impedance transformation but differ by 180° in transmission phase. Use the same length in all four boxes. The original design also uses a ground connection at the N socket and ferrite near the feed point. Length alone does not establish common-mode suppression in a printed box.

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

> **Fit the N-type socket to A first. Keep B intact until it has passed through the housing and ferrite sleeve and back into the front cover.** The ring lugs will not fit through the 5 mm rear hole or the 5.5 mm top hole.

Use one piece of coax per box. **End A connects to the N-type socket and end B to the two driven-element arms.** The front cover carries the socket and faces D12. The rear cover faces the reflector. Cable layers, loop shape and lug profiles are schematic.

![Exploded feed box and assembled unit with the N-type socket, ferrite sleeve and external loop](../images/h_frame/feed-box.png)

##### Prepare the printed parts and inserts

1. Identify the four [printed parts](../CAD/3d_print/feed_box/README.md#english). Clear the through holes and counterbores. Test a coax offcut in the front cover’s top hole and the rear exit hole. The rear hole is the tightest.
2. Fit **ten M3×4×5 heat-set brass inserts** per box. Fit three in the dark blue front cover `feed_box_front`, one in each side and one in the bottom of the orange T-shaped `feed_box_isolator`, and four in the green rear cover `feed_box_rear`. The light blue center frame `feed_box_middle` takes none. Let the inserts cool, test the threads and remove any raised plastic.

![Three front inserts, three in the T-shaped isolator including the bottom one, and four rear inserts](../images/h_frame/feed-inserts.png)

##### Terminate A at the N-type socket

3. Take the coax from [Step 4.1](#step-41-coaxial-feedlines). **Slide the socket’s crimp ferrule over A first** and move it back onto the intact jacket. Strip A to the dimensions specified for your socket.
4. Solder the center conductor to the center contact. Spread the braid over the crimp barrel of the outer contact, slide the ferrule forward and crimp it. Check for stray strands touching the center conductor. Leave B unstripped.

![Slide the ferrule back, fit the N-type socket and crimp the braid to the outer contact](../images/h_frame/feed-n-socket.png)

##### Thread B through the housing and back into the front cover

5. **Front cover.** Slip the O-ring over B and slide it up to the flange at A. Feed B through the 12 mm hole from the flange side. Leave the socket outside and the flange loose.
6. **Center frame.** Align the two large holes. Pass B through the 12 mm hole in the frame with its semicircular grooves facing the rear cover.
7. **Rear cover.** Enter the counterbore on the grooved face and exit through the 5 mm hole at the back. Keep all three housing parts free to slide along the coax.

![The coax runs from the socket at right through the front cover, center frame and rear cover. Sections show the cable layers and rear exit.](../images/h_frame/feed-through.png)

8. **Ferrite sleeve.** Loop B up outside the box. Pass the entire jacketed coax once through the bore of one [Fair-Rite 2631540002 ferrite sleeve](https://fair-rite.com/product/round-cable-emi-suppression-cores-2631540002/). Keep the sleeve outside the box. Its nominal bore is 6.35 mm, outside diameter 14.3 mm and length 28.6 mm.
9. **Top hole.** Return B through the same front cover, this time down through the 5.5 mm hole on top. Pull B out of the rectangular recess on the inside. Leave enough free cable for stripping and crimping. The close-up at right omits the external loop.

![One continuous cable loops through the ferrite sleeve and back down through the top hole. The right view shows the wiring recess.](../images/h_frame/feed-return.png)

> **Trace the route before crimping.** N-type socket → O-ring → front cover bore → center frame bore → rear exit → external loop → ferrite sleeve → top hole → wiring recess. If you missed a part, pull B back and rethread it now.

##### Strip B and crimp the two ring lugs

10. Remove about **15 mm of the outer jacket only**. Expose the braid all the way around, leaving the white dielectric intact.
11. Ease the braid off the dielectric, gather it to one side and twist it into a single pigtail. Then strip about **5 to 10 mm** of dielectric from the tip of the center conductor to suit the lug barrel. Keep the insulation intact where the leads separate.
12. Crimp one **RNB-1.25-4 ring lug** onto the center conductor and one onto the twisted braid. Tug each lug gently to check the crimp and tuck in any loose strands.

![Remove the jacket, gather the braid, strip the center conductor tip and crimp the two lugs separately](../images/h_frame/feed-lugs.png)

##### Fit the isolator, arms and center frame

13. Insert one M3×40 socket head screw down through the recess on top of the isolator. Tighten it through the bottom insert with its threaded end projecting down. **Both side inserts face the rear cover.** The close-up below shows just the straight inner ends.

![Mounting screw inserted from above and tubes slid onto the hexagonal ends, with both inserts visible from the rear](../images/h_frame/feed-arms.png)

14. **Sweep both tips towards the rear cover and reflector, away from the N socket.** Slide the short straight ends onto the hexagonal spigots and align the holes. Leave **8 mm** between the inner ends. In the top view below, the dark blue front cover and socket are at the top, the green rear cover at the bottom. Both tip centers must sit **16.5 mm** behind the axis of the straight inner sections. L and R boxes use the same sweep.

![Full span at step 14. Green points towards the socket and D12. Both orange arrows point back towards the reflector, 16.5 mm behind the dashed datum.](../images/h_frame/feed-sweep.png)

**Check both tips before fastening.** The gray dashed line extends the straight inner sections. Both arms must lie in one plane and both tips on the orange-arrow side. If one tip points forward, turn that arm 180° about its straight section and align the holes again. The 8.10 mm diagonal of the hexagon gives about 0.05 mm radial interference in the 8.00 mm bore. Do not pull the holes into line with the screws.

15. Seat the arms in the semicircular grooves of the center frame. Center the isolator and drop the screw into the half-round slot at the bottom. Each front window should expose one tube hole. **Leave the rear cover loose on the coax.**

![Seat the arms from the rear. The right view shows the inserts and screw tips after fastening.](../images/h_frame/feed-cradle.png)

##### Mark the center-conductor arm before turning the box around

16. **Look from the rear with the screw pointing down.** Hold all four boxes this way. Make two L and two R boxes. Use **one orange-red band for the center conductor and two blue bands for the braid**. Follow the marks when you turn the assembly around. Left and right reverse on the socket side.

| Box | Rear view | Socket view | Installation |
|:---|:---|:---|:---|
| L (standard) | Center left, braid right | Braid left, center right | Top, upright |
| R (mirrored) | Braid left, center right | Center left, braid right | Bottom, roll 180° about boom |

![Rear view. The L box above stays upright and the R box below rolls 180° with the boom. Both finish with the single band on the left.](../images/h_frame/feed-polarity.png)

> **Swapping the leads on one dipole reverses its phase by 180°.** The left column shows the bench markings. The right column shows the installed boxes as seen from the reflector towards D12. All four must have **center left, braid right**. Using L wiring for the lower row as well would put the rows in opposition after rotation. Equal fields would cancel straight ahead, even with good SWR. Correct the wiring before trimming any phasing line. [Feeding dipoles in phase](https://dg7ybn.de/Phasing/Phasing.htm)

##### Fasten the lugs through the front windows

17. Move the front cover aside. Working from the socket side, place the center-conductor lug against the marked arm. Pass an M3×8 button head screw through the lug, the front tube wall and the small hole in the isolator. Thread it into the insert on the rear side.
18. Use the other M3×8 screw to attach the braid lug to the opposite arm. Turn both crimp barrels in towards the recess. Keep the lugs and loose strands clear of one another and of the mounting screw.

![Screw and lug alignment at left, with the finished L box connections viewed from the socket side at right](../images/h_frame/feed-terminals.png)

**Viewed from the N socket, L is shown at left and R at right.** Orange arrows identify the lugs connected to the single conductor inside the white dielectric. Blue arrows identify the braid lugs. Check the marks with a multimeter before closing the covers.

![Socket side. Center conductor on the right for L and on the left for R. The braid goes to the opposite arm.](../images/h_frame/feed-lr.png)

The cross section shows the front cover at the bottom and the rear cover at the top. The 10 mm tube has only 0.1 mm radial clearance in the 10.2 mm rear groove. Keep both lugs and screw heads in the front windows.

![Section through the terminal screws showing the heads at the front and threaded ends in the rear inserts](../images/h_frame/feed-section.png)

##### Close, fasten and test

19. Gently draw the slack out through the top hole. Tuck the two terminations into the rectangular recess. Seat the long grooves in the rear cover against the arms, with the mounting screw projecting through the split hole at the bottom. Press the covers together by hand and check for pinched wires.
20. **Three screws from the rear.** Start three M3×24 screws through the rear cover and center frame into the front inserts. Leave them loose enough to align the flange.
21. **Four screws from the flange.** Seat the O-ring fully in its groove in the front cover. Bring the socket into place. Run four M3×24 screws through the flange, front cover and center frame into the rear inserts.

![Three screws enter from the rear and four through the socket flange, with the O-ring between the flange and front cover](../images/h_frame/feed-closure.png)

22. Tighten the flange screws gradually in a diagonal pattern, then tighten the three rear screws. Flange thickness affects thread engagement. Check that the screws have not bottomed out and the seams sit flush.

![Locations of the three rear and four flange screw heads, with the external loop and sleeve omitted for clarity](../images/h_frame/feed-screws.png)

23. Dress the external loop and slide the ferrite sleeve away from the top hole to expose the rim. With the external feedline disconnected, use a multimeter to check **continuity from the center contact to the marked arm, continuity from the socket body to the opposite arm, and isolation between arms**. Label the box L or R and keep the center-conductor mark on the arm.

##### Seal both seams and all four openings

**Tighten all seven screws and check continuity and polarity before sealing.** Clean and dry the joints and openings. Gold shows the waterproof silicone sealant. Orange arrows point to the empty grooves.

**Two housing seams.** At each cover, the chamfer meets the straight edge of the center frame to form an external V-groove. Press sealant into both grooves, front to frame and frame to rear. Smooth each bead and check the corners for gaps.

![Left, the two seams with the cable loop and ferrite omitted. Right, the empty grooves above and the filled sections below](../images/h_frame/feed-seal.png)

**Four openings, one continuous bead around each.** Fill the chamfer so the silicone contacts both the housing and the cable jacket or tube.

* **Upper left, coax exit.** Seal all the way around the coax jacket where it leaves the 5 mm hole in the green rear cover.
* **Upper right, coax return.** Keep the ferrite clear. Seal around the jacket where it re-enters the dark blue front cover through the 5.5 mm top hole.
* **Bottom row, both driven-element arms.** Fill the annular chamfer around each 10 mm tube where the center frame and rear cover clamp it. Check the hidden side of each tube and the points where each bead joins the housing seam.

![Rear coax exit at upper left, top return at upper right and the two arm entries below. Gold marks all four beads](../images/h_frame/feed-seal-ports.png)

Check both seams and all four beads for gaps. The O-ring still seals the N-type flange. Let the silicone cure fully as directed, then slide the ferrite back near the top hole without pressing on the bead.

![Side, rear and front views of the finished cable loop, sleeve and socket](../images/h_frame/feed-finished.png)

After assembling the boom, complete steps 24 and 25 in [Step 5.3](#mount-the-feed-box-and-check-polarity).

---

### Step 5.2: Yagi Boom Assembly (Hinges & Latches)

The reflector is at the rear and D12 at the front. Each boom consists of three sections joined at two folding joints.

| Boom section | Tube length | Rear end side-hole pitch | Front end side-hole pitch |
|:---|---:|:---:|:---:|
| `yagi_boom_rear.step` | 997.5mm | — | 10mm |
| `yagi_boom_middle.step` | 895mm | 13.5mm | 10mm |
| `yagi_boom_front.step` | 997.5mm | 13.5mm | — |

**Rivet the hinges, latch and catch first. Insert the printed end caps afterwards.** The pivot axes of the two joints belong on opposite sides of the boom so that all three sections can fold side by side.

#### Lay out the boom sections

Lay the rear (blue), middle (gray) and front (green) tubes in line with the element holes facing up. The end of the middle tube with a 13.5 mm side-hole pitch goes to the rear section. The end with a 10 mm pitch goes to the front section. The orange dots mark the pivots. The curved arrows show the folding directions.

![The rear and front sections swing towards opposite sides of the middle section](../images/h_frame/boom-handing.png)

The assembly model uses two **5 mm** gaps for an overall length of **2900 mm**. Mate one pair of [end caps](../CAD/3d_print/boom_hinge/README.md#english) outside the tubes and measure the combined shoulder thickness. The `_5mm` trial pair has two 2.5 mm shoulders. The original pair has two 3.4 mm shoulders, totaling 6.8 mm. Keep the sizes separate. Check the gaps and hole positions against the actual hardware with the tube ends empty.

#### Align and rivet the hardware

Each joint takes two 20 mm iron gooseneck hinges, one small double-spring toggle latch without a lock hole and an A320B-0-2 catch. The pitches below are center distances between holes on the same tube. The drawings approximate the hardware using the tube holes and the shape of the original fittings. Check the fit with your parts before riveting.

| Mounting face and part | Hole pitch | M4×5 round-head blind rivets per joint |
|:---|:---|:---|
| One hinge on the element face and one underneath | 17.5 mm per leaf | 4 on top, 4 underneath |
| Opposite the pivots, catch at the front end of the rear or middle tube | 10 mm | 2 |
| On the same face, latch base at the rear end of the middle or front tube | 13.5 mm | 2 |

![Hinges and latch aligned with empty tube ends. At right, rivets on the top, latch side and underside](../images/h_frame/boom-joint-hardware.png)

1. Support both tubes in line and temporarily hold the hardware in place. **At each joint, the upper and lower pins must share one axis on the same side.** Check that the crossbar can engage the catch. Trial-fold both joints to bring the tubes alongside one another. Straighten the boom and recheck both gaps.
2. Set two rivets in each hinge leaf. Swing the lever and spring bail clear of both mounting holes. Rivet the catch and latch base on the side opposite the pins. Leave the unused side holes on the pin side empty. The middle view on the right hides the lever and springs to show the base holes. Leave the latch assembled.
3. Allow **12 rivets per joint**, 24 per boom, 96 for four Yagis or 192 for eight. Check that the hinges and latches move freely. Remove any loose mandrels and swarf.

#### Insert the printed caps

With all rivets set, release the latch and fold the tubes side by side to expose both ends. Fit `boom_hinge_cap_front` (blue projection) to the forward-facing end carrying the catch. Fit `boom_hinge_cap_rear` (orange recess) to the rear-facing end carrying the latch. For the 5 mm pair, both filenames end in `_5mm`.

![Fold the riveted tubes together, insert the two caps and seat both shoulders against the ends](../images/h_frame/boom-joint.png)

Push each 18×18 mm square shank 6 mm into the tube until the shoulder sits flush. If it stops short, check for burrs or a protruding rivet tail. Never use the latch to force the caps home. [Section through the caps and rivets](../CAD/3d_print/boom_hinge/README.md#english)

#### Engage the catch and close the latch

![Top row, engage the crossbar. Bottom row, straighten the tubes and press the lever towards the boom](../images/h_frame/boom-toggle.png)

1. **Hook the crossbar.** Keep the tubes slightly angled as in the top row. Raise the lever, pass the crossbar between the springs over the lip and seat it in the catch.
2. **Close the lever.** Support the tubes as you straighten them. Guide the projection into the recess, then press the lever towards the tube as shown in the bottom row. Check that the bar stays in the catch and both springs pull evenly.
3. **Check both joints.** The boom should be straight, the shoulders seated and the locked joints free of play. Measure both gaps between the aluminum cut faces with calipers. To release, support the tubes, lift the lever, unhook the bar and fold towards the pins.

![Hinge and latch faces of the closed joint and both caps exposed after folding](../images/h_frame/boom-joint-installed.png)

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

#### Mount the feed box and check polarity

Continue from step 23 of [Wiring the Feed Boxes](#wiring-the-feed-boxes).

24. Seat the bottom channel of the feed box over the boom, with the N-type socket towards D12 and the arms bent towards the reflector. Pass the mounting screw through the hole **144.5 mm** from the rear end of the boom and secure it with an M3 wing nut. The tips sweep back 16.5 mm, placing both end-face centers **128 mm** from the rear end (144.5 − 16.5).

![Mounting screw through the boom with the wing nut on the opposite side](../images/h_frame/feed-mount.png)

25. Fit L boxes upright on the upper row and rotate R boxes 180° about their booms on the lower row. Looking from the reflector towards D12, **every center-conductor mark should be to the left of its boom**. At left, the green arrow points towards D12 and the orange arrows towards the reflector. At right, the orange-red band marks the center-conductor arm and the blue band marks the braid arm.

![Top view of the arms swept towards the reflector and rear views of both rows with the center-conductor marks on the left](../images/h_frame/feed-orientation.png)

#### Packing one Yagi

1. Disconnect the feed line and support the boom as you remove it from the mast. Leave the T-connector on the middle section. Undo the feed box wing nut and lift off the box with both driven element arms attached.
2. Leave all 13 parasitic elements on their center bolts. Loosen each wing nut, lift the element out of its operating groove, turn it into the angled storage groove and retighten by hand. Turn all elements the same way.

![Lift the element, turn it around the center bolt and lower it into the angled groove](../images/h_frame/element-parking.png)

Check the reflector, D1 and D2 against adjacent clips, bolt heads and elements. If an element rests on another part, stop and check the fit before tightening. Do not use the nut to force it into the groove.

3. Release both latches and unhook the bars. Keep both loose spring bails close to the boom as you fold the rear and front sections onto opposite sides of the middle tube. Check that the bail on the middle section clears the front tube and D11. Watch the tips of D6 and D10, then D7 and D9. If they touch, back off and check the fit. Strap the bundle in two places clear of the joints and clips. For use, straighten and latch the boom, return the elements to their operating grooves, then refit the feed box.

![With the feed box removed, park the 13 elements, fold both ends and secure the bundle with two straps](../images/h_frame/yagi-stow.png)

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

Set **five M5×6 blind rivets in the spreader and three in the mast** for each hinge, 32 total. Use the three holes on the face touching the moving leaf. Leave the holes in the other wall empty. Keep the release and spring free.

**Fit the spring button.** Squeeze the V-spring and insert the bend first into the free end of each mast. Face its single button towards the T-connector hole. Let it snap out through one Ø6 mm hole 13 mm from the end. Press and release it to check that it returns freely.

![Insert the bend first, check how the button sits in one wall and press to test its return](../images/h_frame/spring-button.png)

![Slide both inner segments into the central couplers and unfold the four masts](../images/h_frame/inner-frame.png)

With both sides supported, insert the inner tubes with their five-hole groups nearer the outer ends. Align and lock the couplers, unfold all four masts and check the latches. The spreader spans **2244 mm**. The mast axes are **1415 mm** apart. Check retention and tripod clearance at low height with an independent safety tether before adding the antennas.

### Step 6.2: Mounting the Yagis on the H-Frame

#### Rivet the T-connector to the boom

With the elements and feed box installed, check the balance and mark the same connector center on all four booms. The assembly model places it **1438.5 mm** from the rear cut face. The boom STEP leaves these holes undrilled.

![T-connector plates and half-sleeves on the boom. Each rivet passes through three layers on its own side](../images/h_frame/t-rivets.png)

Place the two `boom_sleeve` halves around the 20 mm boom and fit both plates of the 25×25 mm T-connector over them. Align the actual parts and match-drill the boom. **Set one M5×8 blind rivet from each side through the outer plate, one half-sleeve and the adjacent boom wall.** Both tails form inside the boom. Leave the mast socket open.

#### Seat and lock the mast

![Depress the mast button, slide on the T-connector and tighten the wing fastener once the button pops out](../images/h_frame/boom-socket.png)

1. **Orient the Yagis.** Mount the two with L boxes upright. Rotate both Yagis with R boxes 180° about the boom axis.
2. **Seat the connector.** Fit the M6×30 wing bolt through the middle of the plates and loosely thread on the M6 wing nut. Support the boom, press the mast button and slide the connector onto the mast. Wait for the button to spring out through the plate before tightening the wing fastener.
3. **Check retention.** Support the boom, loosen the bolt slightly and check that the button retains the connector. Retighten the bolt. To remove the Yagi, support it, loosen the bolt, depress the button and slide the boom and connector off the mast together.
4.  **Check alignment.** The four booms should be parallel with all D12s pointing the same way. Corresponding elements should line up in the same plane across the array.
5.  **Verify feed polarity.** Before connecting the phasing lines, stand behind the reflectors and look towards D12. Check the center conductor marks from Step 5.1 on each Yagi. **All four marks should be to the left of their respective booms.**

In this layout the two L feed boxes go on the top row and the inverted R boxes on the bottom row. The boom axes are 1506 mm apart vertically.

![Two upright Yagis above the spreader and two inverted below](../images/h_frame/mount-yagis.png)

### Step 6.3 — Feed the four inner Yagis

Place the divider on the front and rear seats of the [center clamp](../CAD/3d_print/power_divider_mount/README.md#english), parallel to the booms and with its shoulder against the stop. Secure it with spring clips or straps. Viewed from the reflectors towards D12, the four branch jacks form an X, each pointing towards its Yagi. The common N jack faces the reflectors.

![Press the divider into the clips and seat the shoulder against the stop](../images/h_frame/divider-clips.png)

#### Cut and phase-match the four lines

**For an equal-split, in-phase divider with 50 Ω outputs, use four 50 Ω cables of equal electrical length.** Choose the common length to suit the longest route. No half-wave or odd-quarter-wave multiple is required. The 343.5 mm example in [Step 4.1](#step-41-coaxial-feedlines) applies only inside the boxes. If a cable is itself an impedance transformer, follow that network’s design instead. [DG7YBN on array feeds](https://dg7ybn.de/Phasing/Phasing.htm)

![Rear view of the four phasing lines and the X pattern of the four branch ports](../images/h_frame/four-way.png)

1. **Measure all four runs.** Run a cord from each divider output’s mating face along the actual ties on the spreader, mast and boom to the corresponding socket’s mating face. Avoid hinges, latches and spring buttons. Allow for bend radius, plugging in and tripod movement. Use the longest run. The drawing gives a rough centerline route of 707.5 + 753 + (1438.5 − 144.5) = **2754.5 mm** per branch. Use it for stock planning only. Port offsets, bends and connectors change the cut length.
2. **Fit a sample pair of plugs.** Measure the finished distance between mating faces and subtract the original blank length to find the net length added by both plugs. **Initial cut = longest run − net added length + trim margin.** For example, with a 2860 mm run, 30 mm added by the plugs and 20 mm margin, cut four **2850 mm** blanks from one reel. Substitute your measurements.
3. **Fit one plug per cable. Leave the other end square-cut and open.** Number the cables 1–4. Calibrate the VNA and keep adapters, reference planes and cable layout unchanged. Sweep and compare open-end S11 phase slopes or round-trip delays. Choose the electrically shortest line that will still cover the longest route after fitting the second plug as your reference. Trim only lagging lines, a little at a time, and remeasure. Replace any line that is too short.
4. **Fit the remaining plugs and verify.** Use the same plug type and stripping dimensions. Calibrate both ports to the mating faces. Compare unwrapped S21 phase and delay over the operating band. Each line should be **close to 0° relative to the reference at 432 MHz** with similar insertion loss. Matching at one frequency can hide a whole wavelength of difference. Check the sweep.

![Top, an open-end S11 measurement crosses the orange trim section twice. Bottom, S21 traverses the finished cable once.](../images/h_frame/feed-phase-match.png)

**Convert phase difference to excess length.** Rule out whole cycles with a sweep first. At the same frequency, take Δφ as test phase minus reference phase. A negative value means lag. Use the actual phasing cable’s VF in `λg = 299792.458 × VF / f` with f in MHz and λg in millimeters.

| Measurement | Excess length for a lag | Example at 432 MHz, VF = 0.66 |
|:---|:---|:---|
| Open S11, round trip | −Δφ × λg / 720° | −8° means about 5.1 mm long |
| Through S21, one way | −Δφ × λg / 360° | −4° means about 5.1 mm long |

These are two readings of the same error. **Do not add the corrections.** Do not shorten a leading cable. If you must redo a fitted end, allow for the cable consumed by retermination and remeasure. [Keysight on cable phase](https://www.keysight.com/content/dam/keysight/en/doc/gate/application-notes/5992-0604.pdf#page=8) · [Reflection and transmission delays](https://helpfiles.keysight.com/csg/m9485a/tutorials/comparing_the_pna_delay_functions.htm)

5. **Check each complete branch.** If possible, measure from the divider input to the far end of each line with the unused branches terminated in matched 50 Ω loads. If the cables match but the complete paths do not, check the divider and connectors first. Before reconnecting the Yagis, sight towards D12 from the reflectors and check all four center marks are on the left.
6. **Secure and retest.** Connect and secure all four lines. Move the tripod head slowly, checking slack, tangles and rear boom clearance. Check SWR over the operating band at the divider input. Disconnect the VNA and connect the main feedline.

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

[Pack each Yagi separately](#packing-one-yagi) with its T-connector still on the boom.

Support the frame and take off the cables, divider and Yagis. Remove the two outer sections first if fitted. Release the center levers and withdraw both inner tubes. Only then release each hinge and fold the mast toward the center. The center clamp and both couplers stay on the short tube. The two end couplers stay on the outer sections.

![Folded inner and outer segments and center module with both couplers retained](../images/h_frame/stow.png)
