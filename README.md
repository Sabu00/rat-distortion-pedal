<h1 align="center">Rat Distortion Pedal</h1>

<h3 align="center">A guitar distortion pedal based on the ProCo Rat, designed in KiCad</h3>

<p align="center">
  <a href="#how-it-works">How It Works</a> ·
  <a href="#simulation">Simulation</a> ·
  <a href="#schematic">Schematic</a> ·
  <a href="#pcb">PCB</a> ·
  <a href="#build">Build</a> ·
  <a href="#results">Results</a> ·
  <a href="#credits">Credits</a>
</p>

## Overview

**In progress**

> **WRITE HERE:** What the pedal is, why you picked the Rat, and what you wanted to learn.

### Status

- [x] Research
- [x] Simulation
- [ ] Breadboard
- [x] Schematic
- [ ] PCB
- [ ] Build
- [ ] Testing

The dated build log is in [log.md](log.md).

## How It Works

**In progress**

> **WRITE HERE:** One or two sentences on the path from the guitar to the amp. A block diagram would fit here.

<p align="center">
  <a href="docs/hand-schematic-and-calculations.pdf"><img src="docs/hand-schematic-and-calculations.png" width="100%" alt="Hand-drawn schematic of the pedal, with the bias, gain and filter calculations below it"></a>
</p>
<p align="center"><b>Hand-drawn schematic and calculations</b></p>

| Calculation | Result |
|---|---|
| Bias voltage | 4.5 V |
| Gain range | 1 to 2307 (theoretical) |
| Treble gain path | 1.54 kHz |
| Tone knob | 475 Hz to 32 kHz |
| Power supply filter | 33.9 Hz |

### Gain

> **WRITE HERE:** How the op-amp stage makes the signal bigger, and what the distortion knob changes.

### Clipping

> **WRITE HERE:** What the diodes do to the waveform, and why that sounds like distortion.

### Filter

> **WRITE HERE:** What the filter knob does, with your cutoff frequency calculation.

### Buffer

> **WRITE HERE:** Why the output needs a buffer, and what would happen without one.

## Simulation

I simulated the pedal in LTspice one stage at a time, then the full circuit. The files are in [simulation/](simulation).

The plots below are not the original LTspice images. They were modified to make them easier to see: thicker lines, bigger text, and no phase lines. Click a plot to see the original, or find them all in [simulation/plots/](simulation/plots).

<table align="center">
  <tr>
    <td align="center"><a href="simulation/plots/gain-100k-ideal-ac.png"><img src="simulation/plots/clear/gain-100k-ideal-ac.png" width="400" alt="Gain against frequency with an ideal op-amp"></a></td>
    <td align="center"><a href="simulation/plots/gain-100k-op07-ac.png"><img src="simulation/plots/clear/gain-100k-op07-ac.png" width="400" alt="Gain against frequency with the OP07, with a peak around 740 Hz"></a></td>
  </tr>
  <tr>
    <td align="center"><b>Ideal op-amp</b></td>
    <td align="center"><b>OP07</b></td>
  </tr>
</table>

**Gain:** The max gain is 2307x with hand calculations, about 2100x with an ideal op-amp, and about 1680x with the OP07, which peaks around 740 Hz. At 10 kHz the OP07 has about 23 times less gain than the ideal one due to its limited gain-bandwidth product, so the higher the frequency, the less gain it can deliver.

<p align="center">
  <a href="simulation/plots/clipping-9k1-op07-tran.png"><img src="simulation/plots/clear/clipping-9k1-op07-tran.png" width="620" alt="The op-amp output and the smaller, flat-topped wave after the diodes"></a>
</p>

**Clipping:** The op-amp output (red) swings from 1 V to 8 V, and the diodes cut it to around ±0.63 V centred on 0 V (green).

<table align="center">
  <tr>
    <td align="center"><a href="simulation/plots/clipping-500-op07-tran.png"><img src="simulation/plots/clear/clipping-500-op07-tran.png" width="400" alt="Smooth wave at low distortion"></a></td>
    <td align="center"><a href="simulation/plots/clipping-100k-op07-tran.png"><img src="simulation/plots/clear/clipping-100k-op07-tran.png" width="400" alt="Nearly square wave at full distortion"></a></td>
  </tr>
  <tr>
    <td align="center"><b>Low distortion (500 Ω)</b></td>
    <td align="center"><b>Full distortion (100k)</b></td>
  </tr>
</table>

**Distortion knob:** The wave is very close to a sine at 500 Ω and nearly square at 100k.

<p align="center">
  <a href="simulation/plots/filter-min-max-ac.png"><img src="simulation/plots/clear/filter-min-max-ac.png" width="620" alt="Filter response with the tone knob at both ends"></a>
</p>

**Tone knob:** The cutoffs are at about 475 Hz (blue) and 32 kHz (green), which match my calculations.

<table align="center">
  <tr>
    <td align="center"><a href="simulation/plots/buffer-with-jfet-tran.png"><img src="simulation/plots/clear/buffer-with-jfet-tran.png" width="400" alt="Output with the JFET, almost as big as the filter signal"></a></td>
    <td align="center"><a href="simulation/plots/buffer-no-jfet-tran.png"><img src="simulation/plots/clear/buffer-no-jfet-tran.png" width="400" alt="Output without the JFET, much smaller than the filter signal"></a></td>
  </tr>
  <tr>
    <td align="center"><b>With the JFET</b></td>
    <td align="center"><b>Without the JFET</b></td>
  </tr>
</table>

**Buffer:** The output (red) peaks at 0.47 V with the JFET and 0.05 V without it, because the volume knob and R9 load the filter. The 2N5458 uses a typical model, so the real one will differ.

<p align="center">
  <a href="simulation/plots/full-circuit-tran.png"><img src="simulation/plots/clear/full-circuit-tran.png" width="620" alt="The input sine and the bigger distorted output of the full circuit"></a>
</p>

**Full circuit:** A 0.1 V sine goes in and a 0.47 V distorted wave comes out, with the tone knob at 100k and full volume.

**Clipping diodes:** I also tried other diodes. The LED and germanium ones use typical models.

| Diode | Clips at |
|---|---|
| 1N914 | about 0.64 V |
| Red LED | about 1.6 V |
| Germanium | about 0.33 V |

## Schematic

**In progress**

<p align="center">
  <a href="docs/schematic.pdf"><img src="docs/schematic.svg" width="100%" alt="KiCad schematic of the pedal, with the audio path on top and the power supply and connectors below"></a>
</p>
<p align="center"><b>KiCad schematic</b></p>

> **WRITE HERE:** Add the schematic image, then explain any parts or values you chose yourself or changed from the original.

## PCB

**In progress**

<table align="center">
  <tr>
    <td align="center"><a href="media/pcb-3d-angle.png"><img src="media/pcb-3d-angle.png" width="400" alt="3D render of the draft board seen from an angle"></a></td>
    <td align="center"><a href="media/pcb-3d-top.png"><img src="media/pcb-3d-top.png" width="400" alt="3D render of the draft board seen from above"></a></td>
  </tr>
</table>
<p align="center"><b>3D render of the draft board (48 x 48 mm)</b></p>

> **WRITE HERE:** Add the layout and a 3D render, then explain your main layout choices.

## Build

**In progress**

> **WRITE HERE:** Add photos of the breadboard and the finished pedal, then describe how the build went. The parts list is in [bom/bom.csv](bom/bom.csv).

## Results

**In progress**

> **WRITE HERE:** How the simulation, breadboard and PCB compare, and why they differ. Add scope shots, a sound clip and the main rows from [test/results.csv](test/results.csv).

| Test | Setting | Simulated | Breadboard | PCB |
|---|---|---|---|---|

## Hardest Bug

**In progress**

> **WRITE HERE:** What went wrong, what you tried, and how you found the real cause.

## What I'd Change in Rev B

**In progress**

> **WRITE HERE:** What you would do differently on the next board, and why.

## Credits

- **Original circuit:** the ProCo Rat, by Pro Co Sound
- **Circuit analysis:** [ElectroSmash, Pro Co Rat Analysis](https://web.archive.org/web/20260518121947/https://electrosmash.com/proco-rat) (Wayback Machine copy, since the original page is offline)

> **WRITE HERE:** Anyone who helped, plus any other references, libraries or tools you used.
