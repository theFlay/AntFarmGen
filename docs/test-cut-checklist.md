# Test cut checklist and results

Print this page and fill it in at the laser. Setting names are as shown in the app. All are on the Nest panel page unless another page is named.

**Date:** ____________  **Laser:** ____________  **Power / speed / passes:** ____________  **Sheet:** ____________

## Before cutting

- [ ] Measure the sheet in several places. Set **Wall sheet thickness, measured** and **Front/back sheet thickness** (Construction), and **Sheet thickness, measured** (Test tube rack page).
- [ ] Measure the tubes. Set **Tube diameter** (rack) and **Tube outside diameter** (Outworld, Tubes).
- [ ] Set Door type to A and Hold together with to Pegs and keys.
- [ ] Download the **Fit test piece** (Nest panel), **Hole test strip** (rack) and **Tube hole test strip** (Outworld).
- [ ] Check the laser software shows the right size (fit test piece page: 172 x 187mm), with red as cut and black as engrave.

## Do the kerf first

Push the 5 kerf blocks together and measure the row. **Kerf = (50 - row length) / 5.** For example, 49.25mm gives 0.15mm.

Set **Kerf** (Construction) and **Kerf** on the rack page, which is separate. If it is more than 0.02mm from the value the test was cut with, download and cut the tests again before judging any fit. A kerf error can change a gap by up to twice as much.

## Results

| Test | How to judge it | Result | Setting to change |
|---|---|---|---|
| **Kerf** | Row length, then the sum above | Row ______ Kerf ______ | **Kerf** (Construction) and **Kerf** (rack) |
| **Tabs** | Push a wall strip tab into each TAB FIT slot. Pick the tightest that goes in by hand without cracking. | Label ______ | **Slot clearance** (Construction) and **Slot clearance** (rack). Enter the label. |
| **Doors** | Slide the door through each DOOR FIT slot. Pick the smallest that moves freely. | Label ______ | **Door fit per side** (Construction). Enter the label. |
| **Saddles** | Slide the saddle over the door head. It should hold when turned upside down. | Loose / good / tight | **Door fit per side** too. Lower is tighter. If doors and saddles need different values, the design needs a change. |
| **Pegs** | Push the peg through PEG SLOT. It should slide in without wobbling. | Loose / good / tight | **No setting.** The gap is fixed at 0.1mm per side (`PEG_FIT` in `src/hardware.js`). **Peg width** resizes peg and slot together, so it does not change the fit. |
| **Keys** | Put the peg through PEG SLOT, with offcuts either side of it between its head and that plate, to the full nest thickness (18mm by default, plate included). Tap the key in. It should pull tight. | Never tight / good / too tight | **No setting.** Sizes are fixed in `src/hardware.js`. The key is 2.6mm at its thick end and the hole is 2.7mm, so it may stay loose. |
| **Vent holes** | Smallest hole that is open right through and clean | Label ______ | **Air vent hole diameter** (Sponges and vents), **Vent hole diameter** (Outworld, and Starter nest if its lid uses holes) |
| **Vent slots** | Smallest slot that is open right through and clean | Label ______ | **Sponge vent slot width** (Sponges and vents), **Vent slit width** (Starter nest, Lids) |
| **Tube holes, rack** | Tube slides in and out easily, with little play | Label + ______ | **Hole clearance** (rack). Enter the label. |
| **Tube holes, outworld** | Tube grips and does not crack the sheet | Label ______ | **Tube hole clearance** (Outworld, Tubes). Enter the label, with its minus sign if it has one. |

**Vents:** the label is the smallest size the laser can cut, not always the size to use. The setting must also be narrower than the head of the smallest worker. Smallest head width: ______ mm.

**Also on the fit test piece:** cable fits the heat groove and the 3mm rim survives handling: yes / no (**Border groove width**). Vial fits its ring: yes / no (**Water vial diameter**). Gap at the angled joint: ______ mm (no setting).

## Afterwards

- [ ] Enter the new values, then cut the fit test piece once more to confirm them.
- [ ] Use **Save layout** to keep the Nest panel values. It does not replace this sheet for the other pages.
- [ ] If pegs, keys or saddles do not fit, note by how much here before changing the design: ______________________
