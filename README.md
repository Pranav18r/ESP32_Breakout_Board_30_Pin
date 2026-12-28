# ESP32 Breakout Board (30P Expansion)

A KiCad breakout / expansion board for the ESP32 DevKit V1 (30-pin). The module
plugs into two 1×15 sockets in the middle of the board, and every pin is brought
out twice — once on each long side — as Signal / V / GND header rows, so sensors
and peripherals can be wired from either side. Power comes from a DC barrel
jack through two linear regulators, giving a fixed +5 V rail, a fixed +3.3 V
rail, and a selectable V rail.

![PCB top view](images/pcb_top.png)

### 3D views

Render of the assembled board (KiCad GLB export rendered in Blender):

| Top | Bottom |
|:---:|:---:|
| ![3D top view](images/pcb_topview.png) | ![3D bottom view](images/pcb_bottomview.png) |

## Board at a glance

| | |
|---|---|
| Board size | 108 × 78 mm, rounded corners, 4× M3 mounting holes |
| Stackup | 2-layer, 1.6 mm FR4, black solder mask, white silkscreen |
| Assembly | All through-hole (THT) — no SMD parts |
| Copper | GND pour both layers, thermal-relief pad connections |
| Routing | 238 track segments, 6 vias; power 0.8 mm, rails 0.5 mm, signals 0.25 mm, all bends 45° |
| Silkscreen | Pin names/numbers for every header and socket, DC 6.5–16 V marking, `PWR LED`, `+` polarity marks |
| Checks | ERC 0 errors · DRC 0 violations · 0 unconnected · schematic/PCB parity clean |

## Schematic

![Schematic](images/schematic.png)

The ESP32 module symbol and its footprint in this project come from the
**ESP32-DevKit-V1-DOIT** repository by syauqibilfaqih:

> <https://github.com/syauqibilfaqih/ESP32-DevKit-V1-DOIT>

A local copy is kept in this project under `ESP32-DevKit-V1-DOIT/`
(`esp32_30pin_revised.kicad_sym` + `ESP32_Footprints.pretty`), with the library
registered in `sym-lib-table` / `fp-lib-table`. All other symbols and
footprints are standard KiCad libraries.

## Components

| Ref | Component | Role |
|---|---|---|
| J1, J2 | 1×15 socket | ESP32 DevKit module sockets |
| J3–J8 | 1×13 headers | GVS breakout rows (Signal / V / GND, top and bottom) |
| J9 | 2×4 header | I2C header (D22, D21, V, GND) |
| J10 | 2×4 header | Power header (+5V, +3V3, GND) |
| JP1 | 1×3 header | V-rail selector jumper |
| J11 | DC barrel jack | Main power input |
| U1 | 7805 | Linear regulator → +5 V rail |
| U2 | AMS1117-3.3 | Linear regulator → +3.3 V rail |
| D1 | SS34 | Schottky diode, reverse-polarity protection |
| D3 | LED | Power indicator |
| R1 | 1 kΩ | LED series resistor |
| C1 | 47 µF 35 V | Input electrolytic |
| C2 | 330 nF | Input ceramic |
| C3 | 47 µF 16 V | +5 V electrolytic |
| C4 | 100 nF | +5 V ceramic |
| C5 | 47 µF 16 V | +3.3 V electrolytic |
| C6 | 100 nF | +3.3 V ceramic |
| C7 | 100 nF | Input ceramic |
| H1–H4 | Mounting holes | M3 corner fixings |

## Power

- **Input:** J11 barrel jack, labelled "DC 6.5–16V" — use 7.5–12 V in practice
  (the linear regulators drop the difference as heat).
- **D1 (SS34)** blocks reverse polarity on the input.
- **U1 (7805)** produces the **+5 V** rail, which also feeds the ESP32's VIN
  pin through socket J1.
- **U2 (AMS1117-3.3)** produces the **+3.3 V** rail from the same raw input.
- **JP1 jumper** selects what the V pins (J4/J7 header V rows and the I2C
  header's VCC) are tied to: bridge **1–2 for 3.3 V**, **2–3 for 5 V**. Never
  fit two caps at once.
- **D3** lights whenever the input is present (via R1 from +5 V).

## Fabrication

In KiCad's PCB editor: `File → Fabrication Outputs → Gerbers` (plot copper,
mask, silk, paste and Edge.Cuts) and `File → Drill Files` (Excellon
PTH+NPTH). Suggested order spec:

- 108 × 78 mm · 2 layers · 1.6 mm FR4
- **Black solder mask**, white silkscreen
- HASL or ENIG finish

Assembly is all hand-solderable through-hole. Mind electrolytic polarity
(long pin / `+` silk mark) and the different TO-220 pinouts of U1/U2 before
soldering — the board silkscreen marks each regulator's pads. Plug the ESP32
DevKit into J1/J2 with pin 1 on the square-pad side; the module's USB port
sits over the middle of the board, which is normal for this layout.

## Verification

Both KiCad checkers are clean on this design:

- **ERC** — 0 errors, 6 warnings. The warnings are library notices only: the
  `ESP32Breakout` symbol library isn't registered in `sym-lib-table` (those
  symbols are embedded in the schematic), and the AMS1117/LED embedded copies
  differ slightly from KiCad 10 library graphics. Neither affects the board.
- **DRC** — 0 violations, 0 unconnected items, schematic/PCB parity clean.
  GND connects through the filled zone pours on both layers.

Re-check any time with:

```
kicad-cli sch erc esp32BreakoutBoard.kicad_sch
kicad-cli pcb drc esp32BreakoutBoard.kicad_pcb
```

## Files

| File | Contents |
|---|---|
| `esp32BreakoutBoard.kicad_pro` | KiCad project (netclasses: Power 0.8 mm / PowerLow 0.5 mm / Signal 0.25 mm) |
| `esp32BreakoutBoard.kicad_sch` | Schematic (single sheet) |
| `esp32BreakoutBoard.kicad_pcb` | PCB layout, outline, routing, pours, silkscreen |
| `ESP32-DevKit-V1-DOIT/` | ESP32 symbol + footprint library (see credit above) |
| `sym-lib-table`, `fp-lib-table` | Project library tables |
| `images/` | README images (PCB top view, schematic, 3D renders) |

## License

MIT — see [LICENSE](LICENSE).
