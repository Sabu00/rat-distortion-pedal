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
- [ ] Simulation
- [ ] Breadboard
- [ ] Schematic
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

**In progress**

> **WRITE HERE:** What you simulated in LTspice and what you expected to see. Add plots from `simulation/plots/`, each with a short caption.

## Schematic

**In progress**

> **WRITE HERE:** Add the schematic image, then explain any parts or values you chose yourself or changed from the original.

## PCB

**In progress**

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
