# TC8 1.8 V USB-Serial Adapter

A dead-simple, cheap USB ↔ 1.8 V serial console dongle for the TC8 target, built
with [atopile](https://atopile.io). Plug USB-C into a host, GH1.25 4-pin into the
target, get a COM port. No Windows driver hunt, no FTDI tax.

```
USB-C ──► CH340N (USB-UART) ──► 2× BSS138 FET level shifters ──► GH1.25 (1.8 V)
            5 V logic                 5 V ⇄ 1.8 V                  to target
```

## Part choices (all on LCSC / JLCPCB-assemblable)

| Role | Part | LCSC | Package | Why |
|------|------|------|---------|-----|
| USB-UART bridge | **CH340N** | `C2977777` | SOP-8 | ~$0.35, no crystal, single 100 nF. Driverless on Win10/11 (in-box / Windows Update); also works out-of-box on macOS/Linux. |
| Level shifter ×2 | **BSS138** | `C52895` | SOT-23 | The classic FET bidirectional cell (NXP AN10441). Hand-solderable, ~$0.01. |
| Host connector | TYPE-C-31-M-12 | `C165948` | SMD | 16-pin USB-C receptacle (USB 2.0 only), orientation-agnostic, ~$0.10. |
| USB ESD | **USBLC6-2SC6** | `C7519` | SOT-23-6 | Rail-clamp + steering diodes on D+/D-. Place hard against the USB-C jack. |
| Target connector | SM04B-GHS-TB | `C189895` | SMD | Genuine JST GH 1.25 mm, 4-pin, top-entry. |
| CC pulldowns ×2 | 5.1 kΩ | `C25905` | 0402 | UFP role → host sources 5 V. |
| Pull-ups ×4 | 10 kΩ | `C25744` | 0402 | Level-shifter pull-ups (2× to 5 V, 2× to 1.8 V). |
| Bulk cap | 4.7 µF | `C19666` | 0603 | VBUS bulk. |
| Decoupling ×2 | 100 nF | `C1525` | 0402 | CH340N VCC + V3. |

**~$0.70 in parts** at qty-1; everything is a JLC Basic/Preferred part or trivially
hand-solderable (largest pitch concern is the USB-C receptacle, 0.8 mm).

### Why CH340N for "no driver"
- **Windows 11** ships the CH340 driver in-box; **Windows 10** auto-installs it
  from Windows Update on first plug-in. For a bench/provisioning tool this is
  effectively driverless.
- If you need *guaranteed* in-box-with-no-internet on a locked-down Windows image,
  swap to an **FT231XS** (`C8732`, FTDI, in-box since Win10) — ~5× the cost and a
  0.65 mm SSOP. The atopile change is one `import` + pinmap; the rest of the board
  is identical. CP210x is **not** in-box and was rejected for that reason.

## How the level shifting works
Each line is one BSS138 cell (NXP AN10441):
- **Gate → 1.8 V** (the target's own rail, GH pin 1 — we only *reference* it,
  never source it).
- **Source → 1.8 V signal** (device side), pulled up 10 k to 1.8 V.
- **Drain → 5 V signal** (CH340N side), pulled up 10 k to 5 V.

The CH340N runs straight off USB 5 V, so its UART I/O is 5 V — no 3.3 V LDO needed,
fewer parts. The body-diode orientation guarantees the target never sees >1.8 V.

GH1.25 pinout (as specified):

| Pin | Signal | Board net |
|-----|--------|-----------|
| 1 | VCC 1.8 V | level-shifter low-side reference (`v1v8`) |
| 2 | device TXD | → RX level shifter → CH340N RXD |
| 3 | GND | `gnd` |
| 4 | device RXD | ← TX level shifter ← CH340N TXD |

TX/RX are crossed correctly: host TXD drives the target's RXD (pin 4), target TXD
(pin 2) drives the host's RXD.

## Build

```bash
ato build          # → build/default.net (KiCad netlist), build/default.csv (BOM)
ato view           # block diagram / schematic in the browser
```

Open `elec/layout/` in KiCad to place & route, then push the layout back.

### Note on `ato install --jlcpcb` in this environment
The footprint importer (`easyeda2kicad`) hits `easyeda.com`, which returned HTTP 403
from this sandbox's egress. Worked around by pointing it at the `lceda.cn` mirror:
`~/.local/.../easyeda2kicad/easyeda/easyeda_api.py` (backup at `*.bak`). On a normal
network the stock endpoint works and no patch is needed.

## Layout (KiCad on Windows)

A ready-to-open, self-contained KiCad project skeleton lives in
`elec/layout/default/`:

| File | What |
|------|------|
| `default.kicad_pro` | KiCad project — **open this one** |
| `default.kicad_pcb` | empty 2-layer board (A4, 1.6 mm) |
| `serial_adapter.net` | the netlist to import |
| `fp-lib-table` | registers the bundled footprints under nickname `lib` |
| `footprints.pretty/` | all 8 footprints (bundled, so the folder is portable) |

**Steps:**
1. Get the folder onto Windows — either browse to it over WSL at
   `\\wsl.localhost\<distro>\home\alex\tc8-dev\serial_adapter\elec\layout\default\`,
   or copy the whole `serial_adapter` folder to a Windows drive (the project is
   self-contained — footprints + netlist travel with it).
2. Open **`default.kicad_pro`** in KiCad (8 or 9). Launch the **PCB Editor**.
3. **File → Import → Netlist…**, pick `serial_adapter.net` (it's pre-filled as the
   default path), **Update PCB**. All 15 footprints drop in at the origin with
   ratsnest wired per the netlist.
4. Spread them out, draw your board outline on **Edge.Cuts**, place & route per the
   priorities below.

The footprints resolve via the project-local `fp-lib-table` (nickname `lib`,
matching the `lib:` references in the netlist) — no global library setup needed.

**3D models** (needs **KiCad 10**):
- USB-C + the passives (R/C) pull from KiCad 10's bundled library
  (`${KICAD10_3DMODEL_DIR}`) — install the standard 3D models with KiCad.
- The four EasyEDA parts (CH340N, BSS138, USBLC6, GH) ship as local STEP files in
  `footprints.3dshapes/`, referenced via `${KIPRJMOD}` so they travel with the
  project.
- The USB-C footprint is KiCad's official `USB_C_Receptacle_HRO_TYPE-C-31-M-12`
  (replacing the broken EasyEDA import — see note below); its 3D model is the
  matching KiCad library model, so it's correctly aligned.

> Replaced the EasyEDA `TYPE-C-31-M-12` footprint: its VBUS/GND pads were drawn
> with a coordinate bug (copper floating ~2.7 mm off the anchors, onto the shield
> legs) and its locating holes were plated. The official KiCad footprint is used
> instead, with pad names remapped to the netlist (`A1B12`, `A4B9`, … , shield
> `1-4`). After upgrading to KiCad 10, **Tools → Update Footprints from Library**
> on U1 to pull the corrected footprint + aligned 3D model.

> The board file is KiCad-6 format (`20211014`); KiCad 8/9 open it and will offer to
> save in the newer format — that's fine. Re-running `ato build` regenerates
> `build/`, but never touches your `elec/layout/` work. After a schematic change,
> re-import the netlist (or use the atopile KiCad plugin's pull/push) to sync.

### Layout priorities
- **U4 (ESD) hard against the USB-C jack**; data path jack → U4 → CH340N.
- **D+/D- short and paired**, no stubs.
- **C2/C3 (100 nF) right at CH340N pins 5 and 8**; C1 bulk near the jack.
- **BSS138 pull-ups + GH connector reference the target's 1.8 V** (GH pin 1) — keep
  that rail local; nothing else touches 1.8 V.
- Two-layer, GND pour both sides.

## Files
- `elec/src/serial_adapter.ato` — the design (`SerialAdapter` module + reusable
  `FetLevelCell`).
- `elec/src/{CH340N,BSS138,TYPE_*,SM04B_*}.ato` — JLC-imported component pinmaps.
- `elec/src/generics/` — atopile standard library (resistors, caps, interfaces).
