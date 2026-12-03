# Multi-CB 8-Layer 8L-01 (1.7 mm) KiCad Template

KiCad project template for **Multi-CB's 8L-01 defined buildup**: 1.7 mm FR-4, 35 µm copper on all layers, HAL lead-free. Rules follow Multi-CB's Basic Design Rules (0.10 mm track/space, 0.20 mm drill, 0.40 mm via). (December 2026.)

Files are KiCad 8 format; KiCad 10 opens and migrates them on first save.

## Installation

Copy the `MultiCB_8Layer_8L-01/` directory into your user template path, then
File → New Project from Template → User Templates:

```
Linux:   ~/.local/share/kicad/10.0/template/
Windows: %USERPROFILE%\Documents\KiCad\10.0\template\
```

Or copy/rename the project files directly.

## Stackup (8-layer, 1.7 mm)

Multi-CB defined buildup 8L-01: 2×1080 (140 µm), 200 µm cores, 1080+2116+1080 (255 µm) sandwiches; 1.7 mm nominal.

| Ref  | Layer | Thickness | er |
|------|-------|----------:|----|
| TOP | Copper 35 µm | 0.035 mm |  |
|  | FR-4 2x1080 | 0.140 mm | 4.0 |
| IN1 | Copper 35 µm | 0.035 mm |  |
|  | FR-4 core | 0.200 mm | 4.4 |
| IN2 | Copper 35 µm | 0.035 mm |  |
|  | FR-4 1080+2116+1080 | 0.255 mm | 4.1 |
| IN3 | Copper 35 µm | 0.035 mm |  |
|  | FR-4 core | 0.200 mm | 4.4 |
| IN4 | Copper 35 µm | 0.035 mm |  |
|  | FR-4 1080+2116+1080 | 0.255 mm | 4.1 |
| IN5 | Copper 35 µm | 0.035 mm |  |
|  | FR-4 core | 0.200 mm | 4.4 |
| IN6 | Copper 35 µm | 0.035 mm |  |
|  | FR-4 2x1080 | 0.140 mm | 4.0 |
| BOT | Copper 35 µm | 0.035 mm |  |

## Surface / material

HAL lead-free (standard); ENIG is available as an order option. Green LPI soldermask and white legend. Multi-CB assigns the laminate and prepreg; the defined buildup is fixed for the named variant.

## Global DRC constraints (Board Setup → Constraints)

Value = template setting. Spec ref = Multi-CB Basic Design Rules (35 µm). `[dru]` = enforced in `.kicad_dru`.

| Constraint / where set | Value | Multi-CB spec | Spec value |
|---|---|---|---|
| Min track width (global) | 0.10 mm | Conductors, width | 0.10 mm (100 µm) |
| Min clearance (global) | 0.10 mm | Conductors, space | 0.10 mm (100 µm) |
| Min via diameter (global) | 0.40 mm | Via pad | 0.40 mm (400 µm) |
| Min via drill (global) | 0.20 mm | Via drill | 0.20 mm (200 µm) |
| Min via annular ring (global) | 0.10 mm | Via annular ring | 0.10 mm (100 µm) |
| PTH annular ring `[dru]` | 0.125 mm | Component-hole annular ring (+25 µm) | 0.125 mm |
| Min PTH drill (global) | 0.20 mm | Component hole | 0.20 mm (200 µm) |
| Copper to hole `[dru]` | 0.20 mm | Conductor/pad to hole (PTH, NPTH) | 0.20 mm |
| Copper to edge (global) | 0.20 mm | Conductor/pad to milling edge | 0.20 mm |
| Copper to scoring edge (global) | 0.50 mm | Conductor/pad to scoring edge | 0.50 mm |
| Min NPTH drill `[dru]` | 0.20 mm | NPTH min diameter | 0.20 mm |
| Min hole-to-hole (global) | 0.20 mm | design margin | -- |
| Mask expansion (board) | 0.05 mm | Solder-stop clearance (green) | 0.05 mm |
| Mask bridge (global) | 0.10 mm | Solder-stop bridge (green) | 0.10 mm |
| Silk line / text (global+dru) | 0.10 / 1.0 mm | Legend font width / height | 0.10 / 1.2 mm ideal |
| Silk to pad `[dru]` | 0.15 mm | Legend spacing to pad | 0.15 mm |

## Custom rules (.kicad_dru)

- PTH pad annular ring >= 0.125 mm (component hole +25 µm)
- PTH hole to track >= 0.20 mm
- Copper to board edge >= 0.20 mm (milling; scoring needs 0.50 mm)
- Silkscreen line width >= 0.10 mm, text height >= 1.0 mm, silk-to-pad >= 0.15 mm
- Hole-to-hole >= 0.20 mm (design margin; Multi-CB does not publish a spacing minimum)

## Track width presets

0.10 (min) — 0.125 — 0.15 — 0.2 (default) — 0.25 — 0.3 — 0.4 — 0.5 — 0.8 — 1.0 — 1.5 — 2.0 mm

## Via presets

| Pad / Drill | Use |
|---|---|
| 0.40 / 0.20 | **minimum** |
| 0.60 / 0.30 | default |
| 0.80 / 0.40 | power |
| 1.20 / 0.60 | high current / thermal |

## Net classes

- Default 0.15/0.15 mm, via 0.4/0.2
- Signal_Fine 0.10/0.10 mm (minimum), via 0.4/0.2
- Power 0.5/0.2 mm, via 0.8/0.4
- HighCurrent 1.0/0.25 mm, via 1.2/0.6

## Special production

Multi-CB's special production (data check required) supports 75/75 µm track/space,
150 µm drills, 330 µm via pads and 75-90 µm annular rings. Thick copper
70-400 µm uses coarser values from the Multi-CB matrix. This template is the
35 µm standard build.

## Not supported

- Blind/buried/microvias are special production; this template is through-via only
- Metal-core, flex and rigid-flex boards (separate technologies)
- Thick copper > 35 µm (separate profiles; Multi-CB publishes a 70-400 µm matrix)
- Impedance control (use the defined buildup and the Multi-CB impedance examples)

## Sources

- [Multi-CB Basic Design Rules (PDF)](https://www.multi-circuit-boards.eu/fileadmin/user_upload/downloads/leiterplatten_design-hilfe/Multi-CB-Leiterplatten_Basic-Design-Rules_en.pdf)
- [Multi-CB design parameters](https://www.multi-circuit-boards.eu/en/pcb-design-aid/design-parameters.html)
- [Multi-CB layer buildup](https://www.multi-circuit-boards.eu/en/pcb-design-aid/layer-buildup/standard-buildup.html)
