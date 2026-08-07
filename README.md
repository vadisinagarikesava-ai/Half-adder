# Half Adder using Verilog

## Objective
Design and simulate a Half Adder using Verilog HDL.

## Theory
A Half Adder is a combinational circuit that adds two single-bit binary numbers.

### Inputs
- A
- B

### Outputs
- Sum
- Carry

### Boolean Equations

Sum = A ^ B

Carry = A & B

### Truth Table

| A | B | Sum | Carry |
|---|---|-----|-------|
| 0 | 0 |  0  |   0   |
| 0 | 1 |  1  |   0   |
| 1 | 0 |  1  |   0   |
| 1 | 1 |  0  |   1   |

## Files

- half_adder.v – Verilog source code
- half_adder_tb.v – Testbench
- output.txt – Expected simulation output

## Software Required

- ModelSim
- Vivado Simulator
- Icarus Verilog
- GTKWave (optional)

## Compilation

iverilog half_adder.v half_adder_tb.v -o halfadder

## Run

vvp halfadder