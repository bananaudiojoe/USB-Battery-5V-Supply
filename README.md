# USB/Battery Powered 5V Supply

**Revision 2 · Soundit**

Compact power supply with USB-C or single-cell Li-Ion/Li-Polymer battery input. It integrates battery charging, battery protection, push-button control and a boost converter on a **48 × 32 mm PCB**.

## Features

- USB-C 5V input and single-cell Li-Ion/Li-Polymer battery input
- Integrated battery charging and protection
- Regulated 5.05V output
- TPS61030 boost converter and LTC2954 push-button controller
- Selectable SYNC logic level (HIGH/LOW) using a solder bridge; **factory default: HIGH**
- Hand-assembled and functionally tested

## Specifications

| Item | Specification |
|---|---|
| PCB size | 48 × 32 mm |
| USB input | USB-C, 5V |
| Battery | 1-cell Li-Ion / Li-Polymer |
| Output | 5.05V nominal (measured 5.00–5.10V) |
| Charger | BQ21040 |
| Battery protection | BQ297xx series |
| Boost converter | TPS61030 |
| Push-button controller | LTC2954 |

## Design Values

**TPS61030 feedback divider**

RUPPER = 2 MΩ · RLOWER = 220 kΩ · VFB = 0.5V

```text
VOUT = VFB × (1 + RUPPER / RLOWER)
     = 0.5 × (1 + 2,000,000 / 220,000)
     ≈ 5.045V
```

Feedback divider current: `IDIV = 0.5V / 220kΩ ≈ 2.27µA`.

**LTC2954 forced power-down timing**

C13 = 220nF = 0.22µF

```text
tPDT = (CPDT / 1.56e-4) + 1
     = (0.22 / 1.56e-4) + 1
     ≈ 1411ms

Nominal total hold time = tPDT + 64ms
                        ≈ 1.48s
```

The 1.48s value is the calculated forced power-down hold time when a normal shutdown response is not received. Actual timing varies with component and device tolerances.

## Test Results

Tested from USB-C and battery power. A 6Ω resistive load was applied for 10 minutes.

| Measurement | Result |
|---|---:|
| Output voltage | 5.05V |
| Output current | 0.842A |
| Output power | 4.25W |
| Board temperature | Slightly warm |
| Output during test | Stable |

The maximum continuous output-current rating has not been established.

## Downloads

- [Revision 2 schematic (PDF)](Lipo%20Battery%20Charger%20%2B%20Boost%20%2B%20Protection_REV.02.pdf)
- [3D PCB model (STEP)](Lipo%20Battery%20Charger%20%2B%20Boost%20%2B%20Protection.step)

The STEP model can be used as a reference when designing a custom enclosure. Check component and connector clearances against the physical board before printing.

## Revision 2 Changes

- PCB reduced to 48 × 32 mm; battery and output connectors updated.
- Feedback divider changed to 2MΩ / 220kΩ.
- LTC2954 timing capacitor changed to 220nF.
- R12 changed to 10kΩ; D2 changed to B330A.
- SYNC HIGH/LOW solder-bridge selection added.

## Datasheets

- [TPS61030 – Texas Instruments](https://www.ti.com/lit/ds/symlink/tps61030.pdf)
- [LTC2954 – Analog Devices](https://www.analog.com/media/en/technical-documentation/data-sheets/2954fb.pdf)

## About

Designed, hand-assembled and functionally tested by **Soundit**.

[Soundit on Tindie](https://www.tindie.com/stores/soundit/)

[Soundit on Lectronz](https://lectronz.com/stores/soundit/)
