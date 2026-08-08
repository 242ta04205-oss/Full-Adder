# Verilog Full Adder

## Overview

This project implements a **1-bit Full Adder** using Verilog HDL.

A full adder adds three 1-bit binary inputs:

* `A` – First input
* `B` – Second input
* `Cin` – Carry input

It produces two outputs:

* `Sum` – Result of the addition
* `Cout` – Carry output

## Full Adder Logic

The Boolean equations used are:

```text
Sum  = A XOR B XOR Cin

Cout = (A AND B) OR (B AND Cin) OR (A AND Cin)
```

## Project Structure

```text
full-adder-verilog/
│
├── README.md
├── src/
│   └── full_adder.v
│
├── testbench/
│   └── full_adder_tb.v
│
├── simulation/
│   └── waveform.vcd
│
└── .gitignore
```

## Truth Table

| A | B | Cin | Sum | Cout |
| - | - | --- | --- | ---- |
| 0 | 0 | 0   | 0   | 0    |
| 0 | 0 | 1   | 1   | 0    |
| 0 | 1 | 0   | 1   | 0    |
| 0 | 1 | 1   | 0   | 1    |
| 1 | 0 | 0   | 1   | 0    |
| 1 | 0 | 1   | 0   | 1    |
| 1 | 1 | 0   | 0   | 1    |
| 1 | 1 | 1   | 1   | 1    |

## Simulation

This project can be simulated using **Icarus Verilog** and the waveform can be viewed using **GTKWave**.

### Compile

```bash
iverilog -o full_adder_sim src/full_adder.v testbench/full_adder_tb.v
```

### Run Simulation

```bash
vvp full_adder_sim
```

The testbench generates:

```text
simulation/waveform.vcd
```

### View Waveform

```bash
gtkwave simulation/waveform.vcd
```

The waveform shows the changes in `A`, `B`, `Cin`, `Sum`, and `Cout`.

## Expected Output

```text
A B Cin | Sum Cout
------------------
0 0  0  |  0    0
0 0  1  |  1    0
0 1  0  |  1    0
0 1  1  |  0    1
1 0  0  |  1    0
1 0  1  |  0    1
1 1  0  |  0    1
1 1  1  |  1    1
```

## Tools Used

* Verilog HDL
* Icarus Verilog
* GTKWave
* Git
* GitHub

## Learning Objectives

This project demonstrates:

1. Basic Verilog module design
2. Combinational logic
3. XOR, AND, and OR operations
4. Verilog testbench creation
5. Simulation and waveform generation
6. Using Git and GitHub for HDL projects

## Author

**Your Name**

This project was created as a digital logic / Verilog HDL learning project.
