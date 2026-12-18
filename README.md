# NOEL-V RISC-V on AMD Versal VCK190 – Hardware Bring-up

## Overview

This repository documents the hardware bring-up of the GRLIB-based NOEL-V RISC-V processor system on the AMD Versal VCK190 FPGA platform.

The work involved building and programming the existing NOEL-V design, establishing JTAG-based hardware communication using GRMON, and separately exploring the VCK190-specific board and CIPS configuration through a dedicated Vivado test project.

## Target Platform

| Parameter | Configuration |
|---|---|
| FPGA Board | AMD Versal VCK190 |
| FPGA Device | XCVC1902 |
| Processor | NOEL-V RISC-V |
| Design Framework | GRLIB GPL 2026.3 |
| FPGA Tool | AMD Vivado 2024.2 |
| Debug Tool | GRMON 4.1.2 |
| Hardware Interface | JTAG |

## Work Performed

### 1. NOEL-V Hardware Bring-up

- Set up the existing GRLIB NOEL-V project using Vivado 2024.2.
- Configured the project to work with the available Vivado version.
- Executed synthesis and implementation.
- Generated the Versal Programmable Device Image (PDI).
- Successfully programmed the generated PDI onto the VCK190 FPGA.
- Established JTAG communication using GRMON 4.1.2.
- Verified detection of the NOEL-V processor and associated debug infrastructure.

**Configuration note:** The original GRLIB project retained the `ada-adm-pa100-vc1902` board configuration. This repository does not claim that the original GRLIB board configuration was fully converted to the VCK190.

### 2. VCK190 Board and CIPS Exploration

A separate Vivado test project, `vck190_test`, was created to explore the VCK190-specific configuration.

The project used:

- FPGA part: `xcvc1902-vsva2197-2MP-e-S`
- Board part: `xilinx.com:vck190:part0:3.3`

The separate test project was used to investigate Versal CIPS integration and VCK190 platform configuration. Its generated PDI was also successfully programmed onto the VCK190 board.

## Design and Build Flow

The work involved the following activities:

1. Obtaining the GRLIB GPL 2026.3 distribution.
2. Setting up the existing NOEL-V VCK190 project.
3. Configuring the project for Vivado 2024.2.
4. Running synthesis and implementation.
5. Generating and programming the NOEL-V project PDI.
6. Creating a separate Vivado project for VCK190 board and CIPS exploration.
7. Generating and programming the separate test project's PDI.
8. Establishing JTAG communication using GRMON 4.1.2.
9. Verifying NOEL-V processor and debug component detection.

## Verification Results

The following results were obtained:

- Successful synthesis and implementation of the NOEL-V project.
- Successful generation and programming of the NOEL-V project PDI.
- Successful generation and programming of the separate VCK190 test project PDI.
- Vivado Hardware Manager detected the Versal XCVC1902 device.
- GRMON 4.1.2 successfully established JTAG communication with the target.
- NOEL-V RISC-V processor and associated debug infrastructure were detected.

### GRMON Hardware Detection

The following components were identified:

- NOEL-V RISC-V processor
- RISC-V Debug Module
- AHB Debug UART
- JTAG Debug Link
- AHB/APB bridge
- Generic AHB ROM

These results demonstrate successful FPGA programming and hardware-level communication with the NOEL-V system.

**Scope:** This work covers FPGA build, PDI programming, VCK190 platform exploration, and hardware-level debug connectivity. Full software execution and Linux boot validation have not been established as part of this work.

## Repository Structure

```text
NOEL-V-VCK190-Hardware-Bringup/
│
├── README.md
├── docs/
│   ├── noelv_implementation.png
│   ├── noelv_pdi_programming.png
│   ├── vck190_test_pdi.png
│   └── grmon_detection.png
│
└── .gitignore
```

## Tools and Technologies

- AMD Vivado 2024.2
- GRLIB GPL 2026.3
- GRMON 4.1.2
- VHDL / Verilog
- Versal CIPS
- JTAG Debug Interface
- AMD Versal VCK190 Evaluation Board

## Acknowledgements

This work uses the existing GRLIB NOEL-V RISC-V processor design and associated platform infrastructure.

The original GRLIB and NOEL-V design belong to their respective authors and maintainers. Please refer to the applicable licences and documentation.

## Author

**Aakarsh Singh**  
B.Tech, Electronics and Communication Engineering  
KIIT, Bhubaneswar
