# AISLER 4-Layer 70µm HASL KiCad Template

KiCad project template matching **AISLER's 4-layer 70 µm copper, lead-free HASL** design rules. 70 µm outer / 35 µm inner copper; outer features 175 µm, inner features 125 µm. The 1.6 mm stackup is variable (AISLER selects prepreg/core stock); confirm the build in the quote. (December 2026.)

Files are KiCad 8 format; KiCad 10 opens and migrates them on first save.

## Installation

Copy the `Aisler_4Layer_70um_HASL/` directory into your user template path, then
File → New Project from Template → User Templates:

```
Linux:   ~/.local/share/kicad/10.0/template/
Windows: %USERPROFILE%\Documents\KiCad\10.0\template\
```

Or copy/rename the project files directly.

## Stackup (4-layer, 1.6 mm, 70 µm outer / 35 µm inner)

AISLER marks this stackup as variable: the prepreg/core stock changes with availability, so thickness and impedance vary. Outer copper is 70 µm, inner copper 35 µm.

| Ref  | Layer | Thickness | er |
|------|-------|----------:|----|
| TOP | Copper 70 µm | 0.070 mm |  |
|  | Prepreg 2×1080 (variable) | 0.140 mm | 4.0 |
| IN1 | Copper 35 µm | 0.035 mm |  |
|  | Core FR-4 (variable) | 1.200 mm | 4.55 |
| IN2 | Copper 35 µm | 0.035 mm |  |
|  | Prepreg 2×1080 (variable) | 0.140 mm | 4.0 |
| BOT | Copper 70 µm | 0.070 mm |  |

## Surface / material

**Lead-free HASL** (1–40 µm, uneven surface vs. ENIG). Soldermask dam ≥ 0.1 mm is required for HASL. Peters Elpemer soldermask; AISLER applies 50 µm mask expansion automatically.

## Global DRC constraints (Board Setup → Constraints)

Value = template setting. Spec ref = AISLER 4-layer 70 µm design-rules page. `[dru]` = enforced in `.kicad_dru`.

| Constraint / where set | Value | AISLER spec ref | Spec value |
|---|---|---|---|
| Min track width (global, inner) | 0.125 mm | min. tracewidth (in) | 0.125 mm |
| Min clearance (global, inner) | 0.125 mm | min. spacing copper/copper (in) | 0.125 mm |
| Outer track width `[dru]` | 0.175 mm | min. tracewidth (out) | 0.175 mm |
| Outer copper spacing `[dru]` | 0.175 mm | min. spacing copper/copper (out) | 0.175 mm |
| Min SMD pad (design) | 0.225 mm | min. SMD pad size | 0.225 mm |
| Min via diameter (global) | 0.55 mm | 0.25 drill + 2×0.15 ring | 0.55 mm* |
| Min via annular ring (global) | 0.15 mm | min. via annular ring | 0.15 mm |
| Min PTH drill (global) | 0.25 mm | min. PTH drill (>0.45 = PTH) | 0.50 mm* |
| PTH annular ring (global) | 0.30 mm | min. PTH annular ring | 0.30 mm |
| Min copper to edge (global) | 0.30 mm | min. copper to edge clearance | 0.30 mm |
| Min hole-to-hole (global) | 0.30 mm | min. drill spacing | 0.30 mm |
| NPTH to copper (global) | 0.25 mm | min. spacing NPTH/copper | 0.25 mm |
| Max PTH drill `[dru]` | 5.6 mm | max. PTH drill size | 5.6 mm |
| Buried/micro via `[dru]` | disallowed | Additional Notes | not supported |
| Soldermask margin `[dru]` | 0 (locked) | soldermask expansion (auto) | 50 µm auto |
| Silk text height (global) | 0.8 mm | min. silkscreen text height | 0.8 mm |
| Silk to pad (global) | 0.125 mm | min. spacing silkscreen/pad | 0.125 mm |

## Custom rules (.kicad_dru)

- Max PTH drill hole <= 5.6 mm
- Disallow buried vias
- Disallow micro vias
- Soldermask margin override must be 0
- Outer-layer track width >= 0.175 mm
- Outer-layer copper spacing >= 0.175 mm

## Track width presets

0.125 (inner min) — 0.175 (outer min) — 0.2 — 0.25 — 0.3 — 0.4 — 0.5 — 0.8 — 1.0 — 1.5 — 2.0 mm

## Via presets

| Pad / Drill | Use |
|---|---|
| 0.55 / 0.25 | **minimum** |
| 0.65 / 0.30 | default |
| 0.80 / 0.40 | power |
| 1.20 / 0.60 | high current / thermal |

## Net classes

- Default 0.175/0.175 mm, via 0.55/0.25
- Signal_Fine 0.125/0.125 mm (inner-layer minimum), via 0.55/0.25
- Power 0.5/0.2 mm, via 0.8/0.4
- HighCurrent 1.0/0.25 mm, via 1.2/0.6

## Not supported

- Buried / blind / micro / tented vias (through-vias only)
- User subpanels
- Press-fit / compliant-pin holes
- Countersunk / counterbore holes

## Sources

- [AISLER 4L 70 µm design rules](https://community.aisler.net/t/4-layer-70-m-hasl-design-rules/5773)
- [AISLER 4L 70 µm stackup](https://community.aisler.net/t/4-layers-1-6mm-70-m-stackup/5523)
