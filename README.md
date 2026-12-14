# combinational-logic-circuits-in-verilog
# Half-Wave & Full-Wave Rectifier and 4:1 Multiplexer — Verilog Design

This repository contains Verilog HDL implementations of a **Half-Wave Rectifier**, a **Full-Wave Rectifier**, and a **4-to-1 Multiplexer (Mux 4:1)**. Each module has been simulated with a self-checking testbench and synthesized in **Xilinx Vivado**.

## Project Overview

| Module                | Description                                                                                                                              |
|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| `half_wave_rectifier` | Digital model of a half-wave rectifier — passes the input signal through only during the positive half-cycle and outputs zero otherwise. |
| `full_wave_rectifier` | Digital model of a full-wave rectifier — outputs the absolute (rectified) value of the input signal for both half-cycles.                |
| `mux4to1`             | 4-to-1 multiplexer — selects one of four data inputs based on a 2-bit select line.                                                       |

## Tools Used

- **HDL:** Verilog
- **Simulation / Synthesis:** Xilinx Vivado
- **Verification:** Testbenches (self-checking, waveform-based)

## File Structure

```
.
├── src/
│   ├── half_wave_rectifier.v
│   ├── full_wave_rectifier.v
│   └── mux4to1.v
├── tb/
│   ├── half_wave_rectifier_tb.v
│   ├── full_wave_rectifier_tb.v
│   └── mux4to1_tb.v
├── synth/
│   └── (Vivado synthesis reports / schematics)
└── README.md
```

## Module Details

### 1. Half-Wave Rectifier
- **Inputs:** `in` (signed input signal/sample)
- **Outputs:** `out` (rectified output)
- **Function:** `out = in` when `in > 0`, else `out = 0`.

### 2. Full-Wave Rectifier
- **Inputs:** `in` (signed input signal/sample)
- **Outputs:** `out` (rectified output)
- **Function:** `out = |in|` (absolute value), rectifying both half-cycles.

### 3. 4:1 Multiplexer
- **Inputs:** `i0, i1, i2, i3` (data lines), `sel` (2-bit select)
- **Outputs:** `y` (selected output)
- **Function:** `y = i[sel]`

## Simulation & Synthesis Steps (Vivado)

1. Open Vivado and create a new RTL project.
2. Add the design files from `src/` as design sources.
3. Add the corresponding testbench files from `tb/` as simulation sources.
4. Run **Behavioral Simulation** to verify functionality against the testbench.
5. Run **Synthesis** (`Run Synthesis`) to generate the synthesized netlist and check for timing/utilization reports.
6. (Optional) Run **Implementation** and generate the bitstream if targeting actual hardware.

## Testbench Status

- [x] Half-Wave Rectifier — testbench written and simulated
- [x] Full-Wave Rectifier — testbench written and simulated
- [x] Mux 4:1 — testbench written and simulated
- [x] Synthesis completed in Vivado for all modules

## Results

Simulation waveforms confirm correct functional behavior for all three modules, and synthesis completed without errors in Vivado. Refer to the `synth/` folder for synthesis reports and schematic snapshots.

## Author

2nd Year ECE Student
