# Eurocircuits STANDARD Pool 6-Layer FR-4 KiCad Template

KiCad project template targeting Eurocircuits **pattern class 6 / drill class C** -- the pooled **"PCB proto"** / **"STANDARD pool"** envelope. FR4 1.55 mm, ENIG, EU manufacturing (HU/DE). Constraints keep the design inside the cheapest pooled order. Ref: <https://www.eurocircuits.com/de/technische-richtlinien/leitfaden-leiterplattendesign/klassifizierung/> (December 2026).

Files are KiCad 8 format; KiCad 10 opens and migrates them on first save.

## Installation

Copy the `Eurocircuits_6Layer/` directory into your user template path, then
File → New Project from Template → User Templates:

```
Linux:   ~/.local/share/kicad/10.0/template/
Windows: %USERPROFILE%\Documents\KiCad\10.0\template\
```

## Stackup

Symmetric FR4 build to ~1.55 mm. Eurocircuits assigns the exact multilayer
stackup per order (pooled panel); confirm in the configurator before an
impedance-controlled run.

## Global DRC constraints (Board Setup → Constraints)

Value = template setting. Spec = Eurocircuits pattern/drill class 6 (STANDARD pool).
`[dru]` = enforced in `.kicad_dru`. Eurocircuits defines annular rings, IPI and
drill spacing from TOOLSIZE (= final hole + 0.1 mm for PTH). KiCad measures from
the finished hole, so the `.kicad_dru` values add 0.05 mm (rings, IPI) or 0.10 mm
(two drill tools) to enforce the same EC limit.

| Constraint / where set        | Value    | EC class-6 code                   | Spec value |
|-------------------------------|----------|-----------------------------------|------------|
| Min track width (global)      | 0.15 mm  | OTW (outer track width)           | 0.15 mm    |
| Min clearance (global)        | 0.15 mm  | OTT/OTP/OPP (outer spacing)       | 0.15 mm    |
| Outer annular ring `[dru]`    | 0.175 mm | OAR (0.125 EC + 0.05 tool)        | 0.125 mm   |
| Min via drill (global)        | 0.25 mm  | smallest final hole (class C)     | 0.25 mm    |
| Via annular ring (global)     | 0.175 mm | OAR (0.125 EC + 0.05 tool)        | 0.125 mm   |
| IPI hole to copper `[dru]`    | 0.25 mm  | IPI (0.20 EC + 0.05 tool)         | 0.20 mm    |
| Drill spacing `[dru]`         | 0.35 mm  | drill-to-drill (0.25 + 0.10 tool) | 0.25 mm    |
| NPTH annular ring `[dru]`     | 0.30 mm  | NPTH recommended ring             | 0.30 mm    |
| Copper to edge `[dru]`        | 0.25 / 0.40 mm | copper to board edge, outer / inner | 0.25 / 0.40 mm |
| Inner annular ring `[dru]`    | 0.175 mm | IAR (0.125 EC + 0.05 tool)        | 0.125 mm   |
| Inner track/space `[dru]`     | 0.15 mm  | ITW / ITT-ITP-IPP                 | 0.15 mm    |
| Silk line / text `[dru]`      | 0.10 / 1.0 mm | silkscreen                   | 0.10 / 1.0 mm |

## Custom rules (.kicad_dru)

- Outer annular ring >= 0.175 mm (EC OAR 0.125 + 0.05 tool)
- Inner annular ring >= 0.175 mm (EC IAR 0.125 + 0.05 tool)
- Inner track width / spacing >= 0.15 mm (ITW / ITT-ITP-IPP)
- IPI hole to copper >= 0.25 mm (EC 0.20 + 0.05 tool)
- Drill spacing >= 0.35 mm (EC 0.25 toolsize + 0.10)
- NPTH annular ring >= 0.30 mm
- Copper to board edge >= 0.25 mm outer / 0.40 mm inner
- Silk line width >= 0.10 mm, text height >= 1.0 mm

## Track width presets

0.15 (min) -- 0.2 (default) -- 0.25 -- 0.3 -- 0.4 -- 0.5 -- 0.8 -- 1.0 -- 1.5 -- 2.0 mm

## Via presets

| Preset      | Pad / Drill | Use                              |
|-------------|-------------|----------------------------------|
| 0.60 / 0.25 | **class-6 minimum** | 0.175 mm KiCad ring (EC 0.125) |
| 0.65 / 0.30 | **default** | general signal, 0.175 mm ring   |
| 0.90 / 0.50 | component / power  | 0.20 mm ring, more current |
| 1.20 / 0.60 | high current  | 0.30 mm ring, thermal / power |

Pad = final hole + 0.35 mm is the class-6 floor (hole + 0.1 mm tool + 2×0.125 mm OAR).

## Net classes

- Default 0.2/0.15 mm, via 0.65/0.3
- Signal_Fine 0.15/0.15 mm, via 0.60/0.25 (class-6 manufacturing floor)
- Power 0.5/0.2 mm, via 0.9/0.5
- HighCurrent 1.0/0.25 mm, via 1.2/0.6

## Pattern / drill class

STANDARD pool = pattern class 6, drill class C. Staying inside these keeps the
board poolable (cheapest). TECH pool (class 8, 0.10 mm track/space) and On demand
(class 9, 0.09 mm) exist but cost more and leave the pool -- loosen the rules
only if you order those services.

## Not supported (pooled)

- Blind/buried vias not in the standard pool (available in On demand).
- Copper to edge below 0.25 mm (outer) / 0.40 mm (inner) needs special handling.

## Sources

- [Eurocircuits Classification / Design Guide](https://www.eurocircuits.com/de/technische-richtlinien/leitfaden-leiterplattendesign/klassifizierung/)
