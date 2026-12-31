# Build Log

Newest entry at the top. Copy this template for each one:

```markdown
## YYYY-MM-DD: short title

**What I did:**

**What broke:**

**Why:**

**Next step:**
```

---

## 2026-12-30: draft PCB layout

**What I did:** Assigned footprints, placed 37 parts and 4 screw holes, routed the board on two layers with no vias, and added ground fills on both sides. DRC has 0 errors and 0 unconnected items.

**What broke:** The first layout was 80 x 55 mm with a lot of wasted space, and DRC gave 98 warnings about overlapping text.

**Fix:** Moved the parts into rows, which got the board down to 48 x 48 mm, then made room for the text.

**Next step:** Order parts, build the breadboard, then check the capacitor sizes and 2N5458 pins before ordering the PCB.

## 2026-12-30: KiCad schematic

**What I did:** Drew the full schematic in KiCad, added the connectors and LED, and passed ERC. Claude tidied the layout.

**What broke:** The tone and volume pots were backwards, two capacitors were both named C8, and R6 had no value.

**Why:** I mixed up pins 1 and 3 on the pots. ERC doesn't catch backwards pots.

**Next step:** Footprints and a draft PCB layout.

## 2026-12-30: parts and BOM

**What I did:** Chose the parts and wrote the bill of materials. Nothing has been ordered yet.

## 2026-12-30: LTspice simulations

**What I did:** Simulated the pedal one stage at a time and then the full circuit.

**What broke:** I swapped the op-amp inputs again in LTspice. I also got an empty frequency plot at first.

**Why:** LTspice draws the - input on top. The plot was empty because I hadn't set the source's AC amplitude to 1.

**Next step:** Order parts and draw the KiCad schematic.

## 2026-12-30: hand-drawn schematic and calculations

**What I did:** Drew the full schematic by hand and calculated the bias, gain range and filter cutoffs.

**What broke:** I first drew the op-amp's + and - inputs swapped. I also got 1.6 Hz for the power supply filter instead of 33.9 Hz.

**Why:** The swapped inputs would have given positive feedback and jammed the output.

**Fix:** Moved the feedback to the - input and redid the calculation with R10 = 47 ohms.

**Next step:** Simulate the gain stage in LTspice.
