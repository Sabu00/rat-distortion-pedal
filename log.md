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

## 2026-12-30: hand-drawn schematic and calculations

**What I did:** Drew the full schematic by hand and calculated the bias, gain range and filter cutoffs.

**What broke:** I first drew the op-amp's + and - inputs swapped. I also got 1.6 Hz for the power supply filter instead of 33.9 Hz.

**Why:** The swapped inputs would have given positive feedback and jammed the output.

**Fix:** Moved the feedback to the - input and redid the calculation with R10 = 47 ohms.

**Next step:** Simulate the gain stage in LTspice.
