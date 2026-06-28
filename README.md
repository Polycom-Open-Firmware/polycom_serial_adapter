# TC8 1.8 V USB-Serial Adapter

Driverless USB-C → 1.8 V serial console dongle for the TC8 target. atopile source in `elec/src/`, KiCad project in `elec/layout/default/`.

```
USB-C ──► CH340N (USB-UART) ──► 2× BSS138 level shifters ──► GH1.25 (1.8 V target)
```

## BOM (~$0.75/board, all LCSC)

| Ref | Part | LCSC | Pkg |
|-----|------|------|-----|
| U1 | USB-C receptacle TYPE-C-31-M-12 | C165948 | SMD |
| U2 | CH340N USB-UART | C2977777 | SOP-8 |
| U3 | GH1.25 4P SM04B-GHS-TB | C189895 | SMD |
| U4 | USBLC6-2SC6 ESD | C7519 | SOT-23-6 |
| U5,U6 | BSS138 level-shift FET | C52895 | SOT-23 |
| R1,R2 | 5.1 k (CC pulldowns) | C25905 | 0402 |
| R3–R6 | 10 k (shifter pull-ups) | C25744 | 0402 |
| C1 | 4.7 µF (VBUS bulk) | C19666 | 0603 |
| C2,C3 | 100 nF (CH340N decoupling) | C1525 | 0402 |

Order-ready file: `LCSC_BOM.csv`.

## GH1.25 pinout

| Pin | Signal |
|-----|--------|
| 1 | VCC 1.8 V (level-shifter reference) |
| 2 | device TXD |
| 3 | GND |
| 4 | device RXD |

CH340N runs on USB 5 V; each line is one BSS138 cell (gate referenced to GH pin 1's 1.8 V). Target never sees >1.8 V.
