# OSH Park 4-Layer FR408 KiCad Template

KiCad project template for **OSH Park's 4-layer service**: 1.6 mm FR408HR, 1 oz outer / 0.5 oz inner copper, ENIG, purple SMOBC mask. Constraints follow OSH Park's published KiCad design-rule table (5 mil trace/space, 4 mil annular, 18 mil via, 10 mil drill). (December 2026.)

Files are KiCad 8 format; KiCad 10 opens and migrates them on first save.

## Installation

Copy the `OSH_Park_4Layer/` directory into your user template path, then
File → New Project from Template → User Templates:

```
Linux:   ~/.local/share/kicad/10.0/template/
Windows: %USERPROFILE%\Documents\KiCad\10.0\template\
```

Or copy/rename the project files directly.

## Stackup (4-layer, 1.6 mm nominal)

4-layer FR408HR build. The published stackup sums to ~1.54 mm; nominal board thickness is 1.6 mm.

| Ref  | Layer | Thickness | er |
|------|-------|----------:|----|
| TOP | Copper 1 oz | 0.0432 mm |  |
|  | Prepreg FR408HR 2113 | 0.1999 mm | 3.61 |
| IN1 | Copper 0.5 oz | 0.0175 mm |  |
|  | Core FR408HR | 0.9906 mm | 3.61 |
| IN2 | Copper 0.5 oz | 0.0175 mm |  |
|  | Prepreg FR408HR 2113 | 0.1999 mm | 3.61 |
| BOT | Copper 1 oz | 0.0432 mm |  |

## Surface / material

ENIG over bare copper (SMOBC), purple soldermask, FR408HR laminate (Dk 3.61 at 1 GHz). Mask expansion 2 mil (0.0508 mm); minimum mask web 4 mil.

## Global DRC constraints (Board Setup → Constraints)

Value = template setting. Spec ref = OSH Park design-rule table. `[dru]` = enforced in `.kicad_dru`.

| Constraint / where set | Value | OSH Park spec | Spec value |
|---|---|---|---|
| Min track width (global) | 0.127 mm | Minimum track width | 0.127 mm (5 mil) |
| Min clearance (global) | 0.127 mm | Minimum clearance | 0.127 mm (5 mil) |
| Min connection width (global) | 0.127 mm | Minimum connection width | 0.127 mm (5 mil) |
| Min via diameter (global) | 0.4572 mm | Minimum via diameter | 0.4572 mm (18 mil) |
| Min via drill (global) | 0.254 mm | Minimum through hole | 0.254 mm (10 mil) |
| Min via annular ring (global) | 0.1016 mm | Minimum annular ring | 0.1016 mm (4 mil) |
| PTH annular ring `[dru]` | 0.1016 mm | Minimum annular ring | 0.1016 mm (4 mil) |
| Min hole-to-hole (global) | 0.127 mm | Hole to hole clearance | 0.127 mm (5 mil) |
| Copper to hole (global) | 0.127 mm | Copper to hole clearance | 0.127 mm (5 mil) |
| Copper to edge (global) | 0.381 mm | Board edge keepout | 0.381 mm (15 mil) |
| Mask expansion (board) | 0.0508 mm | Mask expansion | 0.0508 mm (2 mil) |
| Mask web (global) | 0.1016 mm | Minimum soldermask web | 0.1016 mm (4 mil) |
| Silk line width `[dru]` | 0.127 mm | Silkscreen minimum line width | 0.127 mm (5 mil) |

## Custom rules (.kicad_dru)

- PTH pad annular ring >= 0.1016 mm (4 mil)
- Silkscreen line width >= 0.127 mm (5 mil)
- No blind/buried/micro vias in the standard 4-layer service

## Track width presets

0.127 (5 mil) — 0.15 — 0.2 (default) — 0.25 — 0.3 — 0.4 — 0.5 — 0.8 — 1.0 — 1.5 — 2.0 mm

## Via presets

| Pad / Drill | Use |
|---|---|
| 0.4572 / 0.254 | **minimum** (4 mil annular) |
| 0.60 / 0.30 | default |
| 0.80 / 0.40 | power |
| 1.20 / 0.60 | high current / thermal |

## Net classes

- Default 0.2/0.2 mm, via 0.6/0.3
- Signal_Fine 0.127/0.127 mm (5 mil), via 0.4572/0.254
- Power 0.5/0.2 mm, via 0.8/0.4
- HighCurrent 1.0/0.25 mm, via 1.2/0.6

## Not supported

- Blind/buried/micro vias in the standard 4-layer service

## Sources

- [OSH Park KiCad design rules](https://docs.oshpark.com/design-tools/kicad/kicad-design-rules/)
- [OSH Park four-layer service](https://docs.oshpark.com/services/four-layer/)
