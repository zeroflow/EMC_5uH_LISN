# Ordering the 5µH LISN at JLCPCB

This folder makes the V1 R0 design orderable at JLCPCB (PCB + SMD assembly)
without touching any of the original design files. Everything here is
generated from the unmodified `5uH_LISN.kicad_sch`, `5uH_LISN.kicad_pcb` and
`Gerber_IPC356_BOM_camset/`.

| File | Use |
|---|---|
| `parts.csv` | Single source: every reference, who fits it (`jlc`, `hand`, `dnp`), LCSC number, MPN, original MPN, notes |
| `generate.py` | Builds `out/` from the KiCad files and `parts.csv` (Python 3, standard library only) |
| `out/gerbers.zip` | Upstream Gerber and drill files, zipped for upload |
| `out/jlc_bom.csv` | BOM for JLCPCB assembly (`jlc` parts only) |
| `out/jlc_cpl.csv` | Placement file for those parts |
| `out/hand_bom.csv` | Parts you solder yourself |
| `variant_lcsc.csv` | **Untested** option: all inductors assembled by JLCPCB with LCSC parts (see [below](#option-inductors-from-lcsc)) |
| `out/lcsc/` | BOMs and placement for that option; Gerbers as in `out/` |
| `variant_full.csv`, `out/full/` | **Untested** option: as `lcsc`, plus SMA and banana jacks assembled by JLCPCB (THT) |
| `addons.csv` | Accessories for measuring with the LISN (Mouser BOM import format), not part of the board |
| `out/order_bom.csv` | The same parts in the column names of Mouser's BOM import: `Quantity 1` = 1 LISN, `Quantity 2` = 10 LISNs |
| [`measurements/`](measurements/) | How a build from this folder performs: impedance, voltage division factor, crosstalk (NanoVNA, Touchstone files) |

`generate.py` refuses to write anything unless every reference in the
schematic and on the PCB appears exactly once in `parts.csv` and the values
match the schematic, and every `jlc` part has SMD pads only. `generate.py --check` reports stale files in `out/`.

## Who fits what

| `assembly` | Parts | Why |
|---|---|---|
| `jlc` (bottom side) | all resistors and capacitors, BAV99, GDT | jellybean SMD parts, 18 LCSC numbers |
| `hand` | 10 × Würth 744314110, 2 × Coilcraft 1008PS-105KLC, 2 × SMA, 6 × banana jack, case | not stocked at LCSC, or through-hole; the inductors are already excluded from the position file in the upstream layout |
| `dnp` | H1–H4 | mounting holes, no part |

All SMD parts sit on the **bottom** side, the SMA and banana jacks on the top.

## Ordering

1. **PCB:** upload `out/gerbers.zip`. 2 layers, 112.4 × 60.5 mm, 1.6 mm FR-4,
   1 oz copper. Any surface finish; the exposed copper along the bottom edge
   is the ground contact to the case.
2. **Assembly:** enable PCB Assembly, choose **Bottom side**, upload
   `out/jlc_bom.csv` and `out/jlc_cpl.csv`.
3. **Check the placement preview.** Only D1–D4 (BAV99) are orientation
   critical: pins 1 and 2 are both GND, so pin 3 (the common node) must sit on
   the single pad. Their `rot_offset` of 270° was taken from the JLCPCB preview
   on 2026-10-22. All other JLC parts are unpolarised two-terminal parts. If a
   rotation is wrong, put the correction into `rot_offset` in `parts.csv` and
   regenerate.
4. **Hand parts:** import `out/order_bom.csv` with Mouser's BOM tool. The
   column names follow Mouser's export format, so the mapping should be
   detected automatically. Other distributors: map the columns by hand.
   The Coilcraft 1008PS-105KRC (L6/L12) was not in stock at Mouser on
   2026-10-22 (lead time 9 weeks); plan the order around it. Coilcraft
   samples are free on request.

## Option: inductors from LCSC

Three builds from the same Gerbers:

| Build | Files | JLCPCB fits | You fit |
|---|---|---|---|
| Default (closest to the original, measured) | `out/` | all R, C, D, GDT (SMD) | 12 inductors, jacks, case |
| `lcsc` (untested) | `out/lcsc/` | + all inductors (SMD) | jacks, case |
| `full` (untested) | `out/full/` | + SMA and banana jacks (THT, top side) | case |

> **Completely untested.** Never ordered, never built, never measured. Worked
> out on 2026-12-05 up to a quote and the JLCPCB placement preview, then not
> ordered because no further units were needed.

**Why it exists:** the default build leaves 12 inductors to hand soldering,
and the Coilcraft 1008PS had 9 weeks lead time. When this folder was first
written (2026-10-22), the inductors were taken as hand parts because the
upstream footprints are marked `exclude_from_pos_files`, the Würth part was
out of stock at LCSC and the 1008PS footprint was assumed to fit Coilcraft
only. Neither LCSC substitutes nor JLCPCB Global Sourcing were looked at. This
option is the result of looking: everything except the jacks can be assembled
by JLCPCB from LCSC stock, on the same PCB.

`variant_lcsc.csv` replaces the 12 hand-soldered inductors with LCSC parts, so
JLCPCB assembles everything except the SMA and banana jacks. Same PCB, no
footprint change: the inductor footprints are marked `through_hole
exclude_from_pos_files` upstream, but their pads are SMD, and `generate.py`
writes the placement itself. Order with `out/gerbers.zip` and the files in
`out/lcsc/`.

| Ref | Default | Option | |
|---|---|---|---|
| L1–L5, L7–L11 | Würth 744314110, 1.1 µH, ferrite | Vishay IHLP2525CZER1R0M01 (C845018), 1.0 µH, powder core | 5 × 1.0 = 5.0 µH per line instead of 5.5 µH |
| L6, L12 | Coilcraft 1008PS-105KRC | MYX MWI1008PS102MST-HF (C48946652) | same rating (1 mH, 110 mA, 29 Ω) |

Before ordering:

- **Not measured.** The results in [`measurements/`](measurements/) are for the
  default build. The IHLP is a powder-core part (Vishay specifies it up to
  5 MHz for power conversion); above a few MHz the LISN impedance is set by the
  50 Ω, but self resonance and parasitic capacitance differ from the Würth
  part. Measure the first unit before relying on it.
- **Fit:** IHLP-2525CZ body 6.86 × 6.47 mm, terminals 3.18 × 1.27 mm (Vishay
  datasheet) lie inside the 3 × 3 mm WE-HCI pads. The MYX part was not checked
  against a drawing.
- **Rotation:** checked in the JLCPCB preview on 2026-12-05: all twelve
  inductors sit with their terminals on the pads (L6/L12 need `rot_offset` 90
  because the upstream 1008PS footprint has its pads along Y).
- **BOM matching** on 2026-12-05: all 20 LCSC numbers matched, no warnings.
  Quote for 5 boards (for information, not ordered; PCB with ENIG +
  assembly, without jacks, case and shipping): €128.77, of which €43.01
  components.
- **Jacks:** `variant_full.csv` (`out/full/`) also gives the jacks to JLCPCB
  as `jlc_tht` parts (top side, through-hole). Only the case is left. BOM
  matching on 2026-12-05 (5 boards):
  - J1/J2: BAT WIRELESS BWSMA-KE-Z001 (C496549) instead of the TE
    5-1814832-2 (C482015 was 4 pieces short). Vertical, ground posts 0.9 mm
    square on 5.08 mm, datasheet holes 1.4 mm; the footprint has 1.5/1.7 mm.
  - J3–J8: Keystone 575-8 (C4994335) matched and in stock (about $0.92 each),
    but flagged "processing of this component is difficult": JLCPCB reviews
    the order and may charge for the PCBA advanced option. It is a
    swage-mount jack. No other 4 mm jack was checked against the 5.2 mm hole.
  - Quote for 5 boards (for information, not ordered): €209.40 (PCB €23.95,
    assembly €185.45, of which €71.39 components). Assembling both sides
    doubles setup fee (€47.50) and stencil (€15.25) and adds hand soldering
    (€3.33), manual assembly (€0.77) and an assembly fixture (€15.25). The
    possible advanced option fee for the banana jacks is not included. The
    placement preview did not load, so the jack positions are not checked.

## Accessories (`addons.csv`)

Not part of the board, but needed or useful for a measurement:

- **50 Ω SMA termination (required):** each LISN line is only 50 Ω/5 µH when
  its RF port is terminated. Terminate the port that is not connected to the
  analyzer.
- **Extra 10 dB SMA attenuator (optional):** in addition to the on-board
  10 dB attenuator and limiter, for the first power-ups.
- **SMA cable, banana plugs, DC cable:** LISN to analyzer and LISN to DUT.
  Keep the DUT cable identical for all compared measurements.

Part numbers were taken from distributor listings on 2026-10-22 and not
checked for stock.

## Case

The PCB **replaces the lid** of a Hammond 1590B: it is screwed onto the box
with the four lid screws (H1–H4), components facing inside, jacks outside.
The 1590BBK named in the schematic is powder coated, which insulates the rim.
Either remove the coating where the PCB touches it or use the unpainted 1590B.

## Deviations from the original BOM

LCSC stock checked on 2026-10-22. Stock changes; check the BOM matching step at
JLCPCB before ordering.

- **0.1 % thin-film resistors → 1 % thick film.** None of the original 0.1 %
  parts were in stock. 1 % changes the attenuation by well below 0.1 dB.
- **R7/R8, R27/R28: 0.25 W instead of 0.4 W** (R17/R18 are 0.5 W). The
  "1 W / 30 dBm" rating of the attenuator in the upstream README has not been
  re-checked with these parts.
- **R3/R4: 0.5 W 5 % instead of 1 W 1 %.** Damping resistor of the 22 µF
  supply capacitor, no DC current.
- **C1/C2:** standard 22 µF 100 V X7R 2220 instead of the stacked TDK CKG57N.
- **C15/C16:** Murata instead of TDK, same rating.

## Regenerating

```bash
python3 jlcpcb/generate.py          # writes out/ and out/<variant>/
python3 jlcpcb/generate.py --check  # exit 1 if anything in out/ is stale
```

Placement coordinates are in the Gerber coordinate system (PCB file origin,
Y up), rotation as stored in the PCB file plus `rot_offset`.
