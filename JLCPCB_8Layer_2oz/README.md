# JLCPCB 8-Layer FR-4 2 oz KiCad Template

KiCad project template for **JLCPCB's 8-layer FR-4 2 oz copper** service. 2 oz outer copper, 0.5 oz inner (multilayer), 1.6 mm, HASL with lead. Rules follow the JLCPCB 2 oz column (0.16 mm 2-layer / 0.15 mm multilayer track/space, 0.254 mm PTH annular, 0.20 mm mask bridge). (December 2026.)

Files are KiCad 8 format; KiCad 10 opens and migrates them on first save.

## Installation

Copy the `JLCPCB_8Layer_2oz/` directory into your user template path, then
File → New Project from Template → User Templates:

```
Linux:   ~/.local/share/kicad/10.0/template/
Windows: %USERPROFILE%\Documents\KiCad\10.0\template\
```

Or copy/rename the project files directly.

## Stackup (8-layer, 1.6 mm, 2 oz outer)

Stackup values are the standard JLC build adjusted for 2 oz outer copper; confirm the exact build in the order flow.

| Ref  | Layer | Thickness | er |
|------|-------|----------:|----|
| TOP | Copper 2 oz | 0.0700 mm |  |
|  | Prepreg 2116 | 0.1164 mm | 4.16 |
| IN1 | Copper 0.5 oz | 0.0152 mm |  |
|  | Core FR-4 | 0.2770 mm | 4.6 |
| IN2 | Copper 0.5 oz | 0.0152 mm |  |
|  | Prepreg 1080 x2 | 0.1528 mm | 4.1 |
| IN3 | Copper 0.5 oz | 0.0152 mm |  |
|  | Core FR-4 | 0.2770 mm | 4.6 |
| IN4 | Copper 0.5 oz | 0.0152 mm |  |
|  | Prepreg 1080 x2 | 0.1528 mm | 4.1 |
| IN5 | Copper 0.5 oz | 0.0152 mm |  |
|  | Core FR-4 | 0.2770 mm | 4.6 |
| IN6 | Copper 0.5 oz | 0.0152 mm |  |
|  | Prepreg 2116 | 0.1164 mm | 4.16 |
| BOT | Copper 2 oz | 0.0700 mm |  |

## Surface / material

HASL with lead over 2 oz outer copper; green LPI soldermask. ENIG is available as an order option.

## Global DRC constraints (Board Setup → Constraints)

Value = template setting. Spec ref = JLCPCB 2 oz capability matrix. `[dru]` = enforced in `.kicad_dru`.

| Constraint / where set | Value | JLCPCB spec row | Spec value |
|---|---|---|---|
| Min track width (global) | 0.15 mm | Min. track width and spacing (2 oz) | 0.15 mm |
| Min clearance (global) | 0.15 mm | Min. track width and spacing (2 oz) | 0.15 mm |
| Min via diameter / drill (global) | 0.45 / 0.20 mm | Min. via hole/diameter (multilayer) | 0.15 / 0.25 mm* |
| Min via annular ring (global) | 0.125 mm | derived (dia−drill)/2 | -- |
| PTH annular ring `[dru]` | 0.254 mm | PTH annular ring (multilayer 2 oz) | 0.254 mm |
| Via hole-to-hole (global) | 0.20 mm | Via Hole-to-Hole Spacing | 0.20 mm |
| PTH pad hole-to-hole `[dru]` | 0.45 mm | Pad Hole-to-Hole Spacing | 0.45 mm |
| PTH hole to track `[dru]` | 0.28 mm | PTH to Track | 0.28 mm |
| PTH hole to copper, inner `[dru]` | 0.30 mm | Inner layer PTH pad hole to copper | 0.30 mm |
| Via hole to copper (global) | 0.20 mm | Inner layer via hole to copper clearance | 0.20 mm |
| SMD pad-to-pad `[dru]` | 0.15 mm | SMD pad to pad clearance (diff. nets) | 0.15 mm |
| NPTH min drill `[dru]` | 0.50 mm | Min. Non-plated holes | 0.50 mm |
| Copper to routed edge (global) | 0.20 mm | Routed | 0.20 mm |
| Drill to edge `[dru]` | 0.50 mm | design margin (spec: copper 0.2 mm) | -- |
| Silk line / text (global+dru) | 0.15 / 1.0 mm | Minimum Line Width / Minimum text height | 0.15 / 1.0 mm |
| Pad to silkscreen (global) | 0.15 mm | Pad To Silkscreen | 0.15 mm |
| Mask expansion (board) | 1:1 (0) | Soldermask Expansion | 1:1 |
| Mask bridge / sliver (global) | 0.20 mm | Soldermask bridge (2 oz) | 0.20 mm |

## Custom rules (.kicad_dru)

- PTH pad hole-to-hole >= 0.45 mm
- PTH annular ring >= 0.254 mm (2 oz absolute minimum)
- PTH hole to track >= 0.28 mm
- PTH hole to copper, inner layers >= 0.30 mm
- SMD pad-to-pad (different nets) >= 0.15 mm
- NPTH drill >= 0.50 mm
- No via in SMD pad (unfilled via-in-pad wicks solder)
- Drills >= 0.50 mm from board edge (margin)
- Silkscreen text >= 0.15 mm / 1.0 mm
- Mask bridge >= 0.20 mm (2 oz)

## Track width presets

0.15 (2 oz min) — 0.2 (default) — 0.25 — 0.3 — 0.4 — 0.5 — 0.8 — 1.0 — 1.5 — 2.0 mm

## Via presets

| Pad / Drill | Use |
|---|---|
| 0.45 / 0.20 | **minimum** (no-surcharge floor) |
| 0.60 / 0.30 | default |
| 0.80 / 0.40 | power |
| 1.20 / 0.60 | high current / thermal |

## Net classes

- Default 0.2/0.2 mm, via 0.6/0.3
- Signal_Fine 0.15/0.15 mm (2 oz minimum), via 0.45/0.2
- Power 0.5/0.2 mm, via 0.8/0.4
- HighCurrent 1.0/0.25 mm, via 1.2/0.6

## Order defaults (quote page)

| Option | Default |
|---|---|
| Material / TG | FR-4, 2 oz outer / 0.5 oz inner |
| Thickness | 1.6 mm |
| Min track/space | 0.15 mm (2 oz) |
| Min hole | 0.3 mm |
| Surface finish | HASL with lead |
| Mask bridge | 0.20 mm (2 oz) |

## Ordering notes

2 oz outer / 0.5 oz inner copper. The stackup is derived from the standard JLC 1 oz build (outer copper +0.035 mm, core adjusted to keep 1.6 mm); confirm the exact 2 oz build in the JLC order flow before impedance-controlled work.

## Not supported

- Blind/buried/microvias (standard FR-4 = through vias only)
- No precomputed impedance classes; use the JLCPCB calculator for the 2 oz stack

## Sources

- [JLCPCB PCB Capabilities](https://jlcpcb.com/capabilities/pcb-capabilities)
- [JLCPCB quote](https://cart.jlcpcb.com/quote)
