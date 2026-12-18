# NOEL-V-RISC-V-SoC-Adaptation-for-AMD-Versal-VCK190

## Overview

This repository documents the adaptation of the GRLIB-based NOEL-V RISC-V processor system for the AMD Versal VCK190 FPGA platform.

The work focuses on configuring the Versal platform integration and establishing hardware-level connectivity with the NOEL-V processor.

The implementation uses the Versal Control, Interfaces and Processing System (CIPS) IP for platform-level clock, reset, and JTAG integration.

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

## Implementation Details

The following activities were carried out:

- Adapted the existing GRLIB NOEL-V design for the AMD Versal VCK190 platform.
- Configured the Versal CIPS block design.
- Integrated the PL reference clock and reset signals.
- Configured the JTAG debug connectivity through the Versal platform.
- Generated the FPGA implementation using Vivado 2024.2.
- Established JTAG communication with the FPGA using GRMON 4.1.2.

## Design and Build Flow

1. Obtain the appropriate GRLIB GPL 2026.3 distribution.
2. Apply the VCK190-related modifications provided in this repository.
3. Open the NOEL-V VCK190 project in Vivado 2024.2.
4. Generate the Versal block design and required output products.
5. Run synthesis and implementation.
6. Generate the Versal device image (PDI).
7. Connect the VCK190 board and establish JTAG communication using GRMON.

**Note:** Exact build commands and project setup may depend on the GRLIB installation and the original project configuration.

## Verification Results

The following results have been obtained:

- Vivado synthesis completed successfully.
- Vivado implementation completed successfully.
- Hardware Manager detected the Versal XCVC1902 device.
- GRMON 4.1.2 established JTAG communication with the target.
- NOEL-V processor and associated debug components were detected.
- AHB Debug UART and AHB/APB bridge were detected.

These results demonstrate successful platform-level integration and hardware debug connectivity. Full software execution and Linux boot validation are outside the scope of the verification reported here.

## Repository Structure

```text
noelv-vck190/
├── README.md
├── rtl/
├── scripts/
├── constraints/
├── docs/
└── .gitignore
```

## Tools Used

- AMD Vivado 2024.2
- GRLIB GPL 2026.3
- GRMON 4.1.2
- Verilog / VHDL
- AMD Versal VCK190 Evaluation Board

## Acknowledgements

This work is based on the existing GRLIB NOEL-V RISC-V processor design and associated platform infrastructure.

The original GRLIB and NOEL-V design belong to their respective authors and maintainers. Please refer to the applicable licences and documentation.

## Author

Aakarsh Singh  
B.Tech, Electronics and Communication Engineering  
KIIT, Bhubaneswar
