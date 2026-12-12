<div align="center">

<img src="docs/banner.png" alt="16-Channel Thermocouple Logger" width="100%"/>

**16-channel thermocouple temperature logger with RS-485 and LCD. A 4-layer, ≈ 318 × 148 mm PCB layout with 383 parts and 286 nets, placed and routed in Siemens PADS Professional.**

![layers](https://img.shields.io/badge/layers-4-a855f7?style=for-the-badge)
![parts](https://img.shields.io/badge/parts-383-3b82f6?style=for-the-badge)
![nets routed](https://img.shields.io/badge/nets%20routed-286%2F286-22c55e?style=for-the-badge)
![vias](https://img.shields.io/badge/vias-496-f97316?style=for-the-badge)
![PADS](https://img.shields.io/badge/PADS-Professional-0F4C81?style=for-the-badge)

</div>

---

<img src="docs/screenshots/all.png" alt="PADS Professional screenshot, all layers" width="100%"/>
<sub>Screenshot from PADS Professional with all layers shown.</sub>

## Highlights

- 4-layer board, 383 parts on a 318 mm long board.
- 19.9 m of traces in 4,491 segments, from 3.9 mil at fine-pitch pins up to 39.4 mil for power.

> **About this repo.** This is a layout portfolio piece, placed and routed by me in PADS Professional. The design belongs to its owner and is shared with their permission: screenshots from PADS, images drawn from the board geometry, the numbers behind them, and the full PADS project under [Design files](#design-files). The other boards are collected in [pads-professional-pcb-layouts](https://github.com/Prateek-elec/pads-professional-pcb-layouts).

## Design files

The full PADS Professional project for this board: **[`16ch-thermocouple-logger-pads-project.zip`](design-files/16ch-thermocouple-logger-pads-project.zip)** (5.9 MB).

Unzip it and open `PCB/009.pcb` in PADS Professional Layout (VX.2.12 or newer).

| Folder | What it holds |
|---|---|
| `PCB/Layout/` | Layout database: placement, traces, vias, planes, padstacks, cells |
| `PCB/Logic/` | Netlist and logic database |
| `PCB/Config/` | Design rules, DRC and plane settings |
| `CES/` | Constraint Editor data: net classes and clearances |
| `PCB/Work/` | PADS working copy, needed for the project to open |
| `*.prj` | Project file |

Log files were removed, and machine-specific user and computer names were replaced with neutral ones. The project was test-opened in PADS after cleaning.

Shared with the permission of the design's owner, who keeps all rights to it. You may open and study it, but do not manufacture or sell this board without the owner's permission.

## Screenshots from PADS Professional

These are screenshots of the finished layout, taken in PADS Professional. The image at the top shows all layers together.

<table>
<tr><td align="center" width="50%"><img src="docs/screenshots/L1.png" alt="Top layer"/><br/><sub>Top layer</sub></td><td align="center" width="50%"><img src="docs/screenshots/bottom.png" alt="Bottom layer"/><br/><sub>Bottom layer</sub></td></tr>
</table>

## At a glance

| | |
|---|---|
| Layers | 4 |
| Size | ≈ 318 × 148 mm (measured from the copper; no final outline drawn) |
| Area | 470.6 cm² |
| Parts | 383 (373 top, 10 bottom) |
| Pins | 1,099 SMD, 219 through-hole |
| Nets | 286 (286 fully routed) |
| Trace length | 19.90 m in 4,491 segments |
| Vias | 496 |
| Density | 0.81 parts/cm², 2.8 pins/cm², 1.05 vias/cm² |

## Layer stackup

| Layer | Role | Traces | Main direction | Widths | Copper areas |
|---|---|---|---|---|---|
| L1 (top) | Signal | 7.83 m, 3,217 segments | horizontal (48% H / 24% V / 28% 45°) | 3.9–39.4 mil | 2 ground planes |
| L2 (inner) | Signal | 1.51 m, 172 segments | 45° (39% H / 8% V / 53% 45°) | 3.9–39.4 mil | – |
| L3 (inner) | Signal | 0.06 m, 12 segments | vertical (6% H / 53% V / 41% 45°) | 7.9–39.4 mil | – |
| L4 (bottom) | Signal | 10.50 m, 1,090 segments | horizontal (59% H / 10% V / 31% 45°) | 7.9–39.4 mil | 2 ground planes |

## Routing analysis

<img src="docs/charts.png" alt="Trace width and per-layer direction charts" width="100%"/>

| Width class | Share of trace length |
|---|---|
| Fine (under 8 mil), for fine-pitch pins and escapes | 97% |
| Signal (8–20 mil) | 0% |
| Power (20 mil and up) | 3% |

The most-used width is **7.9 mil**. Both outer layers run mostly horizontal. Of the 3,212 trace corners, **76% are 45° bends**, 735 are 90° and 5 are sharper than 90°.

## Vias

| | |
|---|---|
| Total | 496 |
| Padstacks | `06-03` × 357, `08-05` × 139 |
| Spans | L1–L4 × 496 |
| Density | 1.05 per cm² |

## Design rules

| Rule | Value |
|---|---|
| Minimum trace width | 3.9 mil |
| Typical trace width (net class) | 7.9 mil |
| Maximum trace width | 118.1 mil |
| Board keep-outs | 630 |

## Placement

<img src="docs/placement.png" alt="Placement by side" width="100%"/>

373 parts on the top side and 10 on the bottom, 0.81 parts per cm².

## Every layer (rendered from exported data)

<table>
<tr>
<td width="50%"><img src="docs/layer_L1.png" alt="Layer L1"/><br/><sub><b>L1</b> (top)</sub></td>
<td width="50%"><img src="docs/layer_L2.png" alt="Layer L2"/><br/><sub><b>L2</b> (inner)</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/layer_L3.png" alt="Layer L3"/><br/><sub><b>L3</b> (inner)</sub></td>
<td width="50%"><img src="docs/layer_L4.png" alt="Layer L4"/><br/><sub><b>L4</b> (bottom)</sub></td>
</tr>
</table>

## How the images were made

The board was opened read-only in PADS Professional through its automation interface. Traces, vias, pads, plane outlines and part outlines were exported, then drawn and measured with Python and matplotlib. Nothing was changed or saved in the board. The screenshots in this README come straight from PADS Professional; any silkscreen text that names the client's product was blacked out.

## Applications

- Multi-channel temperature monitoring for furnaces, ovens and process lines
- Industrial data logging over RS-485 / Modbus
- Precision analog layout reference

## FAQ

<details><summary><b>Why isolation on RS-485?</b></summary>

Long industrial cable runs see ground differences and noise; isolation protects the measurement and the MCU.

</details>

## Related searches

If you were looking for any of these, you are in the right place: **thermocouple logger PCB** · **16 channel temperature DAQ** · **LTC2983 PCB layout** · **RS485 temperature logger** · **industrial temperature monitoring board**.


## More layouts

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pads-professional-pcb-layouts"><img src="https://raw.githubusercontent.com/Prateek-elec/pads-professional-pcb-layouts/main/docs/banner.png" alt="All PADS layouts"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pads-professional-pcb-layouts">All 17 PADS layouts</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/fpga-ddr2-sodimm-board"><img src="https://raw.githubusercontent.com/Prateek-elec/fpga-ddr2-sodimm-board/main/docs/banner.png" alt="FPGA + dual DDR2 board"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/fpga-ddr2-sodimm-board">14-layer FPGA + DDR2 board</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pcbly-toolkit"><img src="https://raw.githubusercontent.com/Prateek-elec/pcbly-toolkit/main/docs/banner.png" alt="PCBly PCB calculator"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pcbly-toolkit">PCBly PCB calculator</a></b></sub></td>
</tr>
</table>

---

<div align="center">

**If this layout helped you, drop a ⭐.**

[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

</div>
