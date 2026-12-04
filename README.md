# The Corrupted Chord

Final project for EE 202L Linear Circuits (USC, Fall 2026) by Lana Gibbs and Isabella Wu.

<p><img src="assets/guitar-hero.jpg" height="440" alt="The finished guitar"> <img src="assets/pcb-front.jpg" height="440" alt="The assembled PCB"></p>

<p><img src="assets/playing.gif" height="440" alt="Playing the guitar"> <img src="assets/inside-box.gif" height="440" alt="Inside the box"></p>

A custom-box electric guitar (wooden neck through a red custom box, six strings, Seymour Duncan pickup, 1/4" jack to a small speaker) with an active twin-T notch filter on a custom PCB. The filter suppresses the open G string fundamental at 196 Hz while leaving the neighbouring notes (F# 185 Hz, G# 208 Hz) alone.

The board (id 4018) uses an LM324 (gain-10 preamp, two unity-gain buffers for the positive-feedback bootstrap, one spare), a TC7660 charge pump for the -9 V rail, and a twin-T with C = 0.22 uF, R2 = 3.77k fixed and R1/R3 as 5k 25-turn trimmers. A 470/68k feedback divider gives alpha = 0.993 and a design Q of about 36 (about 5 Hz bandwidth). The SMD parts on the front of the board were reflowed on a hot plate; the back side and the through-hole parts were hand soldered.

## What is in this repo

- `index.html` – the project page (hero, idea, guitar, filter, PCB, testing, problems, demo)
- `style.css` – the page styling
- `assets/` – photos, KiCad renders, schematic, and two short demo GIFs
- `pcb/4018/` – KiCad project for the filter board: `4018.kicad_sch`, `4018.kicad_pcb`, `4018.kicad_pro`, schematic PDF, netlist and 3D renders
- `pcb/lib/`, `pcb/components/` – the custom symbols, footprints and STEP models the project uses (LM324, TC7660, 3296W trimmers)
- `README.md` – this file

## Hosting

The site is plain HTML/CSS with no build step. `index.html` sits at the repo root, so GitHub Pages can serve it directly from the `main` branch root (Settings → Pages → Deploy from a branch → `main` / `(root)`).
