# How the JLCPCB build performs

Measurements of one LISN built from this folder (JLCPCB PCB + SMD assembly, hand-fitted
inductors and jacks), taken on 2026-12-04.

**Status of the measured unit:** fully built **except L6/L12** (Coilcraft 1008PS-105KRC, 1 mH,
not yet delivered). Everything below was measured without them; see [Open points](#open-points).

## Build notes

- **Case:** unpainted Hammond 1590B (die-cast). Contact areas cleaned with fine abrasive and
  isopropanol just before assembly; no coating to remove.
- **Surface finish:** the board was ordered with OSP. The film is too thin to matter under the
  screw and washer pressure; the ground pads were tinned anyway for a durable contact.
- **Lid screws:** the four Hammond lid screws are countersunk. A cone head on the PCB only bears
  on the hole edge and can crack the FR-4, so each screw got a flat metal washer under the head.
- **Ground check:** SMA shell ↔ case 0.01 Ω, the resolution limit of the multimeter (same reading
  as the shorted leads).

## Setup

NanoVNA-H4 (firmware 1.2.44) with NanoVNA Saver 0.7.3, 100 kHz – 30 MHz, 10 segments
(1010 points). LISN unpowered, supply terminals open. Every RF port not connected to
the VNA was terminated in 50 Ω.

| File | Measurement | Calibration |
|---|---|---|
| [`lisn_Zp.s1p`](measurements/lisn_Zp.s1p), [`lisn_Zn.s1p`](measurements/lisn_Zn.s1p) | S11 at the DUT port (+ resp. − to GND), RF port terminated in 50 Ω | SOL at the banana jacks (shorting plug, 50 Ω resistor) |
| [`lisn_Tp.s2p`](measurements/lisn_Tp.s2p), [`lisn_Tn.s2p`](measurements/lisn_Tn.s2p) | port 1 at the DUT port, port 2 at the RF port of the same line | full SOLT incl. isolation at the SMA cable ends |
| [`lisn_Xpm.s2p`](measurements/lisn_Xpm.s2p) | port 1 at DUT port +, port 2 at RF port − | as above |

All files are Touchstone, `# HZ S RI R 50`.

> A first impedance run showed |Γ| > 1 (negative resistance) below 0.5 MHz. Cause: a poor
> calibration. After recalibrating carefully (same sweep for calibration and measurement, more
> averaging) the effect was gone. Check the short after calibrating: it must read ≈ 0 Ω with no
> negative R before you trust low-impedance readings.

## Results

### Impedance

![LISN impedance](measurements/lisn_impedance.png)

Both lines stay within **±4 % of 5.5 µH ∥ 50 Ω** from 150 kHz to 30 MHz. The 5.5 µH follow from
the 5 × 1.1 µH Würth 744314110 in series. Against the nominal 5 µH the impedance is up to 8 % high
below 1 MHz, well inside ±20 %. The two lines differ by less than 0.3 Ω.

| f | + measured | Model 5.5 µH ∥ 50 Ω |
|---|---|---|
| 159 kHz | 0.8 + j5.3 Ω | 0.6 + j5.4 Ω |
| 1 MHz | 15.8 + j22.7 Ω | 15.9 + j23.3 Ω |
| 3 MHz | 39.6 + j19.3 Ω | 40.6 + j19.5 Ω |
| 10 MHz | 48.1 + j7.7 Ω | 49.0 + j7.1 Ω |
| 30 MHz | 48.9 + j3.5 Ω | 49.9 + j2.4 Ω |

### Voltage division factor

![Voltage division factor](measurements/lisn_transfer.png)

`k = 20·log|1 + S11| − 20·log|S21|` is the ratio of the voltage at the DUT port to the voltage at
the RF port. Add it to the analyzer reading to get the voltage at the DUT port.

| f | k line + | k line − |
|---|---|---|
| 150 kHz | 10.8 dB | 11.1 dB |
| 300 kHz | 10.7 dB | 11.0 dB |
| 1 MHz | 11.3 dB | 11.5 dB |
| 2 MHz | 11.6 dB | 11.8 dB |
| 5 – 30 MHz | 11.7 – 11.8 dB | 11.9 – 12.0 dB |

Flat within about 1 dB, the two lines within 0.3 dB of each other. k is about 1.7 dB above the
nominal 10 dB of the attenuator; use the measured values, not 10 dB.

S21 alone drops to about −24 dB at 150 kHz. That is not a fault: the LISN is low-impedance there,
so little voltage reaches the DUT port in the first place. k stays flat.

### Crosstalk between the lines

![Crosstalk](measurements/lisn_isolation.png)

Feeding line + and reading the RF port of line − gives only the NanoVNA noise (median ≈ −92 dB,
no coherent trace, random phase): more than 70 dB below the wanted transfer. Each RF port sees
only its own line.

## Open points

- **Fit L6/L12 and repeat the S2P (and, as a check, the S1P) measurements.** In the attenuator/limiter
  block, L6/L12 are the 1 mH shunt between the two 470 nF series capacitors of the 9 kHz high pass.
  Above 150 kHz their effect on k should be a few tenths of a dB, but without them the low-frequency
  part of a transient has no path to ground. Until they are fitted, power the DUT up and down only
  with the analyzer disconnected and the RF port terminated in 50 Ω.
- Test labs may use 50 µH (CISPR 16-1-2) at DC ports. A 5 µH LISN reads lower below about
  1 MHz; use this build for relative comparisons, not against lab limits.
