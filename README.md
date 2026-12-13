# Wheatstone Bridge Resistive Sensor & NTC Thermistor PCB

A 4-layer USB-powered analog front-end PCB designed in Altium Designer for conditioning 2-pin resistance-based sensors in a Wheatstone bridge configuration. While validated with a `10 kΩ` NTC thermistor, the board uses a dedicated 2-pin sensor connector rather than a fixed onboard component—allowing any compatible 2-pin resistive transducer (such as external thermistor probes, LDRs/photoresistors, FSRs, or flex sensors) to be swapped in easily.

## Hardware Architecture
- **Power Input & Filtering:** 5V USB input filtered via a Pi-network (`C1`, `FB1`, `C2`) feeding an `AMS1117-3.3` LDO regulator (`+3V3` rail).
- **Modular Sensor Bridge:** Features a dedicated 2-pin external sensor connector paired with `10 kΩ` precision bridge resistors, balanced at `1.65 V` for `10 kΩ` nominal transducers. Using a connector instead of a permanently soldered thermistor enables off-board probe placement and reuse across different 2-pin resistance-based sensors.
- **Signal Conditioning (`MCP6002`):**
  - **Stage 1 (Voltage Follower):** High-impedance unity-gain buffer isolating `WHT_OUT`.
  - **Stage 2 (Difference Amplifier):** Amplifies `(WHT_OUT - WHT_REF)` to map the active sensor range across the `0 V – 3.3 V` ADC span.
- **PCB Stackup & Layout:** 4-layer stackup (`Top Signal / GND Plane / +3V3 Power Plane / Bottom Signal`) with dedicated keep-out zones and IPC-compliant silkscreen polarity indicators.

## Simulation & Validation (TINA-TI)
- **Temperature Sweep (`0 °C – 100 °C`):** Verified single-supply (`3.3 V`) operation using a `10 kΩ` NTC thermistor model, comparing raw bridge voltage (`WHT_OUT`) against the conditioned amplifier output (`Output`).
- **Design Note:** Because `WHT_REF` is driven directly from the `10 kΩ / 10 kΩ` divider ($R_{\text{th}} = 5\,\text{k}\Omega$) rather than a second buffer, the effective inverting input impedance is $15\,\text{k}\Omega$, yielding a practical differential gain of $G \approx 1.8$ that maps `~19 °C – 90 °C` cleanly across the `0 V – 3.3 V` ADC input range.

![Temperature Sweep Simulation](Simulation/Sim_Res.jpg)

## PCB Renders & Schematic
| Schematic | 3D PCB View |
| :---: | :---: |
| ![Schematic](Images/RBased_Sensor_SCH.png) | ![3D Render](Images/RBased_Sensor_PCB_3D.png) |

## Repository Structure
- `Hardware/` – Altium Designer schematic, PCB layout, and project files
- `Fabrication/` – Production Gerbers, NC Drill files, BOM, and Pick-and-Place data
- `Simulation/` – TINA-TI schematic (`.TSC`) and temperature sweep plots
- `Images/` – High-resolution schematic and 2D/3D board renders
