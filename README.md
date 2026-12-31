<h1 align="center"><img src="media/banner.png" width="100%" alt="Rat Distortion Pedal, next to a 3D render of the board"></h1>

<h3 align="center">A guitar distortion pedal based on the ProCo Rat</h3>

<p align="center">
  <img src="media/badges/kicad.svg" alt="Designed in KiCad 10">
  <img src="media/badges/ltspice.svg" alt="Simulated in LTspice">
  <img src="media/badges/pcb.svg" alt="PCB: 2 layers">
  <img src="media/badges/build.svg" alt="Build: coming soon">
</p>

<p align="center">
  <a href="#how-it-works">How It Works</a> ·
  <a href="#gain">Gain</a> ·
  <a href="#clipping">Clipping</a> ·
  <a href="#filter">Filter</a> ·
  <a href="#buffer">Buffer</a> ·
  <a href="#schematic">Schematic</a> ·
  <a href="#pcb">PCB</a> ·
  <a href="#progress">Progress</a> ·
  <a href="#credits">Credits</a>
</p>

The ProCo Rat is a classic distortion pedal that uses simple diode clipping to get its sound. I've wanted to do a project like this for a while, and the Rat is a nice, simple pedal that isn't too complicated to start with. I also want to expand my pedal collection, and what better way than to build one myself?

## How It Works

The guitar signal goes through four stages: the op-amp makes it bigger, the diodes clip it, the tone filter softens it, and the buffer sends it to the volume knob and the amp.

I simulated each stage in LTspice, then the full circuit. The files are in [simulation/](simulation).

<sub>The plots below are not the original LTspice images. They were modified to make them easier to see: thicker lines, bigger text, and no phase lines. Click a plot to see the original, or find them all in [simulation/plots/](simulation/plots).</sub>

## Gain

The signal first goes through two small filters. One removes the DC part of the guitar signal (below 7.2 Hz) and the other takes off radio noise. The signal is then centred on the 4.5 V bias voltage, so it has room to swing both up and down, and amplified by the op-amp.

The distortion knob controls how much gain there is. In ideal conditions, it ranges from 1 to 2307. Two gain paths also decide which frequencies get amplified the most, to give a cleaner final sound. The lows get less gain, and the gain rises through the bass path (60.5 Hz) and the treble path (1.54 kHz). At the very top, a small capacitor trims the highs above 15.9 kHz at full gain. The real op-amp can't reach the ideal gain at high frequencies, which shows up in the simulation below.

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

**Simulation, gain:** The max gain is 2307x with hand calculations, about 2100x with an ideal op-amp, and about 1680x with the OP07, which peaks around 740 Hz. At 10 kHz the OP07 has about 23 times less gain than the ideal one due to its limited gain-bandwidth product, so the higher the frequency, the less gain it can deliver.

## Clipping

After the signal is amplified, a capacitor removes the DC again. Two diodes facing opposite ways then clip the top and bottom of the wave at about ±0.64 V.

Chopping off the peaks changes the shape of the wave, which adds new harmonics that make it sound grittier and more crackly. As you turn the distortion knob up, a bigger part of each peak gets chopped off, so the sound gets more distorted.

<p align="center">
  <a href="simulation/plots/clipping-9k1-op07-tran.png"><img src="simulation/plots/clear/clipping-9k1-op07-tran.png" width="620" alt="The op-amp output and the smaller, flat-topped wave after the diodes"></a>
</p>

**Simulation, clipping:** The op-amp output (red) swings from 1 V to 8 V, and the diodes cut it to around ±0.63 V centred on 0 V (green).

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

**Simulation, distortion knob:** The wave is very close to a sine at 500 Ω and nearly square at 100k.

<details>
<summary><b>Other diodes I tried</b></summary>
<br>

I also tried other diodes. The LED and germanium ones use typical models.

| Diode | Clips at |
|---|---|
| 1N914 | about 0.64 V |
| Red LED | about 1.6 V |
| Germanium | about 0.33 V |

</details>

## Filter

The tone knob adjusts how warm the final sound feels. Hard clipping leaves sharp corners on the wave, and sharp corners are made of lots of high frequencies, which sound harsh to our ears. The tone knob is a low-pass filter that turns down those high frequencies and rounds out the corners.

With the knob at 0, the cutoff is about 32 kHz, so almost everything gets through and the sound is bright. With the knob all the way up, the cutoff drops to 475 Hz and the sound is much warmer.

<p align="center">
  <a href="simulation/plots/filter-min-max-ac.png"><img src="simulation/plots/clear/filter-min-max-ac.png" width="620" alt="Filter response with the tone knob at both ends"></a>
</p>

**Simulation, tone knob:** The cutoffs are at about 475 Hz (blue) and 32 kHz (green), which match my calculations.

## Buffer

The JFET works as a voltage follower. It draws almost no current from the filter, but it can drive the volume knob and the amp after it. The volume knob is a simple voltage divider: the higher the wiper sits on the resistor, the louder the output.

Without the buffer, the volume knob and R9 would pull current straight through the tone filter and most of the signal would be lost. In my simulation, the output dropped from 0.47 V to 0.05 V without the JFET.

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

**Simulation, buffer:** The output (red) peaks at 0.47 V with the JFET and 0.05 V without it, because the volume knob and R9 load the filter. The 2N5458 uses a typical model, so the real one will differ.

## Full Circuit

<p align="center">
  <a href="simulation/plots/full-circuit-tran.png"><img src="simulation/plots/clear/full-circuit-tran.png" width="620" alt="The input sine and the bigger distorted output of the full circuit"></a>
</p>

**Simulation, full circuit:** A 0.1 V sine goes in and a 0.47 V distorted wave comes out, with the tone knob at 100k and full volume.

## Schematic

I drew the circuit by hand first and did the calculations, then drew it in KiCad.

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

<p align="center">
  <a href="docs/schematic.pdf"><img src="docs/schematic.svg" width="100%" alt="KiCad schematic of the pedal, with the audio path on top and the power supply and connectors below"></a>
</p>
<p align="center"><b>KiCad schematic</b></p>

This schematic is based on the ElectroSmash analysis of the ProCo Rat. This is my first pedal and I wanted to start off relatively simple, so I kept the circuit close to the original. The main differences are:

- **Op-amp:** an OP07, which doesn't need the extra compensation capacitor (C3) in my hand-drawn schematic.
- **Diodes:** 1N4148 for clipping, which do the same job as the 1N914, and a 1N4007 for power protection.
- **LED:** a power LED with its own resistor (R13).
- **Battery switch:** a stereo input jack that connects the battery only when a cable is plugged in.

## PCB

<table align="center">
  <tr>
    <td align="center"><a href="media/pcb-3d-angle.png"><img src="media/pcb-3d-angle.png" width="400" alt="3D render of the draft board seen from an angle"></a></td>
    <td align="center"><a href="media/pcb-3d-top.png"><img src="media/pcb-3d-top.png" width="400" alt="3D render of the draft board seen from above"></a></td>
  </tr>
</table>
<p align="center"><b>3D render of the draft board (48 x 48 mm)</b></p>

This is still a draft. I'll check it against the breadboard and the real parts before I order it.

I tried to make the board as compact as possible while still respecting all the design rules. It has two layers with no vias, and a ground fill on both sides. I also put all the knobs at the top and the input and output wires at the bottom, so that the final pedal looks nice.

## Progress

<p align="center">
  <img src="media/progress.svg" width="840" alt="Research, simulation and schematic are done. The PCB is a draft. The breadboard is up next, then the build and testing.">
</p>

The dated build log is in [log.md](log.md).

<details>
<summary><b>What's in each folder</b></summary>
<br>

| Folder | What's in it |
|---|---|
| [hardware/](hardware) | KiCad schematic and board |
| [simulation/](simulation) | LTspice files and plots |
| [docs/](docs) | Hand-drawn schematic, calculations and schematic PDF |
| [bom/](bom) | Parts list |
| [media/](media) | Renders and images |

</details>

## Credits

- **Original circuit:** the ProCo Rat, by Pro Co Sound
- **Circuit analysis:** [ElectroSmash, Pro Co Rat Analysis](https://web.archive.org/web/20260518121947/https://electrosmash.com/proco-rat) (Wayback Machine copy, since the original page is offline)
- **Tools:** KiCad for the schematic and PCB, LTspice for the simulations

## What's Next

Build coming soon! Next I'll get the parts, build the pedal on a breadboard and test it, then order the PCB. The parts list is in [bom/bom.csv](bom/bom.csv).
