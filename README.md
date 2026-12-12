
# 32-Bit Single-Cycle RISC-V Processor – ASIC Design

## Project Overview

This project focuses on the design, simulation, synthesis, and physical implementation of a 32-bit single-cycle RISC-V processor based on the RV32I instruction set subset.

The processor integrates a datapath and control unit to execute arithmetic, logical, branching, load, and store operations.

## Architecture

The processor consists of the following major components:

- Program Counter (PC)
- Instruction Fetch and Decode
- Control Unit
- Arithmetic Logic Unit (ALU)
- Register File
- Datapath
- Memory Interface

## Tools & Technologies

- Cadence NC-Launch
- Cadence SimVision
- Cadence Genus
- Cadence Innovus
- 180 nm standard-cell technology library

## ASIC Design Flow

1. RTL Design
2. Functional Verification
3. Logic Synthesis
4. Gate-Level Simulation
5. Static Timing Analysis
6. Floorplanning and Power Planning
7. Standard-Cell Placement
8. Clock Tree Synthesis (CTS)
9. Routing
10. Physical Verification and GDSII Generation

## Implementation Results

| Parameter | Result |
|---|---|
| Processor Architecture | 32-bit RISC-V |
| Design Type | Single-cycle |
| Target Clock Frequency | 100 MHz |
| Synthesis Setup Slack | +0.730 ns |
| Post-route Setup Slack | +6.053 ns |
| Post-route Hold Slack | +0.045 ns |
| Reported DRC Violations | 0 |

## Key Learning Outcomes

- Understanding processor datapath and control-unit architecture.
- Exposure to functional verification and gate-level simulation.
- Experience with logic synthesis and timing analysis.
- Understanding the digital ASIC physical design flow.
- Exposure to physical verification and GDSII generation.

## Project Documentation

The detailed project report is available here:

[View RISC-V Project Report](RISC_V_REPORT.pdf)

---

**Note:** This repository currently contains the project documentation. RTL source files and implementation scripts are not included.
