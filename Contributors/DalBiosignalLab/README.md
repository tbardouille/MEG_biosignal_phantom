---
meta:
    author: Tim Bardouille
    topic: MEG Dry Phantom
---

# MEG Biosignal Phantom v3 Build Guide

This guide documents the steps necessary to assemble the MEG Biosignal Phantom v3 and outlines the initial bench testing in the Dalhousie Biosignal Laboratory.

The phantom is a "dry phantom" which is designed based on the principles described in publications by Oyama (2015, 2019) and in Hämäläinen's review (1993). Validation of the earlier "free-wire" prototype is described in Bardouille et al., *Sensors* (2024). The first PCB version of this phantom is documented in phantomVersion1/Build Instructions.

This design consists of 16 sources in total on 8 seperate printed circuit boards (PCBs). Four of the PCBs hold the equivalent current dipole (ECD) sources (3 sources per PCB), while the remaining four PCBs hold a single head position indicator (HPI) source each. 

## Contents
- Overview
- Part 1: Building the driver
- Part 2: Phantom frame and custom PCB Assembly
- Part 3: Phantom Mount Build
- Part 4: Data collection and analysis
- References

## Overview
The phantom has two types of sources:
- **ECD coils:** Short, straight wire segments on the ECD PCBs. Current runs along one long edge of a narrow triangle, across the short edge (the wire segment), and back along the other long edge. The fields from the two long edges largely cancel because their currents are anti-parallel, leaving only the field from the short segment.
- **HPI coils:** Small loops on the HPI PCBs, modelled as magnetic dipoles. Localizing the four HPI coils gives the transform between the helmet and phantom coordinate frames. 

| **PCB Type** | **Quantity** | **Sources**|
| --- | --- | --- |
| Current dipole PCB | 4 | 3 dipoles each, 12 total |
| HPI PCB | 4 | 1 coils each, 4 total |
| **Total Sources** | | **16** |

The build has two main parts:
1. **The driver:** An Arduino Uno R3 with three stacked Donders current-driver shields. Each shield holds one 8-channel DAC7578 module. The driver generates sinusoidal currents with characteristics that may be specified.
2. **The phantom frame, PCBs, and wiring:** A 3D printed frame that holds the ECD and HPI PCBs are connected to the drivers via twisted pairs of non-magnetic wire. These wires connect each PCB source to a male-end ribbon cable connector which connects to the ribbon cable which is attached to the drivers.

This guide also contains the steps taken to build a phantom mount specific for our MEG system and the method we followed for creating signals in the phantom, collecting the data, and analyzing the results.

## 1. Building the Driver
### 1.1 Design files and materials

Use the [Donders contribution directory](https://github.com/tbardouille/MEG_biosignal_phantom/tree/main/Contributors/Donders) for the current-driver design, gerber files, and parts list. **Record the exact design revision or Git commit used for each build.**

| Item | Quantity | Notes |
| --- | --- | --- |
| Arduino Uno R3 | 1 | Controller |
| Donders Arduino current-driver PCB v1.1 | 3 | Confirm the revision printed on each PCB |
| Adafruit DAC7578 8-channel breakout | 3 | One module per shield |
| Shield components and stacking headers | As specified by the v1.1 design | Follow the design-specific parts list and schematic |
| Phantom frame and ECD PCBs | As specified by the head design | Already assembled at the start of this work |
| USB cable and computer | 1 each | Firmware upload and serial output |
| Soldering equipment and inspection tools | As required | Include a multimeter for continuity checks |
| Oscilloscope and suitable test load | As required | For checking output waveforms and current |

Do not substitute the component list from the previous relay-based phantom driver. This build uses DAC7578 shields.

<img width="914" height="514" alt="assembled-shields" src="https://github.com/user-attachments/assets/e58be182-5a72-474a-aeb9-49e6dfb0983a" />

*Assembled current-driver shields*

Once you get all the components of the driver, dry fit one shield and compare it to the photo above to ensure accurate assembly. Please follow the next steps before soldering.

### 1.2 Set the DAC addresses before mounting the modules

All shield's share the Arduino's I²C bus. Each DAC7578 needs a different address so the firmware can communicate with each shield independently. 

The AD0 solder jumper is on the underside of the Adafruit DAC7578 breakout. Configure it **before** soldering the module to the shield, while the underside is still accessible.

| AD0 configuration | I²C address |
| --- | --- |
| All three jumper pads left open | `0x4C` |
| Centre pad bridged to GND pad | `0x48` |
| Centre pad bridged to VCC pad | `0x4A` |

The [Adafruit address-jumper instructions](https://learn.adafruit.com/adafruit-dac7578-8-x-channel-12-bit-i2c-dac?view=all#i2c-address-jumper-3193263) describe centre-to-left as GND and centre-to-right as VCC. Use the orientation shown in that guide; left and right change when the board is rotated.

1. Assign one address to each shield.
2. Label each shield with a board number and its address (e.g. "Board 1 - 0x48").
3. Make the solder bridge on each module. Do not bridge the centre pad to both outer pads.
4. Inspect the jumper for unintended bridges.

### 1.3 Assemble the current-driver shields

1. Lay out the components for one shield and check them against the v1.1 parts list.
2. Identify component positions and orientations from the schematic and PCB markings. Confirm resistor values against the design; they are not specified in the rough notes.
3. Configure and label the DAC address as described in step 1.2.
4. Fit the headers, connectors, and circuit components according to the v1.1 assembly design. Check header alignment before completing all solder joints.
5. Install the DAC7578 module in the correct orientation.
6. Inspect all joints for bridges, poor wetting, and loose connections.
7. With power disconnected, check for unintended shorts between supply and ground. Check the output connections against the schematic.
8. Repeat for the remaining shields.

Note: Ensure the resistor pins are long enough for an alligator clip after soldering to make setting the resistors easier.

Soldering guidance for the original lab build was provided by Jon, the engineering expert consulted during assembly. Seek experienced help if the board layout or module orientation is unclear.

### 1.4 Install the Arduino firmware

Use the [uno_dac7578 firmware directory](https://github.com/robertoostenveld/arduino/tree/main/uno_dac7578) for the Uno-based system. The developer correspondence in the notes states that this firmware supports Uno or Leonardo boards and automatically detects one, two, or three shields.

The `rp2040_dac7578` sketch belongs to the earlier RP2040-based controller and was not the firmware selected for this build.

1. Get the complete `uno_dac7578` sketch folder, including its accompanying source and header files.
2. Open `uno_dac7578.ino` in the Arduino IDE.
3. Install the dependencies required by the selected firmware revision. The build notes identify **Ticker** ([sstaub/Ticker](https://github.com/sstaub/Ticker)) and the **DAC7578 library** as compilation dependencies. Confirm the exact DAC7578 library from the firmware or documentation before installing it; an unrelated library with a similar name may expose a different API.
4. Select **Arduino Uno** and the connected serial port.
5. Compile the sketch and resolve any missing-library errors.
6. Upload the firmware to the Arduino.
7. Open the Serial Monitor using the baud rate defined in the sketch.
8. Record the firmware commit, IDE version, library versions, and serial startup output.

### 1.5 Test the shields individually, then as a stack

The following sequence is a recommended verification procedure.

1. Disconnect power before fitting or removing a shield.
2. Connect one shield and check that the firmware detects its expected address. If necessary, use an I²C scanner to verify the address, then restore the driver firmware.
3. Use a suitable test load and command an output using the selected firmware's documented controls.
4. Check the waveform with an oscilloscope and record the output channel, commanded settings, load, and measured response.
5. Repeat for each shield separately.
6. Disconnect power and assemble the stack, checking that the headers are aligned and fully seated.
7. Power the stack and confirm that all three distinct addresses are detected.
8. Activate one addressed output at a time to confirm that commands reach the intended shield and channel. Record whether other outputs behave as expected.

Where current is inferred from a voltage measurement across a known resistor, use `I = V / R`. Record whether the reported voltage and current are peak, peak-to-peak, or RMS values. Do not infer phantom current solely from the commanded DAC value.

<img width="725" height="408" alt="bench-test" src="https://github.com/user-attachments/assets/c6062028-b803-4c38-88c8-e3cc3c7f2dcc" />

*Bench testing shown in the build notes. This image documents the setup; it does not establish calibrated amplitude or frequency accuracy.*

<img width="661" height="493" alt="three-shield-stack" src="https://github.com/user-attachments/assets/eaa12724-e1ba-46b6-b2b0-784d78e204b0" />

*The build entry dated 22 September 2026 identifies the top shield as Board 3 and refers to testing its eighth channel.*

### 1.6 Prepare and document the phantom cable

Each shield has an 8-conductor output ribbon cable. Grey is defined as the input/source while the coloured wire is defined as output/ground. The intended colour and electrical function are ambiguous and must be checked physically to ensure accurate connection.

<img width="594" height="406" alt="cable-connected" src="https://github.com/user-attachments/assets/90e5f784-f2c8-4737-ba9d-95e033fa03a2" />

*Cable connection photographed during the build.*

**Add channel orientation and pin assignment map**

## 2. Phantom Frame and Custom PCB Assembly

The phantom frame design files can be found here for 3D printing: https://github.com/tbardouille/MEG_biosignal_phantom/tree/main/Contributors/DalBiosignalLab/3dmodels

The gerber files for the custom ECD and HPI PCBs can be found here for ordering: https://github.com/tbardouille/MEG_biosignal_phantom/tree/main/Contributors/Karolinska

### 2.1 Phantom Components

The 3D printable phantom frame comes with 5 components. These components include the body of the phantom frame as well as 4 PCB mount holders that keep the PCBs in place when installed in the frame body.

<img width="1113" height="682" alt="Screenshot 2026-12-01 at 9 49 23 AM" src="https://github.com/user-attachments/assets/5db38c5d-3e3c-4b1c-9450-c087f9c07e0e" />

*Components of 3D printed phantom frame. One phantom frame body and four PCB mount holders.*

The PCBs will arrive with connection edges that were necessary during fabrication. It is imperitive that these edges be filed smooth in order for all PCBs to fit in the phantom frame. This must be done for both the HPI and ECD PCBs.

<img width="476" height="665" alt="Screenshot 2026-12-01 at 9 55 23 AM" src="https://github.com/user-attachments/assets/b1563a36-950d-4334-9b5a-8cdc361bf62f" />
<img width="476" height="665" alt="Screenshot 2026-12-01 at 9 55 38 AM" src="https://github.com/user-attachments/assets/f24d81cf-2438-4eaf-9d16-f70acfa68d76" />

*HPI coil PCB when received (left) and after filing the edges (right). Ensure that the file you use was not previously used on metal, as microscopic metal fragments can remain on the PCB.*

Each ECD PCB takes two M4x20 bolts and each HPI PCB takes one M2x6 bolt. Ensure that the bolts you buy are made of nylon and come with nuts. 

The full list of components for the phantom frame include:
- 1 Phantom frame body
- 4 Phantom frame ECD PCB mounting piece
- 4 ECD PCBs
- 4 HPI PCBs
- 8 M4x20 nylon bolts and nuts
- 4 M2x6 nylon bolts and nuts

<img width="791" height="689" alt="Screenshot 2026-12-01 at 10 06 40 AM" src="https://github.com/user-attachments/assets/253d8883-af4d-47c0-a7d9-45d04f9954a0" />

*All components necessary for phantom frame assembly.*

### 2.2 PCB and Wire Installation
#### 2.2.1 ECD PCB Installation

The phantom frame body has four sets of three side mounts for the HPI PCBs.

<img width="879" height="698" alt="Screenshot 2026-12-01 at 10 18 45 AM" src="https://github.com/user-attachments/assets/d3e79760-b0b4-47a7-8f67-bb245af90f02" />

*Three HPI PCB side mounts.*

Only one HPI PCB gets placed in each of the four sets, in the middle of the three mounts. In order to install the HPI PCB, you must first place an M2 nut into the back slit of the mount.

<img width="518" height="529" alt="Screenshot 2026-12-01 at 10 21 00 AM" src="https://github.com/user-attachments/assets/7624484e-28f6-41da-9dd9-af68587d2dbc" />

*M2 nut in the back slit of the centre HPI PCB mount.*

The HPI PCB can then be placed in the mount, where the hole should align with the nut in the back slit.

<img width="511" height="529" alt="Screenshot 2026-12-01 at 10 22 13 AM" src="https://github.com/user-attachments/assets/96ab81c7-1a3d-4595-9a91-18621cc17b7c" />

*HPI PCB in centre side mount of the phantom frame body.*

An M2x6 nylon bolt can then be inserted into the hole of the HPI PCB and screwed into the nut in the back, securing the HPI PCB in place.

<img width="511" height="529" alt="Screenshot 2026-12-01 at 10 24 10 AM" src="https://github.com/user-attachments/assets/01d09ae6-b687-48f8-8948-8217db2798c1" />

*HPI PCB screwed in place in the phantom frame body side mount.*

Repeat this process for the other three sets of side mounts.

#### 2.2.2 ECD PCB Wiring and Installation

The ECD PCBs must first be soldered with wire before installation into the phantom frame, as this makes the whole process much easier. 

Each source (HPI or ECD) requires wire to be soldered to their soldering points. The length of the wire will depend on the specific lab setup. In our case, we have a roughly 2 m long cylindrical shield and therefore we need approxiamtely 2 m of wire going from the phantom to the opening of the shield to keep the metal components as far away from the sensors as possible. 

To begin this process we measured out and cut approximately 4.3 m of 30 AWG wire for the first ECD source. Cut more wire than needed as you can trim the length after installation is complete if needed. Then bend the wire in half to have the two wire ends on one side and a wire loop on the other. This gives two wires (still connected) of approximately 2.15 m in length. You must then remove a few millimetres of wire insullation from both ends in preparation for soldering them to the ECD PCB. This can be done with a specific tool, a sharp blade, or sand paper.

<img width="511" height="529" alt="Screenshot 2026-12-01 at 10 52 11 AM" src="https://github.com/user-attachments/assets/26073cf8-5645-4cf3-9ec7-dc2633b747c0" />

*Blade used to remove the insullation from both ends of the ECD wire in preparation for soldering to the PCB.*

Lay a single wire end on an ECD soldering point. Solder in place and repeat for the second soldering point.

<img width="526" height="548" alt="Screenshot 2026-12-01 at 10 55 46 AM" src="https://github.com/user-attachments/assets/89058f06-935b-4da9-86d1-88bae849b5a7" />
<img width="526" height="548" alt="Screenshot 2026-12-01 at 10 56 47 AM" src="https://github.com/user-attachments/assets/70a150ac-9aa0-43d2-a931-abb8848beee1" />

*Wire end held over the ECD soldering point before soldering (top) and after both ends are soldered to the board (bottom).*

To ensure that the magnetic fields from the long sides of the ECD PCB triangles maximally cancel we must accurately complete the triangle tip with the soldered wire. This can be done approximately by creating an initial manual twist in the wires at the edge of the PCB board. 

Note that ideally the tip of the triangle or manual twist is positioned where the tip of the PCB would be if it extended fully out. We had some difficulty with this given the next steps, therefore we simply created the tip at the edge of the PCB as an approximation. Future versions of the phantom build will look at simplifying this process.

<img width="480" height="340" alt="Screenshot 2026-12-01 at 11 15 17 AM" src="https://github.com/user-attachments/assets/13d2fd4a-5330-40b7-af01-13b6b5772848" />

*Manual wire twist at the edge of the PCB completing the ECD wire triangle.*

We need to ensure that the magnetic field produced by the current carried within the wires before the PCB is removed as to not interfere with the ECD signal. To do this we twist the two wire pairs together for a single ECD source. This process was developed to be completed by two people. 

Have one person pinch the manually twisted end of the wire on the edge of the PCB. We also installed a small piece of scotch tape so that the wire on the PCB (aka the triangle tip) would not move during twisting. Pull the wire taut and ensure there are no additional twists or bends in the two wires. Insert the wire looped end into the chuck of a drill.

<img width="522" height="433" alt="Screenshot 2026-12-01 at 11 27 17 AM" src="https://github.com/user-attachments/assets/b79b729d-681b-4998-9ee7-8aa7c377f2b5" />
<img width="522" height="433" alt="Screenshot 2026-12-01 at 11 27 35 AM" src="https://github.com/user-attachments/assets/44339496-d0f6-4d86-a4a0-ce85a26a6ea5" />

*Looped wire end before inserting into drill chuck (top) and after installing into drill chuck (bottom).*

Have one person continue to pinch the PCB end of the wire and hold it firmly. The other person with the drill will pull the wire taut (if one wire is slack while the other is taut then the lengths are uneven, remove from the drill chuck and pull both ends taut to create a new loop and reinsert into drill chuck). Begin to rotate the chuck in the same direction as the first manual twist. Continue twisting the wires together until they are tightly twisted together (this may take a couple attempts as you want the wires twisted together as much as possible without breaking). The tightness of the twist can be estimated by the size of the bumps on the twisted pair of wires. Use this to judge when to stop.

<img width="793" height="605" alt="Screenshot 2026-12-01 at 11 32 38 AM" src="https://github.com/user-attachments/assets/571c36c9-3657-4924-afbc-7dc41b74e19f" />

*Twisted wire pair held in place on the PCB with scotch tape*

After fully twisting the wires together, make sure to remove the looped wire end from the chuck before relaxing the wires. If you relax the wires first, then the tension can be redistributed and ruin the wire which may force you to restart. Use caution when releasing the wire from the drill chuck, it will fly around due to built up tension. It will fly around momentarily, releasing the tension but keeping its twisted shape. You may then cut the looped end of the wire and tape it so that the wires do not become untwisted. Make sure to label the wire and ECD with the same numbering so you know which wire end corresponds to which source. 

<img width="425" height="469" alt="Screenshot 2026-12-01 at 11 40 56 AM" src="https://github.com/user-attachments/assets/ddb0dc11-a403-4841-a7d8-497902eeddd4" />

*The looped end of source number 5 cut and labeled with tape.*

Repeat this process for the other two sources on the same PCB.

Once all three ECD sources are wired the PCB can be installed in the phantom frame. 

Choose any of the ECD PCB slots on the phantom frame.

<img width="501" height="620" alt="Screenshot 2026-12-01 at 11 45 23 AM" src="https://github.com/user-attachments/assets/c7486ffb-c077-4836-b6d1-999d84224c58" />

*Phantom frame ECD PCB slot.*

Insert the labelled wire ends of the three sources into the slot first, working to push them through the bottom hole. 

<img width="525" height="650" alt="Screenshot 2026-12-01 at 11 47 05 AM" src="https://github.com/user-attachments/assets/b83e2e7e-3e18-4bf9-bc23-3addb177818a" />
<img width="525" height="557" alt="Screenshot 2026-12-01 at 11 47 51 AM" src="https://github.com/user-attachments/assets/2fb9eeb7-76c7-422b-a636-d0d313abc3a2" />

*The labelled wire ends of each ECD source are inserted in the ECD PCB slot in the phantom frame (top) and guided out through the hole in the bottom of the frame (bottom).*

Pull the three twisted wire pairs through the hole and guide the PCB into the slot. Make sure the side of the PCB with the engraved wires is facing the phantom frame such that the wires are hidden. It is a snug fit for the PCB and therefore some force may be needed to fit them in place.

<img width="525" height="557" alt="Screenshot 2026-12-01 at 11 50 44 AM" src="https://github.com/user-attachments/assets/7f1ec2d8-8d99-4fb3-867d-1d0acbbe0396" />
<img width="525" height="557" alt="Screenshot 2026-12-01 at 11 51 00 AM" src="https://github.com/user-attachments/assets/aa5b2650-ec34-4f26-b0d4-512943806ec9" />
<img width="525" height="557" alt="Screenshot 2026-12-01 at 11 51 22 AM" src="https://github.com/user-attachments/assets/7c5731b6-c779-4c2a-91e5-678fa8bf0be7" />

*Steps for inserting the ECD PCB in its slot on the phantom frame.*

Once the PCB is snug in place, place two M4x20 nylon bolts through the two holes in the mounting piece. 

<img width="525" height="557" alt="Screenshot 2026-12-01 at 11 54 06 AM" src="https://github.com/user-attachments/assets/17f9eba3-85ad-42d8-97fb-5bf705ea7349" />

*ECD PCB mounting piece with two M4x20 nylon bolts.*

There are two bolt holes on the other side of the ECD PCB slot, insert a single M4x20 nylon nut into each hole.

<img width="525" height="599" alt="Screenshot 2026-12-01 at 11 56 02 AM" src="https://github.com/user-attachments/assets/128ae961-614f-4ecc-a958-e2d47b736cae" />
<img width="525" height="599" alt="Screenshot 2026-12-01 at 11 56 17 AM" src="https://github.com/user-attachments/assets/35a31579-f703-4d05-8c48-bd61d166a1b5" />

*Nylon nuts being inserted into holes for the PCB mounting piece.*

Finally, attach the mounting piece to the PCB side of the slot and screw the nylon bolts into the nylong nuts on the other side.

<img width="482" height="599" alt="Screenshot 2026-12-01 at 11 57 29 AM" src="https://github.com/user-attachments/assets/3e13f1cc-e83e-4d15-8403-7c908ec2ba0d" />

*Final result of installing the completed ECD PCB into the phantom frame.*

Repeat this entire process from the start of section 2.2.2 for the other three ECD PCBs.

#### 2.2.3 HPI PCB Wiring

Now that all the ECD PCBs are installed, we can move on to installing the wires in the HPI PCBs.

In this case, we follow similar steps as in section 2.2.2 for the ECD PCBs. However, here the wire ends must be inserted and soldered into the solder holes of the HPI PCBs. When it comes to twisting, follow the same steps as section 2.2.2 but in this case make the initial twist as close as possible to the PCB as we do not need to complete any traingle here. Then, during twisting, simply have the other person hold the whole phantom frame while you pull the wire taut. 

<img width="726" height="696" alt="Screenshot 2026-12-01 at 1 06 41 PM" src="https://github.com/user-attachments/assets/f0bffb78-b19e-442f-8be0-f66a96bb0ac8" />

*Wire soldered to HPI PCB.*

The phantom frame is designed with grooves on the bottom. This is to house the twisted wire pairs attached to the HPI PCBs.

<img width="485" height="479" alt="Screenshot 2026-12-01 at 1 08 11 PM" src="https://github.com/user-attachments/assets/280c848f-a2d9-41b6-8cb1-420edf9c09f1" />

*Underside of phantom frame.*

After twisting the wire attached to the HPI PCB, bend the wire down to the underside of the phantom frame and tape it into the groove corresponding to the middle HPI PCB mount. 

<img width="755" height="698" alt="Screenshot 2026-12-01 at 1 10 32 PM" src="https://github.com/user-attachments/assets/3bc1b032-39ec-48a6-b6e1-cb6ddc1b0f12" />

*HPI PCB twisted wire taped into the underside groove of the phantom frame.*

Repeat this process for the three remaining HPI PCBs.

You should now have 16 twisted wire pairs collected at the hole under the phantom frame.

#### 2.2.4 Connecting the Phantom PCBs to the shields

As mentioned in section 1.6, each shield has an 8-conductor output ribbon cable which provides input and ground for the PCB sources. At this point you should have 16 twisted wire pairs collected at the bottom hole of the phantom frame. In avoid tangling the wires, we placed the bundle of wires into a braided wire sleeve up until the wire labels.

<img width="523" height="539" alt="Screenshot 2026-12-01 at 1 53 42 PM" src="https://github.com/user-attachments/assets/876655ac-148f-4047-b6ad-d3132ca4d5a4" />
<img width="414" height="539" alt="Screenshot 2026-12-01 at 1 54 07 PM" src="https://github.com/user-attachments/assets/b9e9575d-46d6-43ca-a341-3b929a806f44" />

*The bundle of 16 twisted wire pairs inside a braided wire sleeve.*

Given that each shield has 8 inputs, the 16 twisted wire bundles need to be split into two groups of 8. We did this and seperated the groups using small pieces of wire sleeve.

<img width="448" height="473" alt="Screenshot 2026-12-02 at 10 23 45 AM" src="https://github.com/user-attachments/assets/53ea1671-3b2a-4f72-924e-c57a4199a898" />

*Two groups of eight twisted wire pairs.*

In order to connect the shield ribbon cable to the wires connected to the phantom PCBs, we soldered the PCB wires directly to the pins in a male-end ribbon cable connector. It is important to make note of the mapping between the PCB source wiring and input to the shield. This is a critical step to ensure we are controlling the correct source when we apply voltage via the shield to the PCBs. The ribbon cable can only insert into the male-end connector in one direction, so it important to know which pins correspond to which input from the shield.

<img width="471" height="512" alt="Screenshot 2026-12-02 at 10 28 55 AM" src="https://github.com/user-attachments/assets/c1336792-3f65-4d83-8c82-ac62fd3c94b3" />

*The first few steps of soldering the phantom PCB wires directly to the pins of a male-end ribbon cable connector.*

Prior to soldering, make sure to cut the wires in each group to the same length by cutting the first few mm or cm from their tips. This makes soldering to the connector much easier. Additionally make sure to remove the wire insulation before soldering. We found it easiest to hold the wire bundle and connector in clips and then use tweezers to hold individual wires while soldering with the other hand.

<img width="471" height="370" alt="Screenshot 2026-12-02 at 10 31 04 AM" src="https://github.com/user-attachments/assets/fa0ddf87-2529-48e2-8d01-20e7ecfece32" />

*Fully soldered ribbon cable connector to phantom PCB wires.*

Repeat this process for the second bundle of 8 twisted wire pairs.

Now that the wires are soldered to the connectors, the wire labels are no longer needed. They get in the way for future steps so we recommend cutting them off. Additionally, to provide strain relief on the soldering points, a hot glue gun was used to surround all the soldering joint with glue. Epoxy will also work and may provide better strain relief, however it takes at least an hour to cure and therefore a method of holding it in place would need to be developed. Make sure to label each connector with their corresponding sources as to not get mixed up after removing the wire labels.

<img width="475" height="438" alt="Screenshot 2026-12-02 at 10 34 21 AM" src="https://github.com/user-attachments/assets/aa9b91ca-dfc9-4f73-bd8d-12dc3903e7e2" />
<img width="475" height="513" alt="Screenshot 2026-12-02 at 10 38 43 AM" src="https://github.com/user-attachments/assets/8e0db9c7-5031-4b41-8c3e-5d6a2f75980c" />

*Ribbon cable connector with wire labels removed and glue applied to soldering points for strain relief and similarly with source label applied.*

Finally, to encase the soldering section from the environmental to further avoid breaking the connection we applied "Magic Wrap" tape which is a tape that connects to itself without any epoxy or sticky residue. 

<img width="475" height="334" alt="Screenshot 2026-12-02 at 10 41 09 AM" src="https://github.com/user-attachments/assets/2abe76bf-fb09-4a4c-8d49-e1a3b407db5d" />
<img width="394" height="563" alt="Screenshot 2026-12-02 at 10 41 31 AM" src="https://github.com/user-attachments/assets/669c0826-7a45-43d1-a0e3-8f964a2a5e99" />

*Ribbon cable connectors wraped with tape to keep the solder joints and individual wires isolated.*

The Phantom is now complete and ready to be connected to the shield. Now we must focus on the mount that will hold the phantom in the MEG system.

## 3. Phantom Mount Build

The following steps is the process we followed for building the phantom mount for our particular system. The mount is completely dependent on your system type, but I hope this section will provide some inspiration for your particular build. 

Our MEG system consists of a cylindrical shield with a sliding bed for patient insertion. The sensors sit in a helmet-shaped sensor array at the far end of the bed, and therefore out mount must be able to hold the phantom in this helmet simialr to how a human head would rest in it.

We constructed an "arm" out of PVC piping, then used epoxy to connect a PVC pipe cap to circularly cut piece of wood that will hold the phantom via velcro. This allows us to remove the phanton from the mount as needed. We also cut a hole in the back of the mount so that we could run the phantom wiring through it, out to the opening of the system. 

<img width="519" height="513" alt="Screenshot 2026-12-02 at 10 52 50 AM" src="https://github.com/user-attachments/assets/95fee52f-ece6-428c-8194-69bad5d075d0" />

*Phantom mount sitting on our MEG system's participant bed.*

The velcro was placed in four locations that correspond to the flat locations on the underside of the phantom frame. We connected them by placing the two pieces of velcro (soft and rough together) on the phantom mount piece. Then we lined up the flat sections of the phantom frame with the sticky side of the velcro and pressed them together. This provides a strong fit for holding the phantom but also allows us to remove it if needed.

<img width="519" height="428" alt="Screenshot 2026-12-02 at 10 55 53 AM" src="https://github.com/user-attachments/assets/459da2dc-3e4a-4e84-aa3b-9bb0836deda5" />

*The phantom mount piece next to the phantom frame, showing the size comparison and location of the velcro on the mount and flat space on the phantom.*

Now that the phantom is connected to the cap of the mounting system, the phantom wire can be run through the mount and the cap with the phantom attached can be friction fitted onto the mount body.

<img width="529" height="453" alt="Screenshot 2026-12-02 at 10 57 53 AM" src="https://github.com/user-attachments/assets/5fb4de04-cdaf-4672-9163-fa2b15c70424" />
<img width="529" height="407" alt="Screenshot 2026-12-02 at 10 58 27 AM" src="https://github.com/user-attachments/assets/e1069590-2645-4da7-85b8-d94b7382b065" />

*Mount cap and phantom before and after being friction fitted to the mount body.*

The system's bed has nylon bolts that hold the wooden bed to the frame underneath, we stilized the bolt holes in the bed to hold the phantom mount using a long board to hold the mount body and nylong bolts to hold it to the bed.

<img width="529" height="641" alt="Screenshot 2026-12-02 at 11 00 02 AM" src="https://github.com/user-attachments/assets/0c661c37-2964-4578-a751-8164c5a2f146" />

*Phantom positioned in the helmet sensor array with the mount attached to the system bed.*

After pushing the bed all the way in, the phantom wires reach all the way to the end of the bed at the opening where we tape it down and connect it to the shield ribbon cables.

<img width="529" height="678" alt="Screenshot 2026-12-02 at 11 01 38 AM" src="https://github.com/user-attachments/assets/93e1af91-8ef5-4f7d-8bbe-6920ebefaf62" />

*Phantom inside the MEG system with source wires reaching the opening connected to the shield ribbon cable.*

We are now ready to send signals to the phantom sources and measure them via OPM sensors placed in specific slots in the helmet sensor array.

## 4. Data Collection and Analysis



