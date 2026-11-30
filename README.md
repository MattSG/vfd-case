# VFD clock desk case

A 3D-printable desk stand for a 93.8 × 28.8 mm VFD clock PCB and its tinted acrylic front. The face tilts back 15° toward you, a curved back lip stops it tipping, the USB-C cable runs out the back, and there's a press-button on top.

![Rendered case](guide/render-front.png)

**3D preview:** GitHub opens STL files in an interactive viewer. Click [the full assembly](preview/vfd-case-assembled.stl) or [just the printed case](preview/case.stl), then drag to rotate. (GitHub can't embed the viewer inside a README.)

## 1. Buy

| Qty | Part | Notes |
|---|---|---|
| 4 | M3 × 16 button-head screw, black (ISO 7380) | 2 mm hex key |
| 4 | M3 heat-set insert, 5.7 mm long, for a Ø4.0 mm hole | e.g. Ruthex RX-M3x5.7 |
| 4 | M3 round spacer, 8 mm long, unthreaded, OD 5 mm (6 mm max) | Nylon is fine, or print them: [`print/spacer.3mf`](print/spacer.3mf) |
| 4 | Ø6 × 2 mm self-adhesive rubber bumper | The common small round size |
| 1 | USB-C cable | |

You also need the clock PCB and the 1.8 mm acrylic front panel that came with it. No nuts are needed, because the inserts take the thread.

## 2. Print

Both files are already oriented for printing. Open them in your slicer as they are.

| File | Material | Settings |
|---|---|---|
| [`print/case.3mf`](print/case.3mf) | PLA or PETG | 0.2 mm layers, 3–4 walls, 15–20 % infill. **Supports:** on, set to *everywhere*, tree or organic. They're only needed under the roof of the front opening, and they come out through the front. |
| [`print/button-cap.3mf`](print/button-cap.3mf) | Same | 0.12 mm layers. No supports. It prints standing on its flat underside (tab included), leaning 15° — that's intended. Add a brim if your bed is fussy. |
| [`print/spacer.3mf`](print/spacer.3mf) (optional, print 4) | Same | Ø6 × 8 mm tube with a Ø3.2 mm bore, standing upright. 0.12 mm layers, 100 % infill, no supports. Only if you're not buying spacers: the length sets where the acrylic sits, so check they're 8.0 mm. |

**Print the cap first**, since it's tiny. Once the case is done, check that the cap slides freely in the case's button hole. If it binds, see the fix in the assembly guide.

## 3. Assemble

The full illustrated walk-through is in **[ASSEMBLY.md](ASSEMBLY.md)**. In short:

1. Melt the 4 inserts into the bosses inside the case, using a soldering iron at about 220 °C.
2. Push the button cap up into its hole from inside, flat side of its flange toward the near (left) end of the case.
3. Seat the PCB, VFD forward, with the USB-C port at the back lower left. Press it to the bottom of the opening as it starts in.
4. Put a spacer on each corner hole, then lay the acrylic on top.
5. Fit the 4 screws through the acrylic, spacers and PCB into the inserts. Snug, not tight.
6. Stick a rubber foot in each corner recess underneath. Plug in the cable.

![Exploded view](guide/exploded.png)

## Design notes

- **Fits and clearances:** these allow for FDM tolerance and were checked in CAD with an interference check across every part.
  - PCB and acrylic pocket: 0.4 mm each side.
  - USB-C cutout: 0.75 mm each side around the port (a standard vertical SMD USB-C, 8.94 × 3.26), to allow for hand-measured position.
  - Button cap in its bore: 0.3 mm each side.
  - Button cap: retained by a hidden 0.8 mm D-shaped flange, round except for a flat that clears the top-left insert boss. It sits in a matching pocket under the top wall, so the cap can lift about 0.35 mm before the flange catches, whichever way it's pushed. The cap's underside is one flat face, parallel to the board, so it prints without supports and the board's button slides under it.
- **Assembly checked as motion, not just the final position.** Each part was swept along its real path and checked for collisions at every step. The cap clears the boss on the way in. The board's button clears the case as the PCB slides in: it passes the front edge with the board pressed to the bottom of the opening (0.2 mm clear), then runs in a 3 mm groove in the ceiling. The groove stops behind the acrylic, so the face is untouched. Pressing the cap reaches the board's button after 0.2 mm.
- **Insert holes:** 7 mm deep for 5.7 mm inserts, so displaced plastic has somewhere to go.
- **Hardware is modelled to its real shape:** the inserts have Ruthex's two opposite-hand knurled bands (Ø4.6 over a Ø3.9 core) and an M3 thread, and the bolts are ISO 7380 button heads with a 2 mm hex socket and a full M3 thread. The interference check therefore reports two intended overlaps per corner: the knurl in its Ø4.0 hole (that's how a heat-set insert grips) and the bolt's thread in the insert's.
- **Edges:** every exterior edge is rounded at 2 mm. The 10 mm curve at the back is the one exception.
- **Cable clearance:** with the feet fitted, the USB-C plug clears the desk by 2.2 mm.

## Files

| Path | What |
|---|---|
| `print/` | The print files: case, button cap and optional spacer |
| `preview/` | Lighter STL meshes for GitHub's 3D viewer. These are not for printing |
| `export/vfd-case-assembly.step` / `.glb` | The full assembly, for other CAD tools or 3D viewers |
| `export/acrylic-front.dxf` | The 1.8 mm acrylic front panel, 1:1 in mm, for laser cutting: 93.8 × 28.8 outline, R2.12 corners, 4 × Ø3 holes |
| `guide/` | Renders and assembly-step images |
| `guide/pcb-drawing.pdf` | Dimensioned drawing of the PCB on its own, 2 sheets (also as `pcb-drawing-front.png` / `-back.png`) |
| `pcb.sc` | The PCB on its own, flat, with that drawing |
| `vfd-case.sc` | The SolidCraft design, with components and explode views (`Exploded`, `Step 1`–`Step 8`) |
| `pcb.json`, `case.json`, `assembly.json` | Scripts that rebuild the design from scratch, in that order. Run each with a SolidCraft MCP `batch` call using `path` |
