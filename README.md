# The Corrupted Chord

Final project for EE 202L Linear Circuits (USC, Fall 2026) by Lana Gibbs and Isabella Wu.

<p><img src="assets/guitar-hero.jpg" height="440" alt="The finished guitar"> <img src="assets/pcb-front.jpg" height="440" alt="The assembled PCB"></p>

<p><img src="assets/playing.gif" height="440" alt="Playing the guitar"> <img src="assets/inside-box.gif" height="440" alt="Inside the box"></p>

A custom-box electric guitar (wooden neck through a red custom box, six strings, Seymour Duncan pickup, 1/4" jack to a small speaker) with an active twin-T notch filter on a custom PCB. The filter suppresses the open G string fundamental at 196 Hz while leaving the neighbouring notes (F# 185 Hz, G# 208 Hz) alone.

The board (id 4018) uses an LM324 (gain-10 preamp, two unity-gain buffers for the positive-feedback bootstrap, one spare), a TC7660 charge pump for the -9 V rail, and a twin-T with C = 0.22 uF, R2 = 3.77k fixed and R1/R3 as 5k 25-turn trimmers. A 470/68k feedback divider gives alpha = 0.993 and a design Q of about 36 (about 5 Hz bandwidth). The SMD parts on the front of the board were reflowed on a hot plate; the back side and the through-hole parts were hand soldered.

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

- `index.html` – the project page (hero, idea, guitar, filter, PCB, testing, problems, demo)
- `style.css` – the page styling
- `assets/` – photos, KiCad renders, schematic, and two short demo GIFs
- `pcb/4018/` – KiCad project for the filter board: `4018.kicad_sch`, `4018.kicad_pcb`, `4018.kicad_pro`, schematic PDF, netlist and 3D renders
- `pcb/lib/`, `pcb/components/` – the custom symbols, footprints and STEP models the project uses (LM324, TC7660, 3296W trimmers)
- `README.md` – this file

## Hosting

The site is plain HTML/CSS with no build step. `index.html` sits at the repo root, so GitHub Pages can serve it directly from the `main` branch root (Settings → Pages → Deploy from a branch → `main` / `(root)`).
