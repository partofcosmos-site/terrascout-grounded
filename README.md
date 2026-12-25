<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/partofcosmos-site/terrascout-grounded/master/.github/banner-dark.svg?v=2">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/partofcosmos-site/terrascout-grounded/master/.github/banner-light.svg?v=2">
  <img alt="terrascout-grounded: Dual-deck differential micro-rover PCB, OpenSCAD chassis, and firmware." src="https://raw.githubusercontent.com/partofcosmos-site/terrascout-grounded/master/.github/banner-light.svg?v=2" width="100%">
</picture>

# TerraScout Grounded

A dual-deck differential micro-rover built for the Hack Club Grounded hardware grant (ESP32-S3 / RP2040 Pico, custom 2-layer JLCPCB board, OpenSCAD chassis, and MicroPython firmware).

## Hardware & Telemetry Views

<table>
  <tr>
    <td width="50%" align="center"><img src="cad/assembly.png" alt="TerraScout 3D Assembly" width="100%"><br/><sub>Dual-deck 3D assembly (OpenSCAD)</sub></td>
    <td width="50%" align="center"><img src="cad/exploded.png" alt="Exploded Chassis" width="100%"><br/><sub>Exploded mechanical stack</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="cad/cross_section.png" alt="Cross Section" width="100%"><br/><sub>Internal deck clearance cross-section</sub></td>
    <td width="50%" align="center"><img src="assets/telemetry_benchmark.png" alt="Telemetry Benchmark" width="100%"><br/><sub>Telemetry benchmark</sub></td>
  </tr>
</table>

## Files & documents
- Grant proposal: [docs/grounded_grant_proposal.pdf](docs/grounded_grant_proposal.pdf)
- Electrical schematic: [hardware/schematic.pdf](hardware/schematic.pdf)
- JLCPCB / LCSC cart screenshot: [assets/cart.png](assets/cart.png)
- Build journal (47 hours logged): [JOURNAL.md](JOURNAL.md)
- Bill of materials: [hardware/TERRASCOUT_BOM.md](hardware/TERRASCOUT_BOM.md) | [CSV](hardware/TERRASCOUT_BOM.csv)
- Hardware notes & netlist: [hardware/TERRASCOUT_HARDWARE_ARCHITECTURE.md](hardware/TERRASCOUT_HARDWARE_ARCHITECTURE.md) | [.net](hardware/terrascout_schematic_netlist.net)
- PCB layout & Gerbers: [hardware/pcb/gerbers.zip](hardware/pcb/gerbers.zip) | [PCB_DESIGN_REPORT.md](hardware/pcb/PCB_DESIGN_REPORT.md)
- CAD chassis: [cad/chassis.scad](cad/chassis.scad) | [cad/README.md](cad/README.md)
- Firmware: [src/main.py](src/main.py)

## CAD & PCB

<p align="center">
  <img src="cad/assembly.png" alt="TerraScout 3D CAD Assembly" width="48%" />
  <img src="cad/exploded.png" alt="TerraScout Exploded View" width="48%" />
</p>

<p align="center">
  <a href="assets/cart.png"><img src="assets/cart.png" alt="JLCPCB Cart" width="90%" /></a>
</p>

## License
CERN-OHL-S v2 / MIT ([LICENSE](LICENSE))
