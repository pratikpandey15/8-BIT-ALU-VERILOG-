<h1 align="center">8-Bit Arithmetic Logic Unit (ALU) in Verilog</h1>

<p align="center">
  <strong>A clean, modular, synthesizable 8-bit ALU with arithmetic, logic, and shift operations, status flags, and a self-checking testbench</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HDL-Verilog-F72585?style=for-the-badge" alt="Verilog" />
  <img src="https://img.shields.io/badge/Simulation-Icarus%20Verilog-00B4D8?style=for-the-badge" alt="Icarus Verilog" />
  <img src="https://img.shields.io/badge/Waveforms-GTKWave-7209B7?style=for-the-badge" alt="GTKWave" />
  <img src="https://img.shields.io/badge/Width-8--bit-FF9E00?style=for-the-badge" alt="8-bit" />
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-operations">Operations</a> •
  <a href="#-status-flags">Status Flags</a> •
  <a href="#-simulation">Simulation</a> •
  <a href="#-roadmap">Roadmap</a>
</p>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Architecture](#-architecture)
- [Interface](#-interface)
- [Operations](#-operations)
- [Status Flags](#-status-flags)
- [Repository Structure](#-repository-structure)
- [Quick Start](#-quick-start)
- [Simulation](#-simulation)
- [Verification](#-verification)
- [Waveform Analysis](#-waveform-analysis)
- [Limitations](#-limitations)
- [Roadmap](#-roadmap)
- [Tools & Technologies](#-tools--technologies)
- [Author](#-author)

---

## 🔍 Overview

This project implements an **8-bit Arithmetic Logic Unit (ALU)**, the datapath block that performs arithmetic, logical, and shift operations in a processor. An opcode selects the operation, and the ALU produces an 8-bit result along with status flags that a controller or processor can use for branching and decisions.

The design is written in synthesizable Verilog, with a separate testbench that drives the inputs and checks the outputs.

---

## ✨ Features

- **Arithmetic operations**: addition and subtraction
- **Logic operations**: bitwise AND, OR, and XOR
- **Shift and pass operations**: shift left, shift right, and pass A
- **Status flags**: zero, carry, and overflow
- **Opcode-driven**: one select input chooses the operation
- **Single combinational datapath**: no clock required for the core operation
- **Separate testbench**: drives stimulus and checks results

---

## 🧱 Architecture

```text
              ┌──────────────────────────────────┐
      A[7:0] ─►                                  │
                │            8-bit ALU             │──► Result[7:0]
      B[7:0] ─►                                  │
                │  Arithmetic │ Logic │ Shift/Pass  │──► Zero
    opcode   ─►                                  │──► Carry
                │                                  │──► Overflow
              └──────────────────────────────────┘
```

A block diagram with the full datapath is in [`alu-block-diagram.pdf`](alu-block-diagram.pdf).

---

## 🔌 Interface

| Signal | Direction | Width | Description |
|---|---|:---:|---|
| `A` | Input | 8 | First operand |
| `B` | Input | 8 | Second operand (not used by shift and pass operations) |
| `opcode` | Input | `[N:0]` | Selects the operation (encoding in the table below) |
| `result` | Output | 8 | ALU output |
| `zero` | Output | 1 | High when `result` is `0x00` |
| `carry` | Output | 1 | Carry out from addition, or borrow from subtraction |
| `overflow` | Output | 1 | Signed overflow for addition and subtraction |

> Port names are the conventional ones for this design. Confirm them against [`rtl/alu8.v`](rtl/alu8.v) before use.

---

## ⚙️ Operations

| Opcode | Operation | Result |
|:---:|---|---|
| `[fill from alu8.v]` | Addition | `A + B` |
| `[fill from alu8.v]` | Subtraction | `A - B` |
| `[fill from alu8.v]` | Bitwise AND | `A & B` |
| `[fill from alu8.v]` | Bitwise OR | `A \| B` |
| `[fill from alu8.v]` | Bitwise XOR | `A ^ B` |
| `[fill from alu8.v]` | Shift left | `A << 1` |
| `[fill from alu8.v]` | Shift right | `A >> 1` |
| `[fill from alu8.v]` | Pass A | `A` |

Confirm the shift behavior (logical or arithmetic, and the bit shifted in) against the RTL before publishing.

---

## 🚩 Status Flags

| Flag | Set when |
|---|---|
| **Zero** | The 8-bit result is `0x00` |
| **Carry** | Addition produces a carry out of bit 7, or subtraction borrows |
| **Overflow** | The signed result of addition or subtraction does not fit in 8 bits |

Flags for logic and shift operations follow the behavior defined in `alu8.v`.

---

## 📁 Repository Structure

```text
8-bit-ALU/
├── rtl/
│   └── alu8.v                    # 8-bit ALU source
├── testbench/
│   └── alu8-tb.v                 # Testbench for simulation and verification
├── alu-block-diagram.pdf         # Architecture and block diagram
├── simulation_demo.pdf           # Simulation output preview
├── .gitignore
└── README.md
```

---

## 🚀 Quick Start

```bash
git clone https://github.com/pratikpandey15/8-bit-ALU.git
cd 8-bit-ALU
```

---

## ▶️ Simulation

### Compile and run with Icarus Verilog

```bash
iverilog -o alu_sim testbench/alu8-tb.v rtl/alu8.v
vvp alu_sim
```

### View waveforms (optional)

If the testbench dumps a VCD file, open it in GTKWave:

```bash
gtkwave alu8.vcd
```

Add `A`, `B`, `opcode`, `result`, `zero`, `carry`, and `overflow` to the waveform view.

---

## ✅ Verification

The testbench drives `A`, `B`, and `opcode` through each operation and compares `result` and the flags against expected values.

| Test group | What it checks |
|---|---|
| Addition | Normal sums, carry out, and signed overflow |
| Subtraction | Normal differences, borrow, and signed overflow |
| Logic | AND, OR, and XOR on representative bit patterns |
| Shift and pass | Shift left, shift right, and pass A |
| Flags | Zero, carry, and overflow for each case |

**Result:** `[record the actual testbench output here, for example: PASS, N/N checks]`

---

## 📈 Waveform Analysis

Check these behaviors in the waveform:

- `result` changes as soon as `opcode`, `A`, or `B` change, since the datapath is combinational
- `zero` goes high only when `result` is `0x00`
- `carry` and `overflow` change only for the operations that define them
- Shift and pass operations ignore `B`

A screenshot of the waveform is available in [`simulation_demo.pdf`](simulation_demo.pdf).

---

## ⚠️ Limitations

- Operates on 8-bit operands only. There is no wider or configurable width.
- Combinational only. No pipelining or registered outputs.
- Operations are limited to the list above. There is no multiplication, division, or rotate.
- Not yet synthesized or tested on an FPGA board.

---

## 🗺️ Roadmap

- [ ] Add multiplication and division
- [ ] Add rotate-left and rotate-right operations
- [ ] Parameterize the operand width
- [ ] Add a registered output option for pipelined use
- [ ] Run Yosys synthesis and record LUT and timing results
- [ ] Add SystemVerilog assertions for the flag logic

---

## 🛠️ Tools & Technologies

- Verilog HDL
- Icarus Verilog
- GTKWave
- Git & GitHub

---



