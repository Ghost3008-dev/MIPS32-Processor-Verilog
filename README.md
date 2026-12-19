# MIPS32 5-Stage Pipelined Processor in Verilog

A simplified 32-bit MIPS processor with a 5-stage pipeline, written in Verilog. It uses a **two-phase clock** (`clk1`, `clk2`) and includes three testbenches that run real programs: addition, load/store, and a factorial loop with branching.

## Architecture

The pipeline has five stages, separated by pipeline registers (`IF_ID`, `ID_EX`, `EX_MEM`, `MEM_WB`):

| Stage | Name | Clock phase | What it does |
|-------|------|-------------|--------------|
| IF  | Instruction Fetch | `clk1` | Reads the instruction at `PC`, increments `PC`, handles taken branches |
| ID  | Instruction Decode | `clk2` | Reads source registers, sign-extends the immediate, decodes instruction type |
| EX  | Execute | `clk1` | ALU operation, address calculation, branch condition and target |
| MEM | Memory Access | `clk2` | Loads from or stores to data memory |
| WB  | Write Back | `clk1` | Writes the result into the register file, or halts the processor |

**Key specifications**
- 32 general-purpose 32-bit registers (`R0` always reads as 0)
- 1024 x 32-bit unified memory
- Branches are resolved in the EX stage; instructions fetched after a taken branch are squashed using the `TAKEN_BRANCH` flag
- Execution stops when `HLT` reaches the WB stage (or when an invalid opcode is decoded)

> **Note:** This design has no data forwarding or hazard detection. To avoid data hazards, the test programs insert dummy instructions (`OR R7, R7, R7`) between dependent instructions.

## Supported Instructions

| Instruction | Opcode | Type | Operation |
|-------------|--------|------|-----------|
| `ADD`   | `000000` | R | `rd = rs + rt` |
| `SUB`   | `000001` | R | `rd = rs - rt` |
| `AND`   | `000010` | R | `rd = rs & rt` |
| `OR`    | `000011` | R | `rd = rs \| rt` |
| `SLT`   | `000100` | R | `rd = (rs < rt)` |
| `MUL`   | `000101` | R | `rd = rs * rt` |
| `LW`    | `001000` | I | `rt = Mem[rs + imm]` |
| `SW`    | `001001` | I | `Mem[rs + imm] = rt` |
| `ADDI`  | `001010` | I | `rt = rs + imm` |
| `SUBI`  | `001011` | I | `rt = rs - imm` |
| `SLTI`  | `001100` | I | `rt = (rs < imm)` |
| `BNEQZ` | `001101` | I | Branch to `NPC + imm` if `rs != 0` |
| `BEQZ`  | `001110` | I | Branch to `NPC + imm` if `rs == 0` |
| `HLT`   | `111111` | - | Halt the processor |

**Instruction formats**
```
R-type: | opcode (6) | rs (5) | rt (5) | rd (5) | unused (11) |
I-type: | opcode (6) | rs (5) | rt (5) |      immediate (16)  |
```

## Repository Structure

| File | Description |
|------|-------------|
| `MIPS-32.v` | Processor module (`MIPS32_Processor`) |
| `MIPS-32-test1.v` | Testbench 1: adds three numbers |
| `MIPS-32-test2.v` | Testbench 2: load, add and store |
| `MIPS-32-test3.v` | Testbench 3: factorial using a loop |
| `mip-vals.vcd` | Waveform dump from a simulation run |
| `processor.vcd` | Waveform dump of the processor |

## Test Programs

All three testbenches define a module named `test_mips32`, so **compile and run them one at a time**.

### Test 1: Adding numbers
Loads 10, 20 and 25 into `R1`, `R2`, `R3` with `ADDI`, then computes `R4 = R1 + R2` and `R5 = R4 + R3`.

Expected output:
```
R0 =  0
R1 = 10
R2 = 20
R3 = 25
R4 = 30
R5 = 55
```

### Test 2: Load, add and store
Loads the word at `Mem[120]` (85), adds 45, and stores the result in `Mem[121]`.

Expected output:
```
Mem[120]:   85
Mem[121]:  130
```

### Test 3: Factorial
Reads `N = 7` from `Mem[200]`, computes `N!` using a `MUL` / `SUBI` / `BNEQZ` loop, and stores the result in `Mem[198]`.

Expected result: `Mem[198] = 5040`

## How to Run

**Requirements:** [Icarus Verilog](https://bleyer.org/icarus/) and [GTKWave](https://gtkwave.sourceforge.net/)

Run these from the project folder:

```powershell
# Compile and simulate (replace test1 with test2 or test3 for the others)
iverilog -o sim MIPS-32.v MIPS-32-test1.v
vvp sim

# View waveforms
gtkwave mip-vals.vcd
```

Each testbench writes its waveform to `mip-vals.vcd`, so a new run overwrites the previous one.

## Limitations and Future Work
- Add data forwarding and hazard detection so dummy instructions are not needed
- Add more instructions (jumps, shifts, `XOR`, etc.)
- Use separate instruction and data memories
- Make the testbenches self-checking

## Author

**Aryan**
