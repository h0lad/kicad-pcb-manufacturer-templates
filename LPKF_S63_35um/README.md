# LPKF ProtoMat S63 2-Layer 35 µm Cu KiCad Template

KiCad project template for **2-sided isolation milling** on an LPKF ProtoMat
S63 -- bare copper, no post-processing, **tool-tiered** rules that keep routing
generous and tighten to a **0.15 mm RF end mill** pass on 35 µm Cu only where a
fine-pitch part forces it. LPKF specifies the 0.10 mm microcutter for **18 µm Cu**;
use the `LPKF_S63_18um` template for that stack. (December 2026.)

Files are KiCad 8 format; KiCad 10 opens and migrates them on first save.

## Installation

Copy the `LPKF_S63_35um/` directory into your user template path, then
File → New Project from Template → User Templates:

```
Linux:   ~/.local/share/kicad/10.0/template/
Windows: %USERPROFILE%\Documents\KiCad\10.0\template\
```

## Machine / process

LPKF isolation milling removes copper with a rotating cutter -- the narrowest
gap equals the cutter width at its tip:

| Tool             | Channel            | Notes                                           |
|------------------|--------------------|-------------------------------------------------|
| Microcutter      | 0.10–0.15 mm       | LPKF 115836; specified for **18 µm Cu**. On 35 µm Cu, 0.15 mm is the practical floor. |
| RF end mill      | 0.15 / 0.25 / 0.40 mm | Finest insulation on 35 µm Cu is the 0.15 mm end mill. |
| Universal cutter | 0.20–0.50 mm       | Standard isolation tool for 35 µm Cu. |
| Spiral drill     | 0.20–3.00 mm       | Through holes; 0.20 mm is the smallest standard drill. |
| Contour router   | 1.0 / 2.0 mm       | Outlines, cutouts and holes > 2.4 mm. |

Front-to-back registration ±0.02 mm, mechanical resolution 0.5 µm; LPKF's
current datasheet lists ±0.001 mm repeatability, the S63 service manual lists
±5 µm repeat accuracy. **0.15 mm is the 35 µm Cu floor**; the 0.10 mm microcutter
tier requires 18 µm Cu (see `LPKF_S63_18um`).

## Design targets

- FR-4 1.5 mm, 35 µm Cu, double-sided
- 0.20–0.50 mm universal cutter / 0.15 mm RF end mill for isolation
- 0.10–0.15 mm microcutter only on 18 µm Cu (separate template)
- Contour routing 1.0 / 2.0 mm router
- Rivet vias (hole 0.4→1.2 mm); bare copper -- no tin, mask, or silk

## Global DRC constraints (Board Setup → Constraints)

Driver = what sets the value. `[dru]` = enforced in `.kicad_dru`.

| Constraint / where set        | Value        | Driver                        |
|-------------------------------|--------------|-------------------------------|
| Min track / clearance (global)| 0.15 mm      | 0.15 mm RF end mill on 35 µm Cu (0.10 only on 18 µm) |
| Min component drill (global)  | 0.40 mm      | rivet-safe hole (drills go to 0.2 mm) |
| Min via pad / drill (global)  | 1.6 / 0.8 mm | rivet flange + robust drill   |
| Min annular ring (global)     | 0.40 mm      | unplated, ±0.02 mm registration |
| Hole-to-hole `[dru]`          | 0.60 mm      | two-sided soldering           |
| Copper to edge (global)       | 0.50 mm      | contour router                |
| Drill to edge `[dru]`         | 1.00 mm      | contour router                |
| Zone clearance (global)       | 0.50 mm      | rubout time                   |
| No via in SMD pad `[dru]`     | blocked      | unplated                      |

On 35 µm Cu, 0.15 mm is the fine-line floor. The 0.10 mm microcutter is
specified for 18 µm Cu; use the `LPKF_S63_18um` template for that stack.

## Custom rules (.kicad_dru)

- Hole-to-hole ≥ 0.60 mm (two-sided soldering)
- Drill to edge ≥ 1.00 mm (contour router margin)
- No via in SMD pad (unplated -- rivet can't go under a component)

## Track width presets

0.15 (35 µm min) -- 0.2 (fine) -- 0.25 -- 0.3 -- 0.4 (default) -- 0.5 -- 0.8 -- 1.0 -- 1.5 -- 2.0 -- 2.5 mm

## Via presets (rivets)

| Preset      | Pad / Drill | Use                           |
|-------------|-------------|-------------------------------|
| 1.6 / 0.8   | **default** | general signal, one rivet     |
| 1.8 / 1.0   | power       | larger flange for higher current |
| 2.2 / 1.2   | high current | maximum rivet size           |

Vias under SMD pads are **blocked** (`.kicad_dru`) -- unplated milling has no
barrel connection.

## Net classes

Tiered by cutter -- pick the coarsest class the layout allows:

| Class         | Track / Clear | Via      | Use                                          |
|---------------|---------------|----------|----------------------------------------------|
| Default       | 0.4 / 0.4     | 1.6/0.8  | general routing, single-pass safe            |
| Signal\_Fine  | 0.2 / 0.2     | 1.6/0.8  | **one universal-cutter pass**; use for 0.5 mm-pitch QFN |
| Signal\_Micro | 0.15 / 0.15   | 1.6/0.8  | micro cutter, per-job calibration, may need multiple passes |
| Power         | 0.8 / 0.5     | 1.8/1.0  | moderate current                              |
| HighCurrent   | 1.5 / 0.6     | 2.2/1.2  | max rivet size                                |

## Notes

- THT pads: enlarge/oval, solder both sides -- the top joint is the **only**
  through-connection. No THT pins under connector bodies.
- Internal corners take the router radius (0.5 / 1.0 mm).
- Mask/silk layers stay in the file for a later fab run; nothing milled for them.
- 2 layers only: unplated milling has no inner-layer path.

## Sources

- [LPKF DQ TechGuide -- In-House PCB Prototyping](https://www.lpkf.com/fileadmin/mediafiles/user_upload/products/pdf/DQ/DQ_TechGuide_EN.pdf) -- universal cutter 0.2 mm groove, drills 0.2→3 mm, rivet hole ≥0.4 mm and rivet OD 0.6→1.2 mm, 35 µm Cu.
- [LPKF ProtoMat S-series brochure](http://www.lasertecom.com/images/lpkf/PDF/2017-06-26-BRO_ProtoMat_S_EN.pdf) -- S63: 0.5 µm mechanical resolution, ±0.02 mm front-to-back registration, 60 000 rpm spindle, structures down to 100 µm.
- [LPKF product catalog 1026](https://www.solectro.se/Archive/Documents/Delkatalog/1026-LPKF%20product-catalog.pdf) -- tool list: microcutter 0.10–0.15 mm for 18 µm Cu, RF end mills 0.15/0.25/0.40 mm, universal cutter 0.20–0.50 mm, spiral drills 0.20–3.00 mm, contour router 1.0/2.0 mm.
- [ProtoMat S63 datasheet (GlobalSpec)](https://datasheets.globalspec.com/ds/lpkf-laser-electronics-ag/protomat-s63/40e7cf80-a1c2-4f6b-9876-31d7714f68e7) -- 4 mil traces/spacing common; drills to 6 mil depending on tooling.
- [Heidelberg KIP -- ProtoMat S63](https://www.kip.uni-heidelberg.de/service/elektronik/platinenfraese) -- no structures below 100 µm; 200 µm recommended; 1.5 mm / 35 µm stock.
- [LPKF ProtoMat S-series manual (Lumatron)](https://www.lumatron.eu/view/data/5762/LPKF%20Manuals/2406-protomat-s3-serie-manual-.pdf) -- resolution ±0.5 µm, repeat accuracy ±5 µm, reference-hole system ±20 µm.
- [eLab Siegen -- PCB production rules](https://elab-siegen.de/en/pcb-production/) -- same milling process in production at ~0.21→0.23 mm wire-to-wire, 0.4 mm min drill (Eagle DRU sets mirrored in `Standard_Regeln.dru` / `einfaches_Loeten_Regeln.dru`).
- [Fablab Enschede wiki -- PCB Milling](https://wiki.fablabenschede.nl/PCB_Milling) -- advises ≥0.25 mm track, via drill ≥0.7 mm, via pad ≥1.2 mm.
- [FabAcademy Kamplintfort -- LPKF S104 milling test](https://fabacademy.org/2024/labs/kamplintfort/students/frauke-wassmuth/assignments/assignment04.html) -- 0.2 mm cutter milled all test structures except the smallest clearance; marginal isolation needs multiple passes.
