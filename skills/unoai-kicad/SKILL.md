---
name: unoai-kicad
description: PCB and EDA work — design, inspect, DRC-check, autoroute or export a KiCad board or schematic. Use automatically when a task involves a PCB, schematic, gerber, drill file, footprint, routing, autoroute, or KiCad; do not ask the user to pick a tool.
---

# KiCad is installed — use it without being asked

When a request involves a PCB, schematic, gerber/drill files, footprints, DRC,
or "auto route"/"autoroute", go straight to the installed toolchain. Never ask
"which PCB tool should I use?" — this is the tool.

- `kicad-cli` — headless CLI (10.x on the VPS host and the Mac; 9.x inside the
  Linux personal runtime). Runs without a display.
- `python3 -c "import pcbnew"` (on macOS, KiCad.app's bundled Python 3.9) —
  KiCad's API for creating/editing boards and for Specctra DSN export/import.
- `kicad-autoroute BOARD.kicad_pcb [--out ROUTED.kicad_pcb] [--passes N] [--threads N]`
  — exports DSN, runs Freerouting, imports the SES and saves the routed board.
  The source board is untouched unless `--out` names it.
- Symbol/footprint libraries are installed; the VPS host also has 3D models and docs.

## Typical flow

1. Create or copy a `.kicad_pcb` (use a small `pcbnew` script when none exists;
   add a rectangular Edge.Cuts outline, pads, and a net so the board is routable).
2. Inspect: `kicad-cli pcb drc board.kicad_pcb -o drc.txt --severity-all`.
3. Autoroute: `kicad-autoroute board.kicad_pcb --out routed.kicad_pcb`.
4. Re-check: `kicad-cli pcb drc routed.kicad_pcb -o drc-routed.txt --severity-all`.
5. Export what was asked:
   - `kicad-cli pcb export gerbers -o gerbers/ routed.kicad_pcb`
   - `kicad-cli pcb export drill -o gerbers/ routed.kicad_pcb`
   - `kicad-cli pcb export pdf -o board.pdf routed.kicad_pcb`
   - `kicad-cli pcb export step -o board.step routed.kicad_pcb` (or `svg`, `pos`)
   - `kicad-cli sch export pdf|svg|netlist|bom` for schematics.

## Report evidence, not vibes

Read the DRC report and report the real result: number of tracks/vias the router
produced and the violations that remain. Synthetic boards without a schematic
legitimately show footprint/parity warnings — say which ones are expected. Never
claim routing or DRC passed without the command output that proves it.

## Constraints

- The VPS is headless: never try to open the KiCad GUI there. On the Mac the
  apps exist if a human explicitly wants the GUI.
- Freerouting is a separate engine. If `kicad-autoroute` says it is missing or
  failed, report that plainly; do not pretend to have routed.
- GitHub is unreachable from the VPS. Never try to download KiCad or Freerouting
  there; updates are staged from the Mac by the deploy tooling.

## Other installed apps — same rule

Use the installed application when the task matches, without asking: LibreOffice
(`soffice`/`libreoffice`) for Office documents and conversions, Poppler
(`pdftoppm`, `pdftotext`, `pdfinfo`) for PDF rendering/extraction, `rg` for
searches, Python with Pillow/matplotlib for images and charts. The
`unoai-documents` skill covers document authoring in the Linux runtime. Prefer
the installed tool over asking the user how they want it done.
