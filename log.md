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
