# PCBWay 8-Layer FR-4 2 oz KiCad Template

KiCad project template for **PCBWay's 8-layer FR-4 2 oz** service. 2 oz outer copper, 1 oz inner, 1.6 mm, HASL with lead. Rules follow the PCBWay 70 µm outer column (7/8 mil track/space, 12 mil PTH ring, 5 mil mask bridge). (December 2026.)

Files are KiCad 8 format; KiCad 10 opens and migrates them on first save.

## Installation

Copy the `PCBWay_8Layer_2oz/` directory into your user template path, then
File → New Project from Template → User Templates:

```
Linux:   ~/.local/share/kicad/10.0/template/
Windows: %USERPROFILE%\Documents\KiCad\10.0\template\
```

Or copy/rename the project files directly.

## Stackup (8-layer, 1.6 mm, 2 oz outer)

Stackup values keep the standard PCBWay dielectrics and increase the outer copper to 2 oz; confirm the exact build in the quote.

| Ref  | Layer | Thickness | er |
|------|-------|----------:|----|
| TOP | Copper 2 oz | 0.070 mm |  |
|  | Prepreg 2116 RC58 | 0.1195 mm | 4.45 |
| IN1 | Copper 1 oz | 0.035 mm |  |
|  | Core FR-4 | 0.2300 mm | 4.6 |
| IN2 | Copper 1 oz | 0.035 mm |  |
|  | Prepreg 7628 RC46 | 0.1750 mm | 4.74 |
| IN3 | Copper 1 oz | 0.035 mm |  |
|  | Core FR-4 | 0.2300 mm | 4.6 |
| IN4 | Copper 1 oz | 0.035 mm |  |
|  | Prepreg 7628 RC46 | 0.1750 mm | 4.74 |
| IN5 | Copper 1 oz | 0.035 mm |  |
|  | Core FR-4 | 0.2300 mm | 4.6 |
| IN6 | Copper 1 oz | 0.035 mm |  |
|  | Prepreg 2116 RC58 | 0.1195 mm | 4.45 |
| BOT | Copper 2 oz | 0.070 mm |  |

## Surface / material

HASL with lead over 2 oz outer copper; green LPI soldermask. ENIG is available as an order option.

## Global DRC constraints (Board Setup → Constraints)

Value = template setting. Spec ref = PCBWay 70 µm capability matrix. `[dru]` = enforced in `.kicad_dru`.

| Constraint / where set | Value | PCBWay spec row | Spec value |
|---|---|---|---|
| Min track width / spacing (global) | 0.178 / 0.203 mm | Outer 70 µm normal (7/8 mil) | 0.178 / 0.203 mm |
| Min via diameter / drill (global) | 0.60 / 0.30 mm | via hole + 0.15 mm ring | 0.60 / 0.30 mm |
| Min via annular ring (global) | 0.15 mm | via (<=0.45 mm) weld ring | 0.127 mm (5 mil) |
| Min PTH drill (global) | 0.30 mm | normal CNC drill | 0.20-6.5 mm |
| PTH annular ring `[dru]` | 0.305 mm | component-hole weld ring (70 µm) | 0.305 mm (12 mil) |
| PTH pad hole-to-hole `[dru]` | 0.50 mm | component-hole spacing | 0.406 mm (16 mil) |
| Via hole-to-hole (global) | 0.28 mm | via (<=0.45 mm) spacing | 0.279 mm (11 mil) |
| PTH hole to track `[dru]` | 0.20 mm | hole to copper | 0.20 mm |
| PTH hole to copper, inner `[dru]` | 0.25 mm | inner isolation ring | 0.178-0.229 mm |
| SMD pad-to-pad `[dru]` | 0.15 mm | SMD pad spacing | 0.15 mm |
| NPTH min drill `[dru]` | 0.50 mm | min non-plated hole | 0.50 mm |
| Copper to routed edge (global) | 0.25 mm | CNC routing | 0.25 mm (0.20 medium) |
| Mask expansion (board) | 0.0508 mm | green solder mask opening | 0.0508 mm (2 mil) |
| Silk line / text height | 0.15 / 0.8 mm | legend | 0.15 / 0.8 mm |
| Mask dam / sliver (global) | 0.127 mm | green mask bridge (2 oz) | 0.127 mm (5 mil) |

## Custom rules (.kicad_dru)

- PTH pad hole-to-hole >= 0.50 mm
- PTH annular ring >= 0.305 mm (12 mil)
- Via hole-to-hole >= 0.28 mm
- PTH hole to copper, inner >= 0.25 mm
- PTH hole to track >= 0.20 mm
- SMD pad-to-pad >= 0.15 mm
- NPTH drill >= 0.50 mm
- No via in SMD pad
- Blind/buried/microvias disallowed
- Drills >= 0.50 mm from board edge
- Silkscreen >= 0.15 mm / 0.8 mm
- Mask expansion 0.0508 mm; mask dam 0.127 mm

## Track width presets

0.178 (70 µm min) — 0.2 (default) — 0.25 — 0.3 — 0.4 — 0.5 — 0.8 — 1.0 — 1.5 — 2.0 mm

## Via presets

| Pad / Drill | Use |
|---|---|
| 0.60 / 0.30 | **default** |
| 0.80 / 0.40 | power |
| 1.20 / 0.60 | high current / thermal |

## Net classes

- Default 0.25/0.25 mm, via 0.6/0.3
- Signal_Fine 0.178/0.203 mm (70 µm minimum), via 0.6/0.3
- Power 0.5/0.25 mm, via 0.8/0.4
- HighCurrent 1.0/0.3 mm, via 1.2/0.6

## Order defaults (quote page)

| Option | Default |
|---|---|
| Material / TG | FR-4, 2 oz outer / 1 oz inner |
| Thickness | 1.6 mm |
| Min track/space | 0.178 / 0.203 mm (70 µm) |
| Min hole | 0.3 mm |
| Surface finish | HASL with lead |
| Mask bridge | 0.127 mm (5 mil) |

## Ordering notes

2 oz outer / 1 oz inner copper. The stackup keeps the standard PCBWay dielectrics; confirm the exact 2 oz build in the quote before impedance-controlled work.

## Not supported

- Blind/buried/microvias (standard FR-4 = through vias only)
- HDI, flexible and rigid-flex (separate services)

## Sources

- [PCBWay PCB Capabilities](https://www.pcbway.com/capabilities.html)
- [PCBWay quote](https://www.pcbway.com/orderonline.aspx)
