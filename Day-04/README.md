# Day 4: Building a RISC-V Core in TL-Verilog (MYTH Workshop)

This repository contains my lab work and implementation from the RISC-V based MYTH Workshop (Microprocessor for You in Thirty Hours), covering Day 4 and the related Day 5 concepts. The processor is developed using TL-Verilog and simulated in the Makerchip IDE.

**Workshop Credits:** Steve Hoover (Redwood EDA) and VLSI System Design.

**Starting Repository:** https://github.com/stevehoover/RISC-V_MYTH_Workshop

## Contents

- Goal
- Tools
- Lab Progress
- Implementation Plan
- Lab-by-Lab Implementation
- Simulation Results
- Current Full Code
- Key Learning Outcomes
- Conclusion

---

## Goal

The main objective of this lab is to build a RISC-V (RV32I subset) processor step by step, starting with a basic single-cycle CPU and progressing towards a pipelined processor.

A sample assembly program is used to calculate the sum of numbers from 1 to 9. The final result is expected to be stored in register `x10`.

**Expected Result:**

```text
x10 = 1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9
x10 = 45
```

### Test Program

The following assembly instructions are used to perform the addition:

```text
m4_asm(ADD,  r10, r0,  r0)             // Initialize a0 = 0
m4_asm(ADD,  r14, r10, r0)             // Initialize sum = 0
m4_asm(ADDI, r12, r10, 1010)           // Set loop limit to 10
m4_asm(ADD,  r13, r10, r0)             // Initialize counter = 0

// Loop:
m4_asm(ADD,  r14, r13, r14)            // sum = sum + counter
m4_asm(ADDI, r13, r13, 1)              // Increment counter
m4_asm(BLT,  r13, r12, 1111111111000)  // Branch if counter < 10

m4_asm(ADD,  r10, r14, r0)             // Store final sum in x10
```

The program uses arithmetic instructions and a conditional branch instruction to execute the loop.

---

## Tools

| Tool | Purpose |
|---|---|
| Makerchip IDE | Writing, compiling, and simulating TL-Verilog code |
| TL-Verilog | Hardware description language used for processor design |
| SandPiper | Converts TL-Verilog descriptions into Verilog |
| RISC-V ISA | Instruction set architecture used for the processor |
| Waveform Viewer | Observing and debugging processor signals |

---

## Lab Progress

The following table summarizes the implementation progress.

| Lab | Status |
|---|---|
| Next PC | Completed, waveform verified |
| Fetch – Parts 1 and 2 | Completed, waveform verified |
| Instruction Types Decode | Completed, waveform verified |
| Instruction Immediate Decode | Completed, waveform verified |
| Instruction Field Decode | Completed |
| Instruction Decode | Completed, waveform verified |
| Register File Read – Parts 1 and 2 | Completed |
| ALU (ADD, ADDI) | Completed |
| Register File Write | Completed |
| Branches – $taken_br, $br_tgt_pc and PC Mux | Completed, loop observed in waveform |
| Testbench | Next |
| Pipelining, Control and Read-After-Write Hazards | Planned for Day 5 |

---

## Implementation Plan

### Processor Architecture

The basic processor consists of the following functional blocks:

- Program Counter with sequential increment and branch-target selection.
- Instruction Memory for instruction fetching.
- Instruction Decoder for identifying instruction operations.
- Register File for reading and writing register values.
- ALU for arithmetic operations.
- Data Memory interface.
- Branch logic for conditional execution.
- Register File Writeback.

### Implementation Sequence

The processor was developed in the following order:

1. Program Counter implementation.
2. Instruction Memory Read (Fetch).
3. Instruction Type Decoding.
4. Immediate Generation.
5. Instruction Field Decoding.
6. Instruction Decoding.
7. Register File Read.
8. ALU Implementation.
9. Register File Write.
10. Branch Condition Evaluation.
11. Branch Target Calculation and PC Selection.

All the processor logic is implemented inside the `|cpu` pipeline using stages `@0` and `@1` for the basic single-cycle implementation.

---

## Lab-by-Lab Implementation

All the following code sections are implemented inside the `|cpu` pipeline in the Makerchip template. The required macros such as `m4+imem`, `m4+rf`, and `m4+cpu_viz` are instantiated at the bottom of the code.

### 1. Next Program Counter (PC)

The Program Counter stores the address of the current instruction.

During reset, the PC is initialized to zero. During normal execution, it increments by 4 because each RISC-V instruction occupies 32 bits (4 bytes).

**TL-Verilog Code:**

```verilog
|cpu
   @0
      $reset = *reset;
      $pc[31:0] = >>1$reset ? 32'b0 : >>1$pc + 32'd4;
```

**Explanation:**

- `$reset` identifies the reset condition.
- When reset is active, the PC is set to zero.
- Otherwise, the PC advances by 4.

**Expected Observation:**

After reset, the PC follows the sequence:

```text
0 → 4 → 8 → 12 → 16 → ...
```

<img width="1920" height="1080" alt="Screenshot 2026-12-16 122114" src="https://github.com/user-attachments/assets/3b99c3a0-2413-48b8-9c20-4c7a5c53e30b" />


### 2. Instruction Fetch

The instruction fetch stage retrieves instructions from instruction memory using the address generated by the PC.

First, the instruction memory macro `m4+imem(@1)` and CPU visualization macro `m4+cpu_viz(@4)` are enabled.

**TL-Verilog Code:**

```verilog
@0
   $imem_rd_en = !$reset;
   $imem_rd_addr[M4_IMEM_INDEX_CNT-1:0] = $pc[M4_IMEM_INDEX_CNT+1:2];

@1
   $instr[31:0] = $imem_rd_data[31:0];
```

**Explanation:**

- `$imem_rd_en` enables instruction memory reading when reset is inactive.
- `$imem_rd_addr` selects the instruction memory location.
- `$instr` stores the fetched 32-bit instruction.

Since the PC represents a byte address and each instruction is 4 bytes, the address bits are shifted appropriately to obtain the instruction index.

**Verification:**

The first instruction after reset is:

```text
ADD r10, r0, r0
```

The corresponding instruction value is:

```text
0x00000533
```

The fetched instruction is checked in the waveform.

<img width="1920" height="1080" alt="Screenshot 2026-12-16 123030" src="https://github.com/user-attachments/assets/24cae1fa-f22b-4f59-a6c1-2a8d4b37c905" />


### 3. Instruction Type Decoding

The instruction type decoder identifies the format of the fetched instruction by examining bits `[6:2]` of the instruction.

The supported instruction formats are:

- R-Type
- I-Type
- S-Type
- B-Type
- U-Type
- J-Type

**TL-Verilog Code:**

```verilog
$is_i_instr = $instr[6:2] ==? 5'b0000x ||
              $instr[6:2] ==? 5'b001x0 ||
              $instr[6:2] ==? 5'b11001;
$is_u_instr = $instr[6:2] ==? 5'b0x101;
$is_s_instr = $instr[6:2] ==? 5'b0100x;
$is_r_instr = $instr[6:2] ==? 5'b01011 ||
              $instr[6:2] ==? 5'b011x0 ||
              $instr[6:2] ==? 5'b10100;
$is_b_instr = $instr[6:2] ==? 5'b11000;
$is_j_instr = $instr[6:2] ==? 5'b11011;
```

**Explanation:**

Each instruction format is identified using its opcode pattern.

The `==?` operator supports wildcard matching, where `x` represents a don't-care bit.

**Expected Observation:**

- ADD is identified as an R-Type instruction.
- ADDI is identified as an I-Type instruction.
- BLT is identified as a B-Type instruction.

Only the corresponding instruction type signal should be active for a valid instruction.

<img width="1920" height="1080" alt="Screenshot 2026-12-16 123619" src="https://github.com/user-attachments/assets/fe55ceb1-2d5e-4598-81d4-ca6c10a3188d" />


### 4. Immediate Decode

Immediate values are extracted differently depending on the instruction format.

The immediate generator constructs a 32-bit value by combining the required instruction bits and performing sign extension wherever necessary.

**TL-Verilog Code:**

```verilog
$imm[31:0] = $is_i_instr ? { {21{$instr[31]}}, $instr[30:20] } :
             $is_s_instr ? { {21{$instr[31]}}, $instr[30:25], $instr[11:7] } :
             $is_b_instr ? { {20{$instr[31]}}, $instr[7], $instr[30:25], $instr[11:8], 1'b0 } :
             $is_u_instr ? { $instr[31:12], 12'b0 } :
             $is_j_instr ? { {12{$instr[31]}}, $instr[19:12], $instr[20], $instr[30:21], 1'b0 } :
                           32'b0;
```

**Explanation:**

- I-Type immediate: Extracted from instruction bits `[31:20]`.
- S-Type immediate: Constructed from bits `[31:25]` and `[11:7]`.
- B-Type immediate: Constructed using the branch immediate bit arrangement, including the least significant zero bit.
- U-Type immediate: Uses the upper 20 bits and appends 12 zeros.
- J-Type immediate: Uses the required instruction fields and appends a zero bit.

Sign extension is performed using the most significant immediate bit.

**Expected Values:**

For the sample program:

- ADDI immediate values include 10 and 1.
- BLT branch immediate is `0xFFFFFFF8`, representing -8.

<img width="1920" height="1080" alt="Screenshot 2026-12-16 124213" src="https://github.com/user-attachments/assets/6be8f881-1ff6-4b70-90c6-fd60770dc14c" />


### 5. Instruction Field Decode

In this stage, the instruction is separated into its individual fields.

The fields include:

- `funct7`
- `rs2`
- `rs1`
- `funct3`
- `rd`
- `opcode`

Validity signals determine whether a particular field is required for the current instruction format.

**TL-Verilog Code:**

```verilog
$funct7_valid = $is_r_instr;
$rs2_valid = $is_r_instr || $is_s_instr || $is_b_instr;
$rs1_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
$funct3_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
$rd_valid = $is_r_instr || $is_i_instr || $is_u_instr || $is_j_instr;

?$funct7_valid
   $funct7[6:0] = $instr[31:25];
?$rs2_valid
   $rs2[4:0] = $instr[24:20];
?$rs1_valid
   $rs1[4:0] = $instr[19:15];
?$funct3_valid
   $funct3[2:0] = $instr[14:12];
?$rd_valid
   $rd[4:0] = $instr[11:7];
$opcode[6:0] = $instr[6:0];
```

**Explanation:**

The validity conditions ensure that only the fields required by a particular instruction are extracted.

For example, `rs2` is required for R-Type, S-Type, and B-Type instructions, whereas `rd` is required for R-Type, I-Type, U-Type, and J-Type instructions.

<img width="1920" height="1080" alt="Screenshot 2026-12-16 161353" src="https://github.com/user-attachments/assets/c20064a0-4b29-4819-96a8-5ec9f12f8275" />


### 6. Instruction Decode

The instruction decoder determines the exact operation to be executed.

The decoder uses the combination of `funct7`, `funct3`, and `opcode` to identify the instruction.

**TL-Verilog Code:**

```verilog
$dec_bits[10:0] = {$funct7[5], $funct3, $opcode};

$is_beq  = $dec_bits ==? 11'bx_000_1100011;
$is_bne  = $dec_bits ==? 11'bx_001_1100011;
$is_blt  = $dec_bits ==? 11'bx_100_1100011;
$is_bge  = $dec_bits ==? 11'bx_101_1100011;
$is_bltu = $dec_bits ==? 11'bx_110_1100011;
$is_bgeu = $dec_bits ==? 11'bx_111_1100011;
$is_addi = $dec_bits ==? 11'bx_000_0010011;
$is_add  = $dec_bits ==? 11'b0_000_0110011;

`BOGUS_USE($is_beq $is_bne $is_blt $is_bge $is_bltu $is_bgeu $is_addi $is_add)
```

The following instructions are decoded:

| Instruction | Operation |
|---|---|
| BEQ | Branch if Equal |
| BNE | Branch if Not Equal |
| BLT | Branch if Less Than |
| BGE | Branch if Greater Than or Equal |
| BLTU | Branch if Less Than (Unsigned) |
| BGEU | Branch if Greater Than or Equal (Unsigned) |
| ADDI | Add Immediate |
| ADD | Add |

The `BOGUS_USE` macro is used to avoid unused-signal warnings.

<img width="1920" height="1080" alt="Screenshot 2026-12-16 164245" src="https://github.com/user-attachments/assets/59416b11-19e4-4477-9ec5-fba58ba4a98b" />


### 7. Register File Read

The register file is used to store and retrieve the processor's register values.

First, the register file macro `m4+rf(@1, @1)` is enabled.

**TL-Verilog Code:**

```verilog
$rf_rd_en1 = $rs1_valid;
$rf_rd_index1[4:0] = $rs1;

$rf_rd_en2 = $rs2_valid;
$rf_rd_index2[4:0] = $rs2;

$src1_value[31:0] = $rf_rd_data1;
$src2_value[31:0] = $rf_rd_data2;
```

**Explanation:**

- `$rf_rd_en1` and `$rf_rd_en2` enable the two register read ports.
- `$rf_rd_index1` and `$rf_rd_index2` select the source registers.
- `$src1_value` and `$src2_value` receive the corresponding register values.

During initialization, register values can be checked against their expected initial contents in the waveform.

### 8. Arithmetic Logic Unit (ALU)

The ALU performs arithmetic operations based on the decoded instruction.

In this implementation, ADD and ADDI instructions are supported.

**TL-Verilog Code:**

```verilog
$result[31:0] = $is_addi ? $src1_value + $imm :
                $is_add  ? $src1_value + $src2_value :
                           32'bx;
```

**Explanation:**

- ADDI performs addition between the first source register and the immediate value.
- ADD performs addition between two source register values.
- The computed result is stored in `$result`.

The result is forwarded to the register file write stage.

### 9. Register File Write

After the ALU generates the result, it is written into the destination register.

**TL-Verilog Code:**

```verilog
$rf_wr_en = $rd_valid && $rd != 5'b0;

$rf_wr_index[4:0] = $rd;

$rf_wr_data[31:0] = $result;
```

**Explanation:**

- `$rf_wr_en` enables register writing when the destination register is valid.
- `$rf_wr_index` selects the destination register.
- `$rf_wr_data` provides the data to be written.

The condition `rd != 5'b0` prevents writing into register `x0`, which always contains zero.

### 10. Branch Condition Evaluation

Branch instructions require comparison between two source register values.

The branch logic evaluates the condition and generates `$taken_br` to indicate whether the branch should be executed.

**TL-Verilog Code:**

```verilog
$taken_br = $is_beq  ? ($src1_value == $src2_value) :
            $is_bne  ? ($src1_value != $src2_value) :
            $is_blt  ? (($src1_value < $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
            $is_bge  ? (($src1_value >= $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
            $is_bltu ? ($src1_value < $src2_value) :
            $is_bgeu ? ($src1_value >= $src2_value) :
                       1'b0;
```

**Explanation:**

- BEQ checks whether both source values are equal.
- BNE checks whether both source values are different.
- BLT checks whether the first source value is less than the second.
- BGE checks whether the first source value is greater than or equal to the second.
- BLTU and BGEU perform unsigned comparisons.

For signed comparisons, the sign bits are considered because Verilog relational comparisons are unsigned for unsigned vector operands by default. The XOR correction handles cases where the two operands have different sign bits.

### 11. Branch Target Calculation and PC Selection

The branch target address is calculated using the current PC and the immediate value.

**Branch Target Calculation:**

```verilog
// Inside @1
$br_tgt_pc[31:0] = $pc + $imm;
```

**PC Selection:**

```verilog
// Inside @0
$pc[31:0] = >>1$reset ? 32'b0 :
            >>1$taken_br ? >>1$br_tgt_pc :
                           >>1$pc + 32'd4;
```

**Explanation:**

The PC selection logic has three conditions:

1. When reset is active, the PC is initialized to zero.
2. When the branch condition is satisfied, the PC is updated with the branch target.
3. Otherwise, the PC increments by 4 to execute the next sequential instruction.

This completes the branch implementation and allows the processor to execute the loop in the sample program.

---

## Simulation Results

After implementing the functional blocks, the processor is simulated in Makerchip to verify the execution of the sample assembly program.

### Important Waveform Observations

With branch handling implemented, the processor successfully executes the loop.

The following observations are made:

- The PC repeatedly reaches addresses `0x10`, `0x14`, and `0x18` while executing the loop.
- The counter value increases from 1 to 9.
- The branch condition `$taken_br` becomes active when the BLT condition is satisfied.
- The branch target redirects execution to the loop instruction.
- Once the counter reaches 10, the branch condition becomes false.
- Execution proceeds to address `0x1C`, where the final ADD instruction is executed.

<img width="1920" height="1080" alt="Screenshot 2026-12-16 193212" src="https://github.com/user-attachments/assets/ccc5aebe-5c2a-4842-ac1c-021d5eb6a804" />

<img width="1920" height="1080" alt="Screenshot 2026-12-16 193708" src="https://github.com/user-attachments/assets/ba628dda-a468-4b0a-88e3-6c76acceb366" />

<img width="1920" height="1080" alt="Screenshot 2026-12-16 193727" src="https://github.com/user-attachments/assets/3d85652a-bfd2-4b9a-a99b-77118c0dbd6f" />

<img width="1920" height="1080" alt="Screenshot 2026-12-16 193121" src="https://github.com/user-attachments/assets/05fb8f60-7ba0-4e9e-9155-46cabd142ebb" />

---

## Current Full Code

The complete implementation combines all the functional blocks inside the `|cpu` pipeline.

The following code represents the integrated RISC-V processor implementation.

```verilog
\m4_TLV_version 1d: tl-x.org

\SV
   // This code can be found in:
   // https://github.com/stevehoover/RISC-V_MYTH_Workshop

   m4_include_lib(['https://raw.githubusercontent.com/BalaDhinesh/RISC-V_MYTH_Workshop/master/tlv_lib/risc-v_shell_lib.tlv'])

\SV
   m4_makerchip_module

\TLV

   // Sum 1 to 9 program

   m4_asm(ADD, r10, r0, r0)
   m4_asm(ADD, r14, r10, r0)
   m4_asm(ADDI, r12, r10, 1010)
   m4_asm(ADD, r13, r10, r0)

   // Loop:
   m4_asm(ADD, r14, r13, r14)
   m4_asm(ADDI, r13, r13, 1)
   m4_asm(BLT, r13, r12, 1111111111000)
   m4_asm(ADD, r10, r14, r0)

   m4_define_hier(['M4_IMEM'], M4_NUM_INSTRS)

   |cpu

      @0
         $reset = *reset;

         // Next PC with branch redirection

         $pc[31:0] = >>1$reset ? 32'b0 :
                     >>1$taken_br ? >>1$br_tgt_pc :
                                    >>1$pc + 32'd4;

         // Instruction Fetch

         $imem_rd_en = !$reset;

         $imem_rd_addr[M4_IMEM_INDEX_CNT-1:0] =
            $pc[M4_IMEM_INDEX_CNT+1:2];

      @1

         $instr[31:0] = $imem_rd_data[31:0];

         // Instruction Type Decoding

         $is_i_instr = $instr[6:2] ==? 5'b0000x ||
                       $instr[6:2] ==? 5'b001x0 ||
                       $instr[6:2] ==? 5'b11001;

         $is_u_instr = $instr[6:2] ==? 5'b0x101;

         $is_s_instr = $instr[6:2] ==? 5'b0100x;

         $is_r_instr = $instr[6:2] ==? 5'b01011 ||
                       $instr[6:2] ==? 5'b011x0 ||
                       $instr[6:2] ==? 5'b10100;

         $is_b_instr = $instr[6:2] ==? 5'b11000;

         $is_j_instr = $instr[6:2] ==? 5'b11011;


         // Immediate Generation

         $imm[31:0] = $is_i_instr ? { {21{$instr[31]}}, $instr[30:20] } :
                      $is_s_instr ? { {21{$instr[31]}}, $instr[30:25], $instr[11:7] } :
                      $is_b_instr ? { {20{$instr[31]}}, $instr[7], $instr[30:25], $instr[11:8], 1'b0 } :
                      $is_u_instr ? { $instr[31:12], 12'b0 } :
                      $is_j_instr ? { {12{$instr[31]}}, $instr[19:12], $instr[20], $instr[30:21], 1'b0 } :
                                    32'b0;


         // Instruction Field Decoding

         $funct7_valid = $is_r_instr;

         $rs2_valid = $is_r_instr || $is_s_instr || $is_b_instr;

         $rs1_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;

         $funct3_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;

         $rd_valid = $is_r_instr || $is_i_instr || $is_u_instr || $is_j_instr;


         ?$funct7_valid
            $funct7[6:0] = $instr[31:25];

         ?$rs2_valid
            $rs2[4:0] = $instr[24:20];

         ?$rs1_valid
            $rs1[4:0] = $instr[19:15];

         ?$funct3_valid
            $funct3[2:0] = $instr[14:12];

         ?$rd_valid
            $rd[4:0] = $instr[11:7];

         $opcode[6:0] = $instr[6:0];


         // Instruction Decoding

         $dec_bits[10:0] = {$funct7[5], $funct3, $opcode};

         $is_beq  = $dec_bits ==? 11'bx_000_1100011;

         $is_bne  = $dec_bits ==? 11'bx_001_1100011;

         $is_blt  = $dec_bits ==? 11'bx_100_1100011;

         $is_bge  = $dec_bits ==? 11'bx_101_1100011;

         $is_bltu = $dec_bits ==? 11'bx_110_1100011;

         $is_bgeu = $dec_bits ==? 11'bx_111_1100011;

         $is_addi = $dec_bits ==? 11'bx_000_0010011;

         $is_add  = $dec_bits ==? 11'b0_000_0110011;

         `BOGUS_USE($is_beq $is_bne $is_blt $is_bge $is_bltu $is_bgeu $is_addi $is_add)


         // Register File Read

         $rf_rd_en1 = $rs1_valid;

         $rf_rd_index1[4:0] = $rs1;

         $rf_rd_en2 = $rs2_valid;

         $rf_rd_index2[4:0] = $rs2;

         $src1_value[31:0] = $rf_rd_data1;

         $src2_value[31:0] = $rf_rd_data2;


         // ALU

         $result[31:0] = $is_addi ? $src1_value + $imm :
                         $is_add  ? $src1_value + $src2_value :
                                    32'bx;


         // Register File Write

         $rf_wr_en = $rd_valid && $rd != 5'b0;

         $rf_wr_index[4:0] = $rd;

         $rf_wr_data[31:0] = $result;


         // Branch Condition Evaluation

         $taken_br = $is_beq  ? ($src1_value == $src2_value) :
                     $is_bne  ? ($src1_value != $src2_value) :
                     $is_blt  ? (($src1_value < $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
                     $is_bge  ? (($src1_value >= $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
                     $is_bltu ? ($src1_value < $src2_value) :
                     $is_bgeu ? ($src1_value >= $src2_value) :
                                1'b0;

         // Branch Target Calculation

         $br_tgt_pc[31:0] = $pc + $imm;


   // Simulation Completion Conditions

   *passed = *cyc_cnt > 40;

   *failed = 1'b0;


   // Macro Instantiations

   |cpu
      m4+imem(@1)

      m4+rf(@1, @1)

      //m4+dmem(@4)

   m4+cpu_viz(@4)

\SV
   endmodule
```

---

## Key Learning Outcomes

Through this lab, I gained practical knowledge and experience in:

- Understanding the basic architecture of a RISC-V processor.
- Implementing the Program Counter and instruction fetching mechanism.
- Identifying different RISC-V instruction formats.
- Understanding immediate generation and sign extension.
- Extracting instruction fields and decoding instructions.
- Performing register file read and write operations.
- Implementing arithmetic operations using an ALU.
- Understanding conditional branch instructions.
- Calculating branch target addresses and redirecting the PC.
- Writing hardware descriptions using TL-Verilog.
- Simulating and debugging processor functionality using Makerchip.
- Understanding how individual processor blocks interact during instruction execution.

---

## Conclusion

In this lab, I worked on developing a basic RISC-V processor using TL-Verilog in the Makerchip IDE.

The implementation started with the Program Counter and instruction fetch mechanism and gradually progressed through instruction decoding, immediate generation, register file operations, ALU implementation, and branch handling.

The simulation waveforms helped me understand the interaction between different processor components and verify their functionality during program execution.

This exercise provided a strong foundation in processor architecture and RISC-V instruction execution. It also helped me understand the importance of each functional block in building a processor.

---

