# OSH Park 2-Layer FR-4 KiCad Template

KiCad project template for **OSH Park's 2-layer service**: 1.6 mm FR4, 1 oz copper, ENIG, purple SMOBC mask. Constraints follow OSH Park's published KiCad design-rule table (6 mil trace/space, 5 mil annular, 20 mil via, 10 mil drill). (December 2026.)

Files are KiCad 8 format; KiCad 10 opens and migrates them on first save.

## Installation

Copy the `OSH_Park_2Layer/` directory into your user template path, then
File → New Project from Template → User Templates:

```
Linux:   ~/.local/share/kicad/10.0/template/
Windows: %USERPROFILE%\Documents\KiCad\10.0\template\
```

Or copy/rename the project files directly.

## Stackup (2-layer, 1.6 mm nominal)

2-layer FR4 build. The published stackup is 1.524 mm core with 1 oz copper; nominal board thickness is 1.6 mm.

| Ref  | Layer | Thickness | er |
|------|-------|----------:|----|
| TOP | Copper 1 oz | 0.0356 mm |  |
|  | FR-4 core | 1.5240 mm | 4.5 |
| BOT | Copper 1 oz | 0.0356 mm |  |

## Surface / material

ENIG finish, purple SMOBC soldermask. OSH Park ships 2-layer boards on FR4 with 1 oz copper. Mask expansion is 2 mil (0.0508 mm); the minimum mask web is 4 mil (0.1016 mm).

## Global DRC constraints (Board Setup → Constraints)

Value = template setting. Spec ref = OSH Park design-rule table. `[dru]` = enforced in `.kicad_dru`.

| Constraint / where set | Value | OSH Park spec | Spec value |
|---|---|---|---|
| Min track width (global) | 0.1524 mm | Minimum track width | 0.1524 mm (6 mil) |
| Min clearance (global) | 0.1524 mm | Minimum clearance | 0.1524 mm (6 mil) |
| Min connection width (global) | 0.1524 mm | Minimum connection width | 0.1524 mm (6 mil) |
| Min via diameter (global) | 0.508 mm | Minimum via diameter | 0.508 mm (20 mil) |
| Min via drill (global) | 0.254 mm | Minimum through hole | 0.254 mm (10 mil) |
| Min via annular ring (global) | 0.127 mm | Minimum annular ring | 0.127 mm (5 mil) |
| PTH annular ring `[dru]` | 0.127 mm | Minimum annular ring | 0.127 mm (5 mil) |
| Min hole-to-hole (global) | 0.127 mm | Hole to hole clearance | 0.127 mm (5 mil) |
| Copper to hole (global) | 0.127 mm | Copper to hole clearance | 0.127 mm (5 mil) |
| Copper to edge (global) | 0.381 mm | Board edge keepout | 0.381 mm (15 mil) |
| Mask expansion (board) | 0.0508 mm | Mask expansion | 0.0508 mm (2 mil) |
| Mask web (global) | 0.1016 mm | Minimum soldermask web | 0.1016 mm (4 mil) |
| Silk line width `[dru]` | 0.127 mm | Silkscreen minimum line width | 0.127 mm (5 mil) |

## Custom rules (.kicad_dru)

- PTH pad annular ring >= 0.127 mm (5 mil)
- Silkscreen line width >= 0.127 mm (5 mil)
- No blind/buried/micro vias (2-layer service)

## Track width presets

0.1524 (6 mil) — 0.2 (default) — 0.25 — 0.3 — 0.4 — 0.5 — 0.8 — 1.0 — 1.5 — 2.0 mm

## Via presets

| Pad / Drill | Use |
|---|---|
| 0.508 / 0.254 | **minimum** (6 mil / 20 mil via) |
| 0.60 / 0.30 | default |
| 0.80 / 0.40 | power |
| 1.20 / 0.60 | high current / thermal |

## Net classes

- Default 0.2/0.2 mm, via 0.6/0.3
- Signal_Fine 0.1524/0.1524 mm (6 mil), via 0.508/0.254
- Power 0.5/0.2 mm, via 0.8/0.4
- HighCurrent 1.0/0.25 mm, via 1.2/0.6

## Not supported

- Blind/buried/micro vias (2-layer service)

## Sources

- [OSH Park KiCad design rules](https://docs.oshpark.com/design-tools/kicad/kicad-design-rules/)
- [OSH Park two-layer service](https://docs.oshpark.com/services/two-layer/)
