# Day 2 – Application Binary Interface (ABI) and Basic Verification Flow

## 1. Introduction

Day 2 focuses on understanding the Application Binary Interface (ABI) in RISC-V architecture and exploring how software interacts with processor registers.

The practical exercises cover memory organization, register conventions, basic integer instructions, assembly programming, C and assembly function calls, and the basic verification workflow.

## Objectives

- Understand the concept of ABI in RISC-V.

- Study memory allocation and little-endian representation.

- Identify the 32 general-purpose registers and their ABI names.

- Understand load, store and arithmetic instructions.

- Develop an assembly program to calculate the sum of N numbers.

- Understand function calling between C and assembly.

- Explore the RISC-V compilation and verification process.

## 2. Application Binary Interface

ABI defines the conventions that allow compiled programs and software components to interact with each other on a particular processor architecture.

It specifies register usage, function calling conventions, data representation and binary-level compatibility.

### API vs ABI

- API defines how software components interact at the source-code level.

- ABI defines how compiled binary components interact at the machine level.

### RISC-V ABI

RISC-V provides 32 general-purpose integer registers. The register width is determined by XLEN.

- RV32: XLEN = 32 bits.

- RV64: XLEN = 64 bits.

Registers can be accessed using their architectural names (x0–x31) or their corresponding ABI names.

## 3. Memory Allocation and Endianness

RISC-V uses byte-addressable memory, where each memory address represents one byte.

In RV64, a double word contains 64 bits and occupies 8 consecutive memory locations.

RISC-V follows little-endian memory representation, in which the least significant byte is stored at the lowest memory address.

**Example:** 0x1122334455667788

The bytes are stored in memory as:

88, 77, 66, 55, 44, 33, 22, 11.

## 4. RISC-V Registers and ABI Names

RISC-V contains 32 general-purpose integer registers, from x0 to x31.

### Register ABI Table

| Register | ABI Name | Purpose |
|---|---|---|
| x0 | zero | Constant zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x3 | gp | Global pointer |
| x4 | tp | Thread pointer |
| x5 | t0 | Temporary |
| x6 | t1 | Temporary |
| x7 | t2 | Temporary |
| x8 | s0 / fp | Saved register / Frame pointer |
| x9 | s1 | Saved register |
| x10 | a0 | Function argument / Return value |
| x11 | a1 | Function argument / Return value |
| x12 | a2 | Function argument |
| x13 | a3 | Function argument |
| x14 | a4 | Function argument |
| x15 | a5 | Function argument |
| x16 | a6 | Function argument |
| x17 | a7 | Function argument |
| x18–x27 | s2–s11 | Saved registers |
| x28 | t3 | Temporary |
| x29 | t4 | Temporary |
| x30 | t5 | Temporary |
| x31 | t6 | Temporary |

## 5. Load, Add and Store Instructions

RISC-V follows a load-store architecture. Data is transferred between memory and registers using load and store instructions.

### Load instruction

ld x8, 16(x23)

Loads a 64-bit value from the memory address calculated using x23 + 16 into x8.

### Add instruction

add x8, x24, x8

Adds the values in x24 and x8 and stores the result in x8.

### Store instruction

sd x8, 8(x23)

Stores the 64-bit contents of x8 at the memory address calculated using x23 + 8.

## 6. RISC-V Instruction Formats

The RV64I base integer instruction set uses 32-bit instructions.

The important formats studied are:

- R-type: Register-based arithmetic and logical operations.

- I-type: Immediate-based operations and load instructions.

- S-type: Store instructions.

The instruction fields include opcode, destination register, source registers, function fields and immediate values.

## 7. Lab 1-Sum of N Integers Using C and RISC-V Assembly

### 7.1 Objective

To implement a program that calculates the sum of integers from 1 to N  using a C program and an external RISC-V assembly function.

### 7.2 C Program – 1to9_custom.c

```bash
#include <stdio.h>

extern int load(int x, int y);

int main()
{
    int result = 0;
    int count = 9;

    result = load(0, count + 1);

    printf("Sum of numbers from 1 to %d is %d\n",
           count, result);

    return 0;
}
```
### Working of the Program:

- The stdio.h header file provides the standard input/output functionality required for displaying the result.

- The load() function is declared using extern, indicating that its implementation is available in a separate assembly source file.

- A variable named count is assigned the value 9, representing the upper limit of the calculation.

- The assembly function is invoked with 0 and count + 1 as its input parameters.

- The value returned by the assembly routine is stored in result.

- Finally, printf() displays the calculated sum on the terminal.

### Screenshot – C Program

<img width="1920" height="1080" alt="Screenshot 2026-12-14 152906" src="https://github.com/user-attachments/assets/9392b3c3-12bf-4b8a-8554-be164b3d0120" />

### 7.3 RISC-V Assembly Program – load.S

This assembly routine performs the summation of consecutive integer values using RISC-V instructions. It receives the input parameters through argument registers, executes the addition in a loop and sends the final sum back to the calling C program.

**Assembly Code:**

```bash

.section .text
.global load
.type load, @function

load:
    add  a4, a0, zero
    add  a2, a0, a1
    add  a3, a0, zero

loop:
    add  a4, a3, a4
    addi a3, a3, 1
    blt  a3, a2, loop

    add  a0, a4, zero
    ret
```

### Instruction Description

| Instruction | Function |
|-------------|----------|
| `add` | Performs addition between two register operands and stores the result in the destination register. |
| `addi` | Adds a constant immediate value to a register. |
| `blt` | Transfers control to the specified label when the first register value is smaller than the second. |
| `ret` | Ends the current function and transfers execution back to the caller. |
| `zero` | Refers to the `x0` register, which always contains zero. |
| `a0`, `a1` | ABI argument registers used to pass input values to the function. |


### Working Principle:

- The initial values are copied into temporary registers for the calculation.

- The upper limit is obtained by adding the two input arguments.

- A loop repeatedly adds the current counter value to the accumulated sum.

- The counter is incremented using addi.

- The blt instruction checks the loop condition and repeats the operation when the condition is satisfied.

- After the loop finishes, the final sum is copied into a0.

- The ret instruction returns control to the C program.

### Screenshot – Assembly Program

<img width="1920" height="1080" alt="Screenshot 2026-12-14 180230" src="https://github.com/user-attachments/assets/dc6b7486-bd72-42d1-865d-586a35864b20" />

## 8. Compilation Using RISC-V GCC

The RISC-V GCC cross-compiler is used to compile the C and assembly programs into an executable ELF file.

### 8.1 Compilation Command

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o 1to9_custom.elf 1to9_custom.c load.S
```

### 8.2 Execution Using Spike Simulator

```bash
spike pk 1to9_custom.elf
```

### 8.3 Expected Output

```bash
Sum of numbers from 1 to 9 is 45
```

### Screenshot – Compilation and Execution 

<img width="1920" height="1080" alt="Screenshot 2026-12-14 180020" src="https://github.com/user-attachments/assets/10e1dad6-caf2-4c61-8165-760c82ca591f" />

## 9. Object File Analysis and RISC-V Disassembly

Once the C and assembly source files are compiled, an ELF executable is generated. The GNU Objdump utility can be used to examine the machine-level instructions stored in this executable.

### 9.1 Generating the Disassembly Output

The following command displays the assembly instructions contained in the ELF file:

```bash
riscv64-unknown-elf-objdump -d 1to9_custom.elf | less
```

The `objdump -d` option displays the disassembled code, while `less` allows the output to be viewed page by page in the terminal.

### 9.2 Analysing the Disassembled Code

Disassembly is the process of converting machine-code instructions into readable assembly language. It helps in examining how a program written in C is represented at the processor instruction level.

The disassembly output provides details about:

- **Instruction Addresses:** Memory locations associated with individual instructions.
- **Machine Code:** Encoded binary instructions represented in hexadecimal format.
- **Assembly Operations:** Human-readable RISC-V instructions.
- **Register Utilization:** Registers involved in different operations.
- **Function Control:** Instructions used for function calls and returns.
- **Program Execution:** Branching, arithmetic and other operations performed by the processor.

### Screenshot - RISC-V ELF Disassembly Output

<img width="1920" height="1080" alt="Screenshot 2026-12-14 180655" src="https://github.com/user-attachments/assets/fa464b9b-20a6-4578-a20b-4a014bf1e1da" />

## 10. RISC-V Workshop Files and Directory Structure

The RISC-V workshop collateral folder provides the resources needed for the lab exercises. It includes Verilog source code, C programs, assembly routines, simulation testbenches, execution scripts and linker configuration files.

### 10.1 Accessing the Workshop Directory

Use the following commands to navigate to the workshop folder and view its contents:

```bash
cd ~/riscv_workshop_collaterals
ls -ltr
```

The `ls -ltr` command lists the directory contents in chronological order, with the most recently modified files appearing at the bottom.

### 10.2 Inspecting the Labs Folder

Navigate to the `labs` subdirectory to examine the files provided for the practical exercises.

```bash
cd labs
ls -ltr
```

The directory includes several files, each serving a specific purpose in the RISC-V development and simulation process.

| File Name | Purpose |
|---|---|
| `testbench.v` | Provides the test environment for verifying the processor design. |
| `syscalls.c` | Contains system-call support functions. |
| `start.S` | Defines the initial startup instructions for program execution. |
| `rv32im.sh` | Shell script used for the RV32IM execution workflow. |
| `riscv.ld` | Specifies the memory layout and linking configuration. |
| `picorv32.v` | Contains the Verilog implementation of the PicoRV32 processor. |
| `hello.c` | Sample C program used for testing. |
| `1to9_custom.c` | C source file for the custom summation exercise. |
| `load.S` | Assembly routine that performs the summation operation. |

### Screenshot - RISC-V Workshop Collateral Directory Structure

<img width="1920" height="1080" alt="Screenshot 2026-12-14 183120" src="https://github.com/user-attachments/assets/f51717ab-8b53-44e4-afa3-8809b4723faf" />

## 11. RISC-V Build and Execution Script

The `rv32im.sh` file automates the process of building and running the RISC-V program. It contains the compiler, linker, file-conversion and simulation commands required to generate and execute the firmware.

### 11.1 Build Process

The script carries out the following steps:

1. **C Compilation:** Converts `1to9_custom.c` into an object file.
2. **Assembly Compilation:** Generates an object file from `load.S`.
3. **System Call Compilation:** Compiles `syscalls.c` to provide the required system-call support.
4. **Linking:** Combines the generated object files using the `riscv.ld` linker script.
5. **ELF Generation:** Produces the executable firmware file named `firmware.elf`.
6. **Firmware Conversion:** Converts the ELF executable into Verilog-compatible hexadecimal data.
7. **Simulation Setup:** Compiles the testbench and PicoRV32 processor source files to create the simulation executable.
8. **Simulation Execution:** Runs the generated simulation executable to test the firmware.

### 11.2 Commands Used in the Execution Script

The following commands represent the compilation, linking and simulation sequence used in the script.

**Step 1 – Compile the C source file**

```bash
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o 1to9_custom.o 1to9_custom.c
```

**Step 2 – Compile the assembly source file**

```bash
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o load.o load.S
```

**Step 3 – Compile the system-call source file**

```bash
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o syscalls.o syscalls.c
```

**Step 4 – Link the object files and generate the ELF executable**

```bash
riscv64-unknown-elf-gcc -mabi=ilp32 -march=rv32im -Wl,--gc-sections -o firmware.elf 1to9_custom.o load.o syscalls.o -T riscv.ld -lstdc++
```

**Step 5 – Convert the ELF file into Verilog format**

```bash
riscv64-unknown-elf-objcopy -O verilog firmware.elf firmware.tmp
```

**Step 6 – Convert the firmware data into 32-bit hexadecimal format**

```bash
python3 hex8tohex32.py firmware.hex > firmware32.hex
```

**Step 7 – Compile the Verilog testbench and processor**

```bash
iverilog -o testbench.vvp testbench.v picorv32.v
```

**Step 8 – Start the simulation**

```bash
vvp -N testbench.vvp
```

### 11.3 Script Execution Overview

The complete workflow connects software compilation with processor-level simulation. The C and assembly programs are compiled into object files, linked to generate an ELF executable, converted into firmware data and finally loaded into the PicoRV32 simulation environment.

### Screenshot – RISC-V Script

<img width="1920" height="1080" alt="Screenshot 2026-12-14 183227" src="https://github.com/user-attachments/assets/bcdf1df8-fc7f-4990-8210-721490aefcb0" />

## 12. Testing the Program with Different Input Values

To verify the assembly function, the C program was updated with a different input value. This experiment demonstrates how changing the input affects the summation result.

### 12.1 Updated C Program

The value of the `count` variable was modified from 9 to 3. The updated program passes the new input to the assembly function through its arguments.

**Source Code:**

```c
#include <stdio.h>

extern int load(int x, int y);

int main()
{
    int result = 0;
    int count = 3;

    result = load(0, count + 1);

    printf("Sum of numbers from 1 to %d is %d\n",
           count, result);

    return 0;
}
```

### 12.2 Building and Executing the Program

Before running the execution script, executable permission is assigned using the following command:

```bash
chmod 777 rv32im.sh
```

Run the script to compile the updated source files and perform the simulation:

```bash
./rv32im.sh
```

### 12.3 Simulation Output

The program produces the following result:

```text
Sum of numbers from 1 to 3 is 6
TRAP
```

**Result Analysis:**

For the input value 3, the assembly routine adds the integers 1, 2 and 3.

The calculated result is:

\[
1+2+3=6
\]

The output confirms that the modified C program successfully receives the summation result from the assembly function. The `TRAP` message is also displayed after the result during simulation.

### Screenshot – Modified Program Execution

<img width="1920" height="1080" alt="Screenshot 2026-12-14 193729" src="https://github.com/user-attachments/assets/9f3e71e1-622f-47a0-a0f8-9d49d89f965c" />

## 13. Generating and Examining the Firmware Image

After the compilation and linking stages, the resulting ELF executable is converted into a firmware image. This image contains the encoded program instructions that are used by the processor during simulation.

### 13.1 Generated Firmware Files

The build process produces the following important output files:

| File Name | Purpose |
|---|---|
| `firmware.elf` | Executable file containing the compiled program and related information. |
| `firmware.hex` | Hexadecimal representation of the firmware instructions. |
| `firmware32.hex` | Firmware data arranged in a 32-bit hexadecimal format. |
| `testbench.vvp` | Compiled simulation file generated from the Verilog testbench and processor design. |

### 13.2 Viewing the Firmware Contents

The generated hexadecimal firmware file can be opened using the Vim text editor.

```bash
vim firmware.hex
```

The file displays the hexadecimal values corresponding to the compiled machine instructions. These values represent the program code that is prepared for loading into the processor simulation environment.

### Screenshot – Firmware Hexadecimal Output 

<img width="1920" height="1080" alt="Screenshot 2026-12-14 194030" src="https://github.com/user-attachments/assets/5e299bb2-73dd-4b4a-bc26-b626518a827a" />

<img width="1920" height="1080" alt="Screenshot 2026-12-14 194312" src="https://github.com/user-attachments/assets/f888b873-d9e0-49d1-b13e-8bddd935ae3b" />

## 14. Verilog Testbench and PicoRV32 Simulation

The Verilog testbench provides an environment to simulate and observe the operation of the PicoRV32 processor. It connects the processor module with the necessary signals and supports testing of the generated firmware.

### 14.1 Testbench Implementation – `testbench.v`

The `testbench.v` file acts as the top-level simulation module. It creates an instance of the PicoRV32 processor and establishes the required connections for clock, reset and memory-related signals.

These connections allow the processor to execute the loaded firmware within the simulation environment.

### Screenshot – Verilog Testbench

<img width="1920" height="1080" alt="Screenshot 2026-12-14 194616" src="https://github.com/user-attachments/assets/c20219ef-4692-4417-a5be-20f704029b1c" />

## 15. Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Ubuntu Linux | Development environment |
| RISC-V GCC | Cross-compilation |
| GNU Assembler | Assembly compilation |
| GNU Objdump | Disassembly analysis |
| Spike Simulator | RISC-V instruction simulation |
| Proxy Kernel | Application execution environment |
| Icarus Verilog | Verilog compilation |
| VVP | Simulation execution |
| PicoRV32 | RISC-V processor core |
| C Programming | Application development |
| RISC-V Assembly | Low-level programming |

## 16. Key Learning Outcomes

Through the Day 2 activities, I gained practical knowledge of the RISC-V Application Binary Interface (ABI) and the interaction between C programs and assembly routines.

The major learning outcomes are:

- Understood the role of ABI in defining register usage, function calling conventions and communication between software components.
- Learned the organization of RISC-V general-purpose registers and their corresponding ABI names.
- Understood byte-addressable memory and little-endian data representation.
- Gained knowledge of RISC-V load, store and arithmetic instructions, along with R-type, I-type and S-type instruction formats.
- Developed an understanding of how C programs interact with assembly functions through argument and return-value registers.
- Practiced implementing a summation operation using RISC-V assembly instructions and loop-based execution.
- Learned to compile C and assembly source files using the RISC-V GCC cross-compiler.
- Explored ELF generation, disassembly using GNU Objdump and firmware conversion into hexadecimal format.
- Understood the basic build and simulation workflow using Icarus Verilog, VVP and the PicoRV32 processor.
- Verified the program with different input values and observed the corresponding simulation output.

## 17. Conclusion

Day 2 provided a practical introduction to the RISC-V Application Binary Interface and the software execution flow of a RISC-V processor. The exercises helped me understand how C programs communicate with assembly routines through ABI-defined registers and calling conventions.

By implementing a summation program, compiling the source files, examining the generated ELF and firmware files, and exploring the PicoRV32 simulation environment, I gained exposure to different stages of the RISC-V development and verification process.

Overall, this session strengthened my understanding of RISC-V architecture, low-level programming, cross-compilation and processor simulation. It also provided a foundation for exploring more advanced topics in computer architecture and hardware-software integration.




