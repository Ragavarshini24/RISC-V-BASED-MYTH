# Day 5: Pipelined RISC-V CPU using TL-Verilog

## Overview

Day 5 focuses on implementing a pipelined RISC-V processor using TL-Verilog in the Makerchip IDE as part of the RISC-V MYTH Workshop (Microprocessor for You in Thirty Hours).

Building upon the single-stage RISC-V processor developed on Day 4, this implementation introduces a multi-stage pipeline to improve instruction execution efficiency. The processor is divided into different stages to perform instruction fetching, decoding, register reading, execution, memory access, and write-back.

The implementation gradually develops the processor through multiple labs, covering pipeline control, instruction decoding, ALU operations, register forwarding, branch handling, jump instructions, and data memory operations.

The final processor executes a test program that calculates the sum of integers from 1 to 9, stores the result in data memory, and loads it back into a register for verification.

## Objectives

- Understand the fundamentals of pipelined processor architecture.

- Convert a single-stage RISC-V processor into a multi-stage pipeline.

- Implement instruction fetch, decode, execution, memory, and write-back stages.

- Develop RV32I instruction decoding and ALU operations.

- Implement register file bypassing (data forwarding).

- Handle branch and jump instructions with pipeline control.

- Understand pipeline hazards and instruction squashing.

- Implement load and store operations using data memory.

- Verify processor functionality using the Sum of 1 to 9 test program.

## Tools and Technologies

- **Platform:** Makerchip IDE
- **Language:** TL-Verilog
- **Architecture:** RISC-V RV32I
- **Simulation:** SandPiper / Verilator
- **Visualization:** Makerchip CPU Visualization

## Pipeline Architecture

The processor is organized into the following stages:

| Stage | Function |
|---|---|
| @0 | Program Counter (PC) update and instruction memory address |
| @1 | Instruction fetch, instruction decoding, and immediate generation |
| @2 | Register file read, operand forwarding, and target address calculation |
| @3 | ALU operations, branch evaluation, hazard handling, and register write control |
| @4 | Data memory read/write operations |
| @5 | Load data handling and simulation result verification |

The pipeline allows instructions to progress through different stages simultaneously. After removing the initial three-cycle instruction spacing, the processor is designed to issue approximately one instruction per cycle during normal execution.

## Contents

1. Starting point and test program
2. Lab 1: 3 cycle valid
3. Lab 2: 3 cycle RISC-V
4. Lab 3: Partition into pipeline stages
5. Lab 4: Register file bypass
6. Lab 5: Branches at one instruction per cycle
7. Lab 6: Complete instruction decode
8. Lab 7: Complete ALU
9. Lab 8: Redirect loads
10. Lab 9: Load data
11. Lab 10: Data memory
12. Lab 11: Load and store in the program
13. Lab 12: Jumps
14. Results and screenshots

## 1. Starting point and test program

My Day 4 core already had the PC, instruction fetch, instruction type decode, immediate decode, field extraction, register file read and write, ADD and ADDI in the ALU, branches and a testbench. All of that logic sat in a single stage. For Day 5 I reused it and moved most of it into different stages.

Before changing anything I saved the working Day 4 version as a separate backup.

The test program sums 1 to 9 in a loop, and later stores the result to memory and loads it back:

```
m4_asm(ADD,  r10, r0,  r0)             // r10 = 0
m4_asm(ADD,  r14, r10, r0)             // sum = 0
m4_asm(ADDI, r12, r10, 1010)           // limit = 10 (immediates are binary)
m4_asm(ADD,  r13, r10, r0)             // counter = 0
// loop:
m4_asm(ADD,  r14, r13, r14)            // sum += counter
m4_asm(ADDI, r13, r13, 1)              // counter++
m4_asm(BLT,  r13, r12, 1111111111000)  // branch back while counter < limit
m4_asm(ADD,  r10, r14, r0)             // r10 = final sum
m4_asm(SW,   r0,  r10, 100)            // added in Lab 11: store sum at byte address 4
m4_asm(LW,   r15, r0,  100)            // added in Lab 11: load it back into r15
```

The sum is 1+2+...+9 = 45 = `0x2d`. Registers reset to their own index (x5 is 5, x15 is 15), which made register reads easy to check.

The pass condition started on `xreg[10]` and moved to `xreg[15]` in Lab 11:

```
*passed = |cpu/xreg[15]>>5$value == (1+2+3+4+5+6+7+8+9);
*failed = 1'b0;
```

## 2. Lab 1: 3 cycle valid

**Goal:** make the pipeline correct before making it fast. If a new instruction starts only every 3 cycles, each instruction finishes before the next one needs its result, so no hazard can happen.

**What I added in `@0`:**

```
$start = >>1$reset && !$reset;        // first cycle after reset ends
$valid = $reset ? 1'b0 :
         $start ? 1'b1 :
                  >>3$valid;          // repeat every 3 cycles
```

In the waveform, `$start` pulses for one cycle right after reset ends, and `$valid` pulses with `$start` and then every 3 cycles.

## 3. Lab 2: 3 cycle RISC-V

**Goal:** make bubbles (`$valid` equal to 0) harmless.

**What I changed:**

1. Gated the register file write with `$valid`.
2. Added `$valid_taken_br = $valid && $taken_br` for the PC redirect, so an invalid branch cannot redirect.
3. Made `$inc_pc` its own signal so it can be read from 3 cycles back.

```
$inc_pc[31:0] = $pc + 32'd4;
$pc[31:0] = >>1$reset ? 32'd0 :
            >>3$valid_taken_br ? >>3$br_tgt_pc :
                                 >>3$inc_pc;

$rf_wr_en = $rd_valid && ($rd != 5'b0) && $valid;
$valid_taken_br = $valid && $taken_br;
```

**Why `>>3`:** in this slow mode the next valid instruction follows the previous valid instruction, which was 3 cycles ago.

## 4. Lab 3: Partition into pipeline stages

**Goal:** give each function its own stage.

```
@0   $reset, $valid, PC mux, $inc_pc, instruction memory address
@1   $instr, type decode, $imm, field extraction, $dec_bits and $is_* flags
@2   register file read (rf_rd_en and rf_rd_index), $src1_value, $src2_value
@3   ALU $result, $taken_br, $br_tgt_pc, $valid_taken_br, register file write
```

The register file macro reads in `@2` and writes in `@3`:

```
|cpu
   m4+imem(@1)
   m4+rf(@2, @3)
```

**Rule I learned:** a signal can be used in the same stage or a later one, never an earlier one. TL-Verilog aligns values between stages automatically, so I removed the old `>>1` dependencies inside the pipeline.

## 5. Lab 4: Register file bypass

**Goal:** prepare for one instruction per cycle.

**Problem:** the next instruction can read a register in `@2` in the same cycle that the previous instruction is still producing its value in `@3`. The register file has not been updated yet, so the read would return an old value.

**Fix:** if the previous instruction was writing the register file, and its destination matches the register being read, take its write data directly.

```
$src1_value[31:0] = (>>1$rf_wr_en && (>>1$rf_wr_index == $rf_rd_index1)) ? >>1$rf_wr_data :
                                                                           $rf_rd_data1;
$src2_value[31:0] = (>>1$rf_wr_en && (>>1$rf_wr_index == $rf_rd_index2)) ? >>1$rf_wr_data :
                                                                           $rf_rd_data2;
```

I forward `$rf_wr_data` and not `$result`. They are equal for normal instructions, but `$rf_wr_data` also carries load data (Lab 9), so it stays correct after a load.

## 6. Lab 5: Branches at one instruction per cycle

**Goal:** remove the 3 cycle spacing.

**Changes:**

1. Removed `$start` and the repeating `$valid` from `@0`.
2. The PC now increments every cycle, so the default PC source became `>>1$inc_pc`.
3. Moved `$valid` to `@3`. An instruction is valid only if neither of the previous two instructions was a valid taken branch.
4. The branch redirect stays at `>>3`.

```
// @0
$pc[31:0] = >>1$reset ? 32'd0 :
            >>3$valid_taken_br ? >>3$br_tgt_pc :
                                 >>1$inc_pc;

// @3
$valid = !$reset && !(>>1$valid_taken_br || >>2$valid_taken_br);
```

**Why 2 cycles:** a branch is resolved in `@3`, but by then two more instructions from the wrong path are already in the pipeline. Marking them invalid stops them from writing the register file or redirecting the PC. This costs 2 cycles on every taken branch.

## 7. Lab 6: Complete instruction decode

**Goal:** identify every RV32I instruction (except FENCE, ECALL and EBREAK).

Each instruction is identified from an 11 bit value of `{instr[30], funct3, opcode}`, matched with `==?` so that `x` bits are don't cares:

```
$dec_bits[10:0] = {$instr[30], $funct3, $opcode};
$is_beq  = $dec_bits ==? 11'bx_000_1100011;
$is_add  = $dec_bits ==? 11'b0_000_0110011;
$is_sub  = $dec_bits ==? 11'b1_000_0110011;
$is_srai = $dec_bits ==? 11'b1_101_0010011;
```

I decoded these groups:

1. Upper immediate and jumps: LUI, AUIPC, JAL, JALR
2. Branches: BEQ, BNE, BLT, BGE, BLTU, BGEU
3. Stores: SB, SH, SW
4. Immediate arithmetic: ADDI, SLTI, SLTIU, XORI, ORI, ANDI, SLLI, SRLI, SRAI
5. Register arithmetic: ADD, SUB, SLL, SLT, SLTU, XOR, SRL, SRA, OR, AND
6. All loads treated the same, decoded from the opcode only: `$is_load = $opcode == 7'b0000011;`

**Why bit 30 and not `$funct7[5]`:** `$funct7` only exists for R type instructions. SRAI is an I type that still needs bit 30 to be told apart from SRLI.

Until the new instructions were used, I silenced the unused signal warnings with `` `BOGUS_USE(...) `` (signal names separated by spaces, no commas).

## 8. Lab 7: Complete ALU

**Goal:** give every instruction a `$result`.

SLT, SLTI, SRA and SRAI need intermediate signals:

```
$sltu_rslt[31:0]  = {31'b0, $src1_value < $src2_value};
$sltiu_rslt[31:0] = {31'b0, $src1_value < $imm};

$sext_src1[63:0]  = { {32{$src1_value[31]}}, $src1_value };
$sra_rslt[63:0]   = $sext_src1 >> $src2_value[4:0];
$srai_rslt[63:0]  = $sext_src1 >> $imm[4:0];
```

1. SLT and SLTI reuse the unsigned compares. If the two sign bits match, the unsigned answer is right. If they differ, the answer is just bit 31 of source 1.
2. SRA and SRAI shift a 64 bit sign extended copy and keep the low 32 bits, so the top bits fill with the sign.
3. JAL and JALR write `PC + 4` into `rd` (the return address).
4. LUI is `{imm[31:12], 12'b0}` and AUIPC is `PC + imm`.

The `$result` mux lists every instruction in a ternary chain and ends with `32'bx` as the default.

## 9. Lab 8: Redirect loads

**Goal:** handle the load hazard.

**Problem:** load data is not ready until `@5`, so the two instructions behind a load cannot be allowed to run. A load is treated like a branch.

```
// @3
$valid_load = $valid && $is_load;
$valid = !$reset && !(>>1$valid_taken_br || >>2$valid_taken_br ||
                      >>1$valid_load     || >>2$valid_load);

// @0, added to the PC mux after the branch case
>>3$valid_load ? >>3$inc_pc :
```

The PC is sent back to the instruction right after the load, so the squashed instructions are fetched again. The branch case stays first in the mux, so a taken branch wins over a load redirect.

## 10. Lab 9: Load data

**Goal:** write the loaded value into the register file.

1. Loads and stores compute their address exactly like ADDI (`rs1 + imm`), so I added `$is_load` and `$is_s_instr` to the `$result` mux.
2. A load's data shows up two instructions later, using the write slot freed by the squashed instructions.

```
$rf_wr_en         = ($rd_valid && ($rd != 5'b0) && $valid) || >>2$valid_load;
$rf_wr_index[4:0] = >>2$valid_load ? >>2$rd      : $rd;
$rf_wr_data[31:0] = >>2$valid_load ? >>2$ld_data : $result;
```

3. As a temporary step, `$ld_data` was tied to zero in a new `@5` stage, and `m4+cpu_viz` moved to `@5`.

## 11. Lab 10: Data memory

**Goal:** connect a real data memory.

The memory has 16 words of 32 bits, so it uses address bits `[5:2]`. I enabled `m4+dmem(@4)` and replaced the temporary zero with the memory output:

```
// @4
$dmem_wr_en         = $is_s_instr && $valid;
$dmem_addr[3:0]     = $result[5:2];
$dmem_wr_data[31:0] = $src2_value;
$dmem_rd_en         = $is_load;

// @5
$ld_data[31:0] = $dmem_rd_data;
```

```
|cpu
   m4+imem(@1)
   m4+rf(@2, @3)
   m4+dmem(@4)

m4+cpu_viz(@5)
```

## 12. Lab 11: Load and store in the program

**Goal:** test the memory path end to end.

I added a store and a load to the end of the program, and moved the pass condition to register 15:

```
m4_asm(SW, r0,  r10, 100)    // store the sum at byte address 4
m4_asm(LW, r15, r0,  100)    // load it back into x15
```

The store directly follows `ADD r10, r14, r0`, so it also exercises the register file bypass.

## 13. Lab 12: Jumps

**Goal:** add JAL and JALR.

1. JAL jumps to `PC + imm`, the same calculation as a branch target, so it reuses `$br_tgt_pc`.
2. JALR jumps to `rs1 + imm`, so it needs its own target.
3. Both write `PC + 4` into `rd`, and both squash the two instructions behind them, like a taken branch.

```
// @3
$is_jump           = $is_jal || $is_jalr;
$valid_jump        = $valid && $is_jump;
$jalr_tgt_pc[31:0] = $src1_value + $imm;

$valid = !$reset && !(>>1$valid_taken_br || >>2$valid_taken_br ||
                      >>1$valid_load     || >>2$valid_load     ||
                      >>1$valid_jump     || >>2$valid_jump);

// @0
$pc[31:0] = >>1$reset ? 32'd0 :
            >>3$valid_taken_br                ? >>3$br_tgt_pc :
            >>3$valid_load                    ? >>3$inc_pc :
            (>>3$valid_jump && >>3$is_jal)    ? >>3$br_tgt_pc :
            (>>3$valid_jump && >>3$is_jalr)   ? >>3$jalr_tgt_pc :
                                                >>1$inc_pc;
```


## 14. Results and screenshots

The simulation ends with `Simulation PASSED!!!`.

1. `x14` builds the running sum 1, 3, 6, 10, 15, 21, 28, 36, 45 (`0x01` to `0x2d`).
2. `x10` ends at `0x2d`.
3. After the `LW`, `x15` changes from `0x0f` to `0x2d`.
4. After each taken `BLT`, `$valid` drops for two cycles and then the PC returns to the loop start.

Fetch and decode signals in the waveform (`$pc`, `$inc_pc`, `$instr`, `$imm`, `$dec_bits`, the `$is_*` flags and the data memory signals):

<img width="1920" height="1080" alt="Screenshot 2026-12-17 113204" src="https://github.com/user-attachments/assets/e29d7d3b-3eb0-492a-bf08-0580d01a2cee" />

<img width="1920" height="1080" alt="Screenshot 2026-12-17 113221" src="https://github.com/user-attachments/assets/ce8d0c66-6528-4eb1-a498-adbed4c13363" />

<img width="1920" height="1080" alt="Screenshot 2026-12-17 113238" src="https://github.com/user-attachments/assets/13b49da7-7b60-474b-9aba-bcfbf4030480" />

<img width="1920" height="1080" alt="Screenshot 2026-12-17 113302" src="https://github.com/user-attachments/assets/4b64c96f-357c-41bc-a297-ed83b4912169" />

## Key Learning Outcomes

- Through the Day 5 implementation, I gained practical understanding of:

- Pipelined RISC-V processor architecture and instruction execution.

- Breaking processor operations into multiple pipeline stages.

- RV32I instruction decoding using TL-Verilog.

- Designing arithmetic, logical, comparison, and shift operations.

- Register file bypassing and data forwarding techniques.

- Handling control hazards through branch and jump squashing.

- Managing load-related pipeline dependencies.

- Integrating instruction memory, register file, and data memory.

- Understanding valid signals and pipeline control.

- Verifying processor functionality using simulation waveforms and register values.

## Conclusion

Day 5 provided practical experience in developing a pipelined RISC-V processor using TL-Verilog in the Makerchip platform.

Starting from the single-stage processor developed on Day 4, the implementation was extended with multiple pipeline stages, complete RV32I instruction decoding, ALU operations, register forwarding, branch and jump handling, and data memory integration.

This implementation strengthened my understanding of processor architecture, pipeline execution, hazard handling, and RTL design concepts as part of the RISC-V MYTH Workshop.





