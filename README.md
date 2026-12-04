# The Corrupted Chord

**Project site: https://wuisabel-gif.github.io/corrupted-chord-guitar/**

Final project for EE 202L Linear Circuits (USC, Fall 2026) by Lana Gibbs and Isabella Wu.

<p><img src="assets/guitar-hero.jpg" height="440" alt="The finished guitar"> <img src="assets/pcb-front.jpg" height="440" alt="The assembled PCB"></p>

<p><img src="assets/playing.gif" height="440" alt="Playing the guitar"> <img src="assets/inside-box.gif" height="440" alt="Inside the box"></p>

A custom-box electric guitar (wooden neck through a red custom box, six strings, Seymour Duncan pickup, 1/4" jack to a small speaker) with an active twin-T notch filter on a custom PCB. The filter suppresses the open G string fundamental at 196 Hz while leaving the neighbouring notes (F# 185 Hz, G# 208 Hz) alone.

## The filter board (PCB 4018)

A 2-layer board drawn in KiCad. It sits between the pickup and the output jack and runs from one 9 V battery.

### Signal chain

`pickup -> preamp (x10.1) -> twin-T notch -> output buffer -> 1/4" jack`, with a second buffer feeding a fraction of the output back to the bottom of the twin-T (bootstrap) to sharpen the notch.

| Block | Parts | Notes |
|---|---|---|
| Preamp | LM324 op-amp 3, 9.1 kΩ / 1 kΩ | non-inverting, gain = 1 + 9.1k/1k = 10.1 (+20 dB) |
| Twin-T | 2 × 0.22 µF series, 0.44 µF shunt (two 0.22 µF in parallel), R1, R2 series, R3 shunt | f0 = 1/(2πRC), needs R = 3.69 kΩ for 196 Hz |
| Output buffer | LM324 op-amp 1 | unity gain, keeps the load off the twin-T |
| Feedback buffer | LM324 op-amp 2, RQ1 = 470 Ω, RQ2 = 68 kΩ | α = 68k / (68k + 470) = 0.993 |
| Negative rail | TC7660 charge pump, 10 µF caps | makes −9 V from the battery so the op-amps run on ±9 V |
| Power | 9 V battery, slide switch, green LED with 1 kΩ | LM324 op-amp 4 is unused |

### Transfer function

```
H(s) = G * (s^2 + w0^2) / (s^2 + 4(1 - a) w0 s + w0^2)      w0 = 1/(RC),  Q = 1 / (4(1 - a))
```

- Passive twin-T (a = 0): Q = 0.25, far too wide. F# (185 Hz) and G# (208 Hz) would be cut too.
- With a = 0.993: Q ≈ 36, bandwidth ≈ 5.4 Hz.
- Calculated loss at the neighbours: −0.24 dB at 185 Hz, −0.23 dB at 208 Hz.
- LTspice: +20 dB passband, notch about 39 dB deep near 196 Hz.

### Component values

| Ref | Value | Why |
|---|---|---|
| C (series) | 0.22 µF × 2 | twin-T series caps |
| C3 (shunt) | 0.44 µF | must be 2C, built from two 0.22 µF |
| R2 | 3.3 kΩ + 470 Ω = 3.77 kΩ | fixed series arm |
| R1 | 5 kΩ 25-turn trimmer (Bourns 3296W), set near 3.6 kΩ | sets the notch frequency |
| R3 | 5 kΩ 25-turn trimmer, set near 1.85 kΩ (R/2) | sets the notch depth |
| RQ1 / RQ2 | 470 Ω / 68 kΩ | feedback divider, sets Q |

At Q ≈ 36 a 1 % change in R1 moves the notch by about 1 Hz, which is why R1 and R3 are trimmers (about 200 Ω per turn) and not fixed resistors.

### Assembly and tuning

- SMD parts on the front were reflowed on a hot plate; the back side and through-hole parts (trimmers, jack, switch) were hand soldered.
- Bring-up: check ±9 V at the LM324 pins first. With no battery in, nothing responds to the trimmers.
- Tuning: short RQ2 to drop the Q, drive 196 Hz from a function generator, turn R1 and R3 for the smallest output on the scope, then remove the short and touch up R1.

### Before and after cleanup

Hand soldering left burnt flux around the joints and long leads sticking out of the back. We cleaned the flux off and trimmed the leads, then wired the headers on the front.

| | Before | After |
|---|---|---|
| Back | <img src="assets/pcb-back.jpg" height="260" alt="Back before cleaning"> | <img src="assets/board_back2.jpg" height="260" alt="Back after cleaning"> |
| Front | <img src="assets/pcb-front.jpg" height="260" alt="Front at first power-up"> | <img src="assets/board_front2.jpg" height="260" alt="Front fully wired"> |

KiCad sources are in [`pcb/4018/`](pcb/4018) (schematic PDF: [`4018.pdf`](pcb/4018/4018.pdf)).

### Problems we ran into

- **Capacitors without enough solder.** The hot plate did not wet the capacitor pads properly, so the notch did not show up at all on first power-up. We added solder to every capacitor on the front by hand.
- **"Dead" board.** After the rework the LED would not light and the trimmers did nothing. Nothing was shorted: the 9 V battery was not in the holder. Check the supply pins first.
- **Could not find the notch.** Turning R1 did nothing we could see, and sweeping R3 and the generator frequency never gave a clear null. The trimmers are 25-turn parts, so a few turns barely move the resistance, and the notch is only about 5 Hz wide, so it is easy to sweep straight past it. Setting R1 and R3 to the calculated values with a multimeter first put us close enough to see it.
- **Shallow notch.** At Q ≈ 36 a slightly unbalanced twin-T fills the notch in. Tuning with the feedback shorted out (low Q, wide notch) and then restoring it makes the null easy to find.

## Photos

### Design and simulation

<p><img src="assets/schematic.png" width="100%" alt="Schematic"></p>

<p><img src="assets/ltspice.jpg" height="230" alt="LTspice sweep"> <img src="assets/layout-front-copper.png" height="230" alt="PCB layout"></p>

<p><img src="assets/render-top.png" height="230" alt="3D render, top"> <img src="assets/render-bottom.png" height="230" alt="3D render, bottom"></p>

### Breadboard and bench

<p><img src="assets/breadboard.jpg" height="230" alt="Breadboard prototype"> <img src="assets/bb_scope.jpg" height="230" alt="Breadboard scope capture"></p>

<p><img src="assets/scope-1.jpg" height="230" alt="PCB scope capture"> <img src="assets/pcb-back.jpg" height="230" alt="Back of the PCB"></p>

### Soldering and the board

<p><img src="assets/soldering-station.jpg" height="300" alt="Soldering station"> <img src="assets/soldering-magnifier.jpg" height="300" alt="Soldering under the magnifier"> <img src="assets/bench-probes.jpg" height="300" alt="Probing the board"></p>

<p><img src="assets/board_front2.jpg" height="300" alt="Board front"> <img src="assets/board_edge.jpg" height="300" alt="Board edge"> <img src="assets/board_back2.jpg" height="300" alt="Board back"></p>

### Building the guitar

<p><img src="assets/guitar-before-strings.jpg" height="300" alt="Before strings"> <img src="assets/headstock.jpg" height="300" alt="Headstock"> <img src="assets/guitar_locker.jpg" height="300" alt="Finished guitar"></p>

<p><img src="assets/inside-box-1.jpg" height="300" alt="Inside the box"> <img src="assets/inside-box-2.jpg" height="300" alt="Wiring inside the box"> <img src="assets/scope-2.jpg" height="300" alt="Testing on the scope"></p>

## What is in this repo

- `index.html` – the project page (description, details, components, build instructions, files)
- `style.css` – the page styling
- `assets/` – photos, KiCad renders, schematic, and two short demo GIFs
- `pcb/4018/` – KiCad project for the filter board: `4018.kicad_sch`, `4018.kicad_pcb`, `4018.kicad_pro`, schematic PDF, netlist and 3D renders
- `pcb/lib/`, `pcb/components/` – the custom symbols, footprints and STEP models the project uses (LM324, TC7660, 3296W trimmers)
- `README.md` – this file

## Acknowledgements

Thanks to Walter and Nathan, Prof. Schober, the EE 202L TAs, and the makerspace staff for the tools, parts, bench time and help that made this build possible.
