# Eurocircuits STANDARD Pool 8-Layer Class 8 KiCad Template

KiCad project template targeting Eurocircuits **pattern class 8** on the STANDARD pool (S + DZ + RF): 0.10 mm track/space, 0.10 mm OAR/IAR (EC), 0.20 mm IPI. Class 8 is finer than class 6 and costs more, but remains in the STANDARD pool. FR4 1.6 mm, ENIG, EU manufacturing. (December 2026.)

Files are KiCad 8 format; KiCad 10 opens and migrates them on first save.

## Installation

Copy the `Eurocircuits_8Layer_Class8/` directory into your user template path, then
File → New Project from Template → User Templates:

```
Linux:   ~/.local/share/kicad/10.0/template/
Windows: %USERPROFILE%\Documents\KiCad\10.0\template\
```

Or copy/rename the project files directly.

## Stackup (8-layer, 1.6 mm)

Eurocircuits assigns the exact multilayer stackup per order; this is a generic symmetric 1.6 mm model for DRC/impedance pre-check.

| Ref  | Layer | Thickness | er |
|------|-------|----------:|----|
| TOP | Copper 1 oz | 0.035 mm |  |
|  | Prepreg 1080 x2 | 0.140 mm | 4.0 |
| IN1 | Copper 1 oz | 0.035 mm |  |
|  | Core FR-4 | 0.200 mm | 4.4 |
| IN2 | Copper 1 oz | 0.035 mm |  |
|  | Prepreg 1080/2116/1080 | 0.255 mm | 4.1 |
| IN3 | Copper 1 oz | 0.035 mm |  |
|  | Core FR-4 | 0.200 mm | 4.0 |
| IN4 | Copper 1 oz | 0.035 mm |  |
|  | Prepreg 1080/2116/1080 | 0.255 mm | 4.1 |
| IN5 | Copper 1 oz | 0.035 mm |  |
|  | Core FR-4 | 0.200 mm | 4.4 |
| IN6 | Copper 1 oz | 0.035 mm |  |
|  | Prepreg 1080 x2 | 0.140 mm | 4.0 |
| BOT | Copper 1 oz | 0.035 mm |  |

## Surface / material

ENIG, FR-4. Eurocircuits assigns the laminate and prepreg per order; confirm the stackup in the configurator.

## Global DRC constraints (Board Setup → Constraints)

Value = template setting. Spec ref = Eurocircuits class-8 classification. `[dru]` = enforced in `.kicad_dru`.

| Constraint / where set | Value | EC class-8 code | Spec value |
|---|---|---|---|
| Min track width (global) | 0.10 mm | OTW (outer track width) | 0.10 mm |
| Min clearance (global) | 0.10 mm | OTT/OTP/OPP (outer spacing) | 0.10 mm |
| Outer annular ring `[dru]` | 0.15 mm | OAR (0.10 EC + 0.05 tool) | 0.10 mm |
| Min via drill (global) | 0.25 mm | smallest final hole (class C) | 0.25 mm |
| Via annular ring (global) | 0.15 mm | OAR (0.10 EC + 0.05 tool) | 0.10 mm |
| IPI hole to copper `[dru]` | 0.25 mm | IPI (0.20 EC + 0.05 tool) | 0.20 mm |
| Drill spacing `[dru]` | 0.35 mm | drill-to-drill (0.25 + 0.10 tool) | 0.25 mm |
| NPTH annular ring `[dru]` | 0.30 mm | NPTH recommended ring | 0.30 mm |
| Copper to edge `[dru]` | 0.25 / 0.40 mm | copper to board edge, outer / inner | 0.25 / 0.40 mm |
| Inner annular ring `[dru]` | 0.15 mm | IAR (0.10 EC + 0.05 tool) | 0.10 mm |
| Inner track/space `[dru]` | 0.10 mm | ITW / ITT-ITP-IPP | 0.10 mm |
| Silk line / text `[dru]` | 0.10 / 1.0 mm | silkscreen | 0.10 / 1.0 mm |

## Custom rules (.kicad_dru)

- Outer annular ring >= 0.15 mm (EC OAR 0.10 + 0.05 tool)
- Inner annular ring >= 0.15 mm (EC IAR 0.10 + 0.05 tool)
- Inner track width / spacing >= 0.10 mm (ITW / ITT-ITP-IPP)
- IPI hole to copper >= 0.25 mm (EC 0.20 + 0.05 tool)
- Drill spacing >= 0.35 mm (EC 0.25 toolsize + 0.10)
- NPTH annular ring >= 0.30 mm
- Copper to board edge >= 0.25 mm outer / 0.40 mm inner
- Silk line width >= 0.10 mm, text height >= 1.0 mm

## Track width presets

0.10 (min) — 0.125 — 0.15 — 0.2 — 0.25 — 0.3 — 0.4 — 0.5 — 0.8 — 1.0 — 1.5 — 2.0 mm

## Via presets

| Pad / Drill | Use |
|---|---|
| 0.55 / 0.25 | **class-8 minimum** (0.15 mm KiCad ring) |
| 0.60 / 0.30 | default |
| 0.90 / 0.50 | component / power |
| 1.20 / 0.60 | high current |

## Net classes

- Default 0.15/0.15 mm, via 0.6/0.3
- Signal_Fine 0.10/0.10 mm, via 0.55/0.25
- Power 0.5/0.2 mm, via 0.9/0.5
- HighCurrent 1.0/0.25 mm, via 1.2/0.6

## Pattern / drill class

STANDARD pool, pattern class 8 (OTW/OTT/ITW/ITT 0.10 mm, OAR/IAR 0.10 mm EC,
IPI 0.20 mm). Class 8 is available in S + DZ + RF at a higher price than class 6;
classes 9/10 are not offered. Staying at class 8 keeps the board in the STANDARD
pool; do not relax the rules beyond this table.

## Not supported

- Blind/buried vias not in the standard pool (available in On demand)
- Copper to edge below 0.25 mm (outer) / 0.40 mm (inner) needs special handling

## Sources

- [Eurocircuits Classification / Design Guide](https://www.eurocircuits.com/de/technische-richtlinien/leitfaden-leiterplattendesign/klassifizierung/)
