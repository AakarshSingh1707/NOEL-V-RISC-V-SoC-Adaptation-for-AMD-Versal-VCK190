# NOEL-V RISC-V SoC on AMD Versal VCK190 – Hardware Bring-up

## Overview

This repository documents the build, FPGA programming, and hardware bring-up of the existing GRLIB-based NOEL-V RISC-V processor system targeting the AMD Versal VCK190 FPGA platform.

The work involved setting up the existing NOEL-V VCK190 project with the available Vivado version, generating the Versal Programmable Device Image (PDI), programming the FPGA, and establishing JTAG-based hardware communication using GRMON.

## Target Platform

| Parameter | Configuration |
|---|---|
| FPGA Board | AMD Versal VCK190 |
| FPGA Device | XCVC1902 |
| Processor | NOEL-V RISC-V |
| Design Framework | GRLIB |
| GRLIB Version | GPL 2026.3 |
| FPGA Tool | AMD Vivado 2024.2 |
| Debug Tool | GRMON 4.1.2 |
| Hardware Interface | JTAG |

## Work Performed

The following activities were carried out:

- Set up the existing GRLIB NOEL-V VCK190 project using Vivado 2024.2.
- Updated the project configuration to reflect the available Vivado version.
- Executed FPGA synthesis and implementation successfully.
- Generated the Versal Programmable Device Image (PDI).
- Successfully programmed the generated PDI onto the VCK190 FPGA.
- Established JTAG communication with the FPGA using GRMON 4.1.2.
- Verified detection of the NOEL-V processor and its associated debug infrastructure.

## Design and Build Flow

The following steps describe the overall build and hardware bring-up process:

1. Obtain the GRLIB GPL 2026.3 distribution.
2. Navigate to the existing `noelv-xilinx-vck190` project.
3. Configure the project to use Vivado 2024.2.
4. Generate the required Versal block design output products.
5. Execute synthesis and implementation.
6. Generate the Versal Programmable Device Image (PDI).
7. Connect the VCK190 board and program the generated PDI.
8. Establish JTAG communication with the target using GRMON 4.1.2.
9. Verify NOEL-V processor and debug component detection.

**Note:** The build process depends on the original GRLIB project configuration and the appropriate tool installation.

## Verification Results

The existing NOEL-V design was successfully built and brought up on the AMD Versal VCK190 FPGA.

The following results were obtained:

- Vivado synthesis completed successfully.
- Vivado implementation completed successfully.
- Versal PDI generated successfully.
- PDI programmed successfully onto the VCK190 FPGA.
- Vivado Hardware Manager detected the Versal XCVC1902 device.
- GRMON 4.1.2 successfully established JTAG communication with the target.
- NOEL-V RISC-V processor and associated debug components were detected.

### GRMON Hardware Detection

The following components were identified through GRMON:

- NOEL-V RISC-V processor
- RISC-V Debug Module
- AHB Debug UART
- JTAG Debug Link
- AHB/APB bridge
- Generic AHB ROM

These results confirm successful FPGA programming and hardware-level communication with the NOEL-V system.

**Scope:** This work covers FPGA build, PDI programming, and hardware-level debug connectivity. Full software execution and Linux boot validation have not been established as part of this work.

## Repository Structure

```text
NOEL-V-VCK190-Hardware-Bringup/
│
├── README.md
├── docs/
│   ├── vivado_implementation.png
│   ├── pdi_programming.png
│   └── grmon_detection.png
│
└── .gitignore
```

*The `docs/` folder contains screenshots documenting the build and hardware verification process.*

## Tools and Technologies

- AMD Vivado 2024.2
- GRLIB GPL 2026.3
- GRMON 4.1.2
- VHDL / Verilog
- JTAG Debug Interface
- AMD Versal VCK190 Evaluation Board

## Acknowledgements

This work uses the existing GRLIB NOEL-V RISC-V processor design and associated platform infrastructure.

The original GRLIB and NOEL-V design belong to their respective authors and maintainers. Please refer to the applicable licences and documentation.

## Author

**Aakarsh Singh**  
B.Tech, Electronics and Communication Engineering  
KIIT, Bhubaneswar
