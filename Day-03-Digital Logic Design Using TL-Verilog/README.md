
# Day 03 – Digital Logic Design Using TL-Verilog

| **Detail** | **Information** |
|---|---|
| Workshop | RISC-V Based MYTH Workshop |
| Session | Day 03 |
| Topic | Digital Logic Design Using TL-Verilog |
| Instructor | Steve Hoover, Redwood EDA |
| Design Environment | Makerchip IDE |
| Hardware Description Language | Transaction-Level Verilog (TL-Verilog) |

## 1. Introduction

Day 03 of the RISC-V Based MYTH Workshop focused on digital logic design and the use of Transaction-Level Verilog (TL-Verilog) to describe hardware. The exercises progressed from basic Boolean operations to combinational circuits, sequential logic, pipelining, validity-based control, visualization, and hierarchical design.

The practical work was carried out in the online Makerchip IDE. Its editor, compiler, waveform viewer, NAV-TLV diagram, and VIZ tab helped me write designs, check compilation, and observe how signals and transactions behave across clock cycles.

The main objective of the session was to understand how basic logic elements can be combined and organized into larger hardware structures, including datapaths used in processor design.

### Topics Covered
- Fundamental logic gates and Boolean algebra.
- Combinational circuit design.
- Arithmetic circuits and multiplexers.
- Sequential logic and flip-flops.
- Counters and Fibonacci sequence.
- Pipeline stages and retiming.
- High-frequency design using pipelining.
- Validity-based pipeline control.
- Clock gating concepts.
- Visualization using Makerchip.
- Hierarchical design and hardware replication.

## 2. Digital Logic Fundamentals

Digital systems represent information using two binary logic levels: `0` and `1`. Logic gates operate on these values and form the basic building blocks of digital circuits.

### 2.1 Fundamental Logic Gates

The seven commonly used logic gates are AND, OR, NOT, NAND, NOR, XOR, and XNOR.

| **Gate** | **Boolean expression** | **Output behaviour** |
|---|---|---|
| AND | `A & B` | 1 only when both inputs are 1 |
| OR | `A \| B` | 1 when at least one input is 1 |
| NOT | `~A` | Produces the complement of the input |
| NAND | `~(A & B)` | Complement of AND |
| NOR | `~(A \| B)` | Complement of OR |
| XOR | `A ^ B` | 1 when the inputs are different |
| XNOR | `~(A ^ B)` | 1 when the inputs are equal |

### 2.2 Combined Truth Table

| **A** | **B** | **AND** | **OR** | **NAND** | **NOR** | **XOR** | **XNOR** |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

### 2.3 Boolean Operators in TL-Verilog

TL-Verilog uses operators to express Boolean and logical operations on signals.

| **Operation** | **Operator** | **Example** |
|---|---|---|
| Bitwise AND | `&` | `$a & $b` |
| Bitwise OR | `\|` | `$a \| $b` |
| Bitwise NOT | `~` | `~$a` |
| XOR | `^` | `$a ^ $b` |
| XNOR | `~^` | `$a ~^ $b` |
| Logical AND | `&&` | `$a && $b` |
| Logical OR | `\|\|` | `$a \|\| $b` |
| Logical NOT | `!` | `!$a` |
| Equality | `==` | `$a == $b` |
| Conditional selection | `?:` | `$sel ? $a : $b` |

**Bitwise and logical operators:** Bitwise operators work on corresponding bits of vector signals. Logical operators evaluate an expression as a condition and produce a Boolean result.

## 3. Getting Started with Makerchip IDE

Makerchip is an online environment for developing and exploring hardware designs using TL-Verilog. The platform brings several useful facilities together:

- Writing and editing TL-Verilog descriptions.
- Compiling designs and checking the compilation log.
- Running simulations and examining signal waveforms.
- Viewing automatically generated NAV-TLV pipeline diagrams.
- Exploring graphical output through the VIZ tab when a visualization is included.

As an introductory exercise, I opened the provided Pythagoras example and explored the code editor, waveform viewer, diagram, and compilation log. This provided familiarity with the Makerchip workflow used in the later labs.

**Screenshot – Makerchip IDE and introductory example**

<img width="1920" height="1080" alt="Screenshot 2026-12-15 142637" src="https://github.com/user-attachments/assets/974b6973-5b3e-443a-8c28-df9db33a8026" />


## 4. Combinational Logic Design

A combinational circuit produces its output from the values currently present at its inputs. It does not retain previous input values as stored state. Adders, multiplexers, encoders, decoders, and comparators are examples of combinational circuits.

### 4.1 Full Adder

A full adder adds three one-bit inputs: `A`, `B`, and the carry input `Cin`. It produces a sum bit and a carry output.

| **A** | **B** | **Cin** | **Sum** | **Cout** |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

The Boolean equations are:

```verilog
Sum  = A ^ B ^ Cin;
Cout = (A & B) | (B & Cin) | (A & Cin);
```

Connecting multiple full adders in sequence creates a ripple-carry adder. In this arrangement, the carry generated by one bit position is passed to the next position. Four full adders can therefore be connected to form a 4-bit ripple-carry adder.

### 4.2 Multiplexer

A multiplexer (MUX) routes one of several input signals to a single output. The selected input is determined by the select signal.

For a 2:1 MUX:

| **Select (`S`)** | **Output** |
|---:|---|
| 0 | `X2` |
| 1 | `X1` |

Its Boolean expression is:

```verilog
F = (S & X1) | (~S & X2);
```

The equivalent TL-Verilog conditional assignment is:

```verilog
$out = $sel ? $in1 : $in2;
```

When `$sel` is `1`, `$in1` is selected. When `$sel` is `0`, `$in2` is selected. Larger multiplexers can be built by combining smaller MUX circuits.

**Screenshot – Multiplexer implementation**

<img width="1920" height="1080" alt="Screenshot 2026-12-15 152746" src="https://github.com/user-attachments/assets/9e20b9ce-7960-4e31-8802-3ffa50de1d8b" />


### 4.3 Basic Logic Operations in TL-Verilog

The `$` prefix is used to identify TL-Verilog signals. Basic Boolean functions can be described with compact assignments:

```verilog
$out = !$in1;          // NOT
$out = $in1 && $in2;   // Logical AND
$out = $in1 || $in2;   // Logical OR
$out = $in1 ^ $in2;    // XOR
```

These exercises demonstrate how Boolean expressions are translated into TL-Verilog signal assignments.

**Screenshot – Basic logic gate implementation**

<img width="1920" height="1080" alt="Screenshot 2026-12-15 151347" src="https://github.com/user-attachments/assets/883e39e1-24e6-433b-9d44-8ec9fb88c7a5" />


### 4.4 Vector Operations and Addition

A vector is a group of bits handled as one signal. TL-Verilog allows arithmetic operations to be performed directly on vector signals.

```verilog
$out[4:0] = $in1[3:0] + $in2[3:0];
```

Here, `$in1` and `$in2` are 4-bit operands, while `$out` is 5 bits wide. The extra bit preserves a possible carry when two unsigned 4-bit values are added.

| **Signal** | **Width** | **Purpose** |
|---|---:|---|
| `$in1[3:0]` | 4 bits | First operand |
| `$in2[3:0]` | 4 bits | Second operand |
| `$out[4:0]` | 5 bits | Addition result, including carry |

**Screenshot – Vector addition**

<img width="1920" height="1080" alt="Screenshot 2026-12-15 152434" src="https://github.com/user-attachments/assets/89a2d04e-be2d-4794-9f2f-c6d4d983c6b8" />


### 4.5 Combinational Calculator

A calculator exercise brought together four arithmetic functions: addition, subtraction, multiplication, and division. A 2-bit opcode determines which result is sent to the output.

```verilog
|calc
    @1
        $reset = *reset;

        $val1[31:0] = $rand1[3:0];
        $val2[31:0] = $rand2[3:0];
        $op[1:0]    = $rand3[1:0];

        $sum[31:0]  = $val1 + $val2;
        $diff[31:0] = $val1 - $val2;
        $prod[31:0] = $val1 * $val2;

        $qout[31:0] = ($val2 != 0) ?
                       ($val1 / $val2) : 32'hDEAD_BEEF;

        $out[31:0] = ($op[1:0] == 2'b00) ? $sum  :
                     ($op[1:0] == 2'b01) ? $diff :
                     ($op[1:0] == 2'b10) ? $prod :
                                            $qout;
```

The opcode mapping is:

| **Opcode** | **Selected operation** |
|---|---|
| `2'b00` | Addition |
| `2'b01` | Subtraction |
| `2'b10` | Multiplication |
| `2'b11` | Division |

The arithmetic expressions are described in parallel, and the conditional expression selects the result corresponding to the opcode. The division expression checks whether the divisor is zero; if it is, the example assigns `32'hDEAD_BEEF` instead of performing the division.

**Screenshot – Combinational calculator**

<img width="1920" height="1080" alt="Screenshot 2026-12-15 153721" src="https://github.com/user-attachments/assets/e4eff552-f80e-4d66-9f58-93c757bfcf21" />


## 5. Sequential Logic

Unlike combinational circuits, sequential circuits use stored state. Their behaviour depends on current inputs as well as values retained from earlier clock cycles. Flip-flops are common storage elements in sequential designs.

### 5.1 Clock, Flip-Flops, and Reset

- **Clock:** A periodic signal that synchronizes state updates in a digital system.
- **Flip-flop:** A storage element that holds one bit and updates its value at a specified clock edge.
- **Reset:** A control signal used to initialize a circuit to a known state.

### 5.2 Fibonacci Sequence

The Fibonacci example demonstrates how a signal can depend on values from earlier cycles. Each term is calculated from the two preceding terms:

\[
F(n) = F(n-1) + F(n-2)
\]

TL-Verilog description:

```verilog
$num[31:0] = $reset ? 1 : (>>1$num + >>2$num);
```

| **Expression** | **Meaning** |
|---|---|
| `$num[31:0]` | 32-bit pipeline signal |
| `$reset` | Reset condition |
| `>>1$num` | Value from one cycle earlier |
| `>>2$num` | Value from two cycles earlier |
| `?:` | Conditional selection |

When reset is asserted, the signal is initialized to `1`. Otherwise, the new value is calculated by adding the values from the previous two cycles.

**Screenshot – Fibonacci sequence and waveform**

<img width="1920" height="1080" alt="Screenshot 2026-12-15 155037" src="https://github.com/user-attachments/assets/f7a7e653-d490-448f-afe6-c1c1a44bc4bf" />


### 5.3 Counter Circuit

A counter stores a value and increments it on successive clock cycles.

```verilog
$num[31:0] = $reset ? 0 : (>>1$num + 1);
```

- On reset, the counter is set to zero.
- Otherwise, one is added to the value from the previous cycle.
- The updated value becomes the stored value used in the next cycle.

This example illustrates sequential feedback, where the output from an earlier cycle contributes to the next state.

**Screenshot – Counter and waveform**

<img width="1920" height="1080" alt="Screenshot 2026-12-15 214615" src="https://github.com/user-attachments/assets/3577ad90-ce6b-4af7-a832-2fb3d36f698a" />


### 5.4 Sequential Calculator

The combinational calculator was modified so that its first operand comes from the previous cycle's output. This introduces a dependency between successive cycles.

```verilog
$val1[31:0] = >>1$out;
$val2[31:0] = $rand2[3:0];
$op[1:0]    = $rand3[1:0];

$sum[31:0]  = $val1 + $val2;
$diff[31:0] = $val1 - $val2;
$prod[31:0] = $val1 * $val2;

$qout[31:0] = ($val2 != 0) ?
               ($val1 / $val2) : 32'hDEAD_BEEF;
```

The key difference is the use of `>>1$out`: the previous output is fed back as an operand for the current calculation.

**Screenshot – Sequential calculator**

<img width="1920" height="1080" alt="Screenshot 2026-12-15 162759" src="https://github.com/user-attachments/assets/d73dd6ef-ee3f-4a83-bfa9-43c47fa9ee71" />


## 6. Pipelined Logic

Pipelining divides a larger computation into smaller stages. Intermediate results are carried between stages using pipeline registers. Instead of completing the entire computation in one clock cycle, different parts of the operation are handled in separate stages.

### 6.1 Why Pipelining Is Used

Pipelining can:

- Reduce the amount of combinational work performed in each stage.
- Improve the maximum achievable operating frequency.
- Increase throughput once the pipeline is filled.
- Allow multiple transactions to be in progress at the same time.

There are also trade-offs. A pipelined design can have greater latency, and the added registers consume area and clock power. The slowest stage limits the achievable clock frequency.

### 6.2 Pythagoras Pipeline

The Pythagoras calculation is used to demonstrate a multi-stage design:

\[
c = \sqrt{a^2 + b^2}
\]

The calculation is separated into three stages:

| **Stage** | **Operation** |
|---|---|
| Stage 1 | Calculate the squares of `a` and `b` |
| Stage 2 | Add the two squared values |
| Stage 3 | Calculate the square root of the sum |

The first stage generates the squared operands, the second stage adds them, and the third stage produces the final result. The intermediate values move through the pipeline between stages.

Makerchip's RTL view helps inspect the logic and register structure, while the timing abstract view and NAV-TLV diagram help show the stage arrangement and movement of signals.

**Screenshot – Pythagoras pipeline**

<img width="1920" height="1080" alt="Screenshot 2026-12-15 190326" src="https://github.com/user-attachments/assets/067f154b-30f6-43f7-94db-eb3b24f0db32" />


### 6.3 Pipeline Retiming

Retiming changes how operations are distributed across pipeline stages to adjust the timing of a design. TL-Verilog uses the `@` notation to specify a stage.

For example:

```verilog
@1
    $aa_sq[31:0] = $aa * $aa;
```

This places the squaring operation in stage 1. Changing stage assignments and updating dependent expressions allows the designer to redistribute work across the pipeline.

### 6.4 High-Frequency Design and Pipeline Timing

If the complete Pythagoras expression is evaluated in one stage, that stage must perform both squaring operations, addition, and square-root calculation. The combined logic can create a long combinational delay.

Separating these operations into stages reduces the work that must be completed within an individual clock period. Once the pipeline is filled, different input transactions can occupy different stages at the same time.

| **Clock cycle** | **Stage 1** | **Stage 2** | **Stage 3** |
|---:|---|---|---|
| 1 | A | – | – |
| 2 | B | A | – |
| 3 | C | B | A |
| 4 | D | C | B |

This illustrates how pipelining improves throughput. It is important to distinguish throughput from latency: pipelining can allow a new transaction to enter regularly, while an individual result may still take several stages to emerge.

## 7. TL-Verilog Pipeline Signals and Notation

The following notation is used to describe signals, scopes, stages, and dependencies in TL-Verilog.

| **Notation** | **Description** |
|---|---|
| `$signal` | Pipeline signal |
| `\|name` | Pipeline scope |
| `/name` | Hierarchical scope |
| `@n` | Pipeline stage number |
| `?$valid` | Validity-based conditional scope |
| `*reset` | Signal supplied through the SystemVerilog interface |
| `>>1$signal` | Signal value from one cycle earlier |
| `>>2$signal` | Signal value from two cycles earlier |

A pipeline-diagram practice exercise in Makerchip helped reinforce the relationship between stage declarations, signal dependencies, and the generated NAV-TLV representation.

## 8. Combining Counter and Calculator Logic

The counter and calculator exercises were brought together in a pipeline example. This combined exercise demonstrates how sequential state, arithmetic operations, counter behaviour, stage organization, and signal dependencies can be used within one design.

The Makerchip waveform and generated diagram are useful for following how values move through the design over successive clock cycles.

**Screenshot – Combined counter and calculator pipeline**

<img width="1920" height="1080" alt="Screenshot 2026-12-15 192317" src="https://github.com/user-attachments/assets/2a82e66d-9e57-4110-ac03-f3a7e9c01ef5" />


## 9. Two-Cycle Calculator

The calculator was then reorganized into two pipeline stages. The arithmetic operations are performed in the first stage, and the selected result is produced in the second stage.

**Stage 1**
- Obtain the operands and opcode.
- Calculate addition, subtraction, multiplication, and division.
- Generate the validity signal used by the pipeline.

**Stage 2**
- Select the arithmetic result according to the opcode.
- Drive the final output when the transaction is valid and reset is inactive.

A representative TL-Verilog description is:

```verilog
|calc
    @1
        $reset = *reset;

        $val1[31:0] = >>2$out;
        $val2[31:0] = $rand2[3:0];
        $op[1:0]    = $rand3[1:0];

        $sum[31:0]  = $val1 + $val2;
        $diff[31:0] = $val1 - $val2;
        $prod[31:0] = $val1 * $val2;

        $qout[31:0] = ($val2 != 0) ?
                       ($val1 / $val2) : 32'hDEAD_BEEF;

        $valid = $reset ? 0 : (1'b1 + >>1$valid);

    @2
        $cal[31:0] = ($op[1:0] == 2'b00) ? $sum  :
                     ($op[1:0] == 2'b01) ? $diff :
                     ($op[1:0] == 2'b10) ? $prod :
                                            $qout;

        $out = (!$valid || $reset) ? 32'b0 : $cal;
```

The example shows how the arithmetic work and output selection are assigned to separate stages. The validity and reset conditions are used to control whether the output is treated as meaningful.

**Screenshot – Two-cycle calculator**

<img width="1920" height="1080" alt="Screenshot 2026-12-15 192537" src="https://github.com/user-attachments/assets/ec046b94-414e-4e28-b52d-2ce0093116ba" />


## 10. Validity in TL-Verilog

A pipeline can contain cycles in which no meaningful transaction is being processed. A validity signal indicates whether the data associated with a pipeline transaction should be considered meaningful.

TL-Verilog supports a validity-based conditional scope using the following form:

```verilog
?$valid
    @1
        // Logic associated with valid transactions
```

The logic within this scope is associated with valid transactions. This helps express transaction control without treating every pipeline cycle as meaningful data.

### 10.1 Validity and Clock Gating

Clock gating is a low-power technique that reduces unnecessary clock switching in sequential elements. Since the clock network switches regularly, controlling clock delivery when updates are not needed can help reduce dynamic power.

Validity and clock gating have different roles:

- **Validity** indicates whether a pipeline transaction contains meaningful data.
- **Clock gating** controls clock delivery to a register or group of registers.
- A validity signal can contribute to control decisions, but validity alone does not automatically gate the clock. Actual clock gating requires suitable clock-control logic and implementation support.

## 11. Pythagoras Pipeline with Validity

The Pythagoras example was extended with validity-based control. This exercise combines a multi-stage calculation with transaction validity, reset handling, and accumulation of results.

### 11.1 TL-Verilog Version and SystemVerilog Support

A version declaration may be included in the design:

```verilog
\m5_TLV_version 1d: tl-x.org
```

The SystemVerilog section can include the square-root implementation and the supporting Makerchip visualization library:

```verilog
\SV
    `include "sqrt32.v";
    m4_include_lib(https://raw.githubusercontent.com/stevehoover/makerchip_examples/refs/heads/master/pythagoras_viz.tlv)

    m5_makerchip_module
```

The reset input is mapped into a TL-Verilog signal as follows:

```verilog
$reset = *reset;
```

Here, `*reset` refers to the reset signal provided through the SystemVerilog interface, and `$reset` is the corresponding TL-Verilog pipeline signal.

### 11.2 Multi-Stage Calculation

```verilog
\TLV
|calc
    ?$valid
        @1
            $aa_sq[7:0] = $aa[3:0] ** 2;
            $bb_sq[7:0] = $bb[3:0] ** 2;

        @2
            $cc_sq[8:0] = $aa_sq + $bb_sq;

        @3
            $cc[4:0] = sqrt($cc_sq);

        @4
            $tot_dist[63:0] = $reset ? '0 :
                              $valid ? >>1$tot_dist + $cc :
                                       $RETAIN;
```

The calculation is arranged as follows:

| **Stage** | **Operation** |
|---|---|
| `@1` | Square the two input values |
| `@2` | Add the squared values |
| `@3` | Calculate the square root |
| `@4` | Update the accumulated distance |

At the final stage, reset initializes the accumulator to zero. For a valid transaction, the previous accumulated value is added to the newly calculated distance. Otherwise, `$RETAIN` preserves the previous value.

**Screenshot – Pythagoras pipeline with validity**

<img width="1920" height="1080" alt="Screenshot 2026-12-15 201040" src="https://github.com/user-attachments/assets/0695ebbb-08f9-4165-9b8d-32b7b46b2531" />


## 12. Two-Cycle Calculator with Validity

The two-stage calculator was also considered with validity-based control. The validity signal follows the transaction through the pipeline so that the output is considered meaningful only when the corresponding operation has reached the output stage.

This exercise brings together:

- Two-stage arithmetic processing.
- Opcode-based result selection.
- Validity propagation.
- Reset handling.
- Output control.

**Screenshot – Two-cycle calculator with validity**

<img width="1920" height="1080" alt="Screenshot 2026-12-15 201857" src="https://github.com/user-attachments/assets/348ee756-3ff4-4d48-a3b2-2721f3e2e060" />


## 13. Makerchip Visualization – VIZ Tab

Makerchip provides graphical facilities in addition to the source editor, waveform viewer, and NAV-TLV diagram. The VIZ tab can display a custom visualization when the design includes a suitable `\viz_js` block.

### 13.1 The `\viz_js` Block

The `\viz_js` block uses JavaScript-based drawing functionality, including Fabric.js, to represent simulation information graphically.

Some of the main components are:

| **Component** | **Purpose** |
|---|---|
| `box` | Defines the visualization area's dimensions and appearance |
| `init()` | Creates and initializes graphical objects |
| `render()` | Updates the graphical objects as simulation values change |
| `where` | Specifies the visualization's position relative to its parent |

### 13.2 Reading Signal Values

The visualization can read signal values using conversion methods such as:

```javascript
'$out'.asInt()       // Read a signal as an integer
'$valid'.asBool()    // Read a signal as a Boolean
'$out'.asHexStr()    // Read a signal as a hexadecimal string
```

A previous-stage signal can also be referenced, for example:

```javascript
'>>1$out'
```

### 13.3 Enabling and Viewing a Visualization

1. Complete the TL-Verilog design.
2. Compile it and check the compilation log for errors.
3. Add a valid `\viz_js` block at the appropriate scope and indentation.
4. Compile the design again.
5. Open the VIZ tab in Makerchip.
6. Step through the simulation and observe the displayed values.

If Makerchip reports that the model has no visualization, check whether the design contains a valid `\viz_js` block and whether it compiles successfully.

## 14. Hierarchical Design in TL-Verilog

Hierarchical design organizes a larger hardware system into smaller, related sections. It is useful when a design contains repeated operations because the same structure can be described in a reusable scope rather than written separately for every instance.

### 14.1 Scope Notation

| **Notation** | **Meaning** |
|---|---|
| `\|name` | Defines a pipeline scope |
| `/name` | Defines a hierarchical scope |
| `@n` | Identifies a pipeline stage |

### 14.2 Example – Distance Calculation

The distance from the origin can be calculated using:

\[
Distance = \sqrt{x^2 + y^2}
\]

A hierarchical TL-Verilog description can represent the two coordinate calculations as repeated instances:

```verilog
\TLV
    |calc
        /coord[1:0]
           @1
              $sq[9:0] = $value[3:0] ** 2;

           @2
              $cc_sq[10:0] = /coord[0]$sq + /coord[1]$sq;

           @3
              $cc[4:0] = sqrt($cc_sq);
```

### 14.3 Replication and Signal Access

The declaration `/coord[1:0]` represents two hierarchical instances:

```verilog
/coord[0]
/coord[1]
```

Each instance has its own local `$value` and `$sq` signals and performs the same squaring operation. The results can then be accessed from the parent scope using their hierarchical paths:

```verilog
/coord[0]$sq
/coord[1]$sq
```

This approach is conceptually similar to using repeated module instances or a Verilog `generate` construct. It helps reduce repeated code and makes a design easier to extend and maintain.

**Screenshot – Hierarchical design**

<img width="1920" height="1080" alt="Screenshot 2026-12-15 203800" src="https://github.com/user-attachments/assets/c469e87f-779e-403d-807e-dcd430447c7f" />


## 15. Key Concepts Practised

| **Area** | **Concepts covered** |
|---|---|
| Digital logic | Logic gates, Boolean expressions, truth tables |
| Combinational circuits | Full adder, ripple-carry adder, multiplexer |
| Signal operations | Boolean operators, vectors, bit widths |
| Arithmetic design | Addition, subtraction, multiplication, division |
| Sequential circuits | Clock, flip-flops, reset, feedback |
| Sequential examples | Fibonacci sequence and counter |
| Pipelining | Stages, pipeline registers, retiming |
| Performance | Latency, throughput, clock frequency |
| Pipeline control | Validity and transaction handling |
| Power concepts | Clock gating |
| Makerchip tools | Compilation log, waveforms, NAV-TLV, VIZ |
| Design organization | Hierarchical scopes and hardware replication |

## 16. Learning Outcomes

After completing the Day 03 exercises, I was able to:

- Explain the operation of basic logic gates using Boolean expressions and truth tables.
- Describe combinational circuits and implement examples such as a full adder and multiplexer.
- Work with vector signals and understand why signal width matters in arithmetic operations.
- Express arithmetic functions and opcode-based selection in TL-Verilog.
- Understand sequential behaviour through clocked examples, a Fibonacci sequence, and a counter.
- Use previous-cycle signal references to describe dependencies between cycles.
- Divide a computation into pipeline stages and understand the relationship between latency, throughput, and clock frequency.
- Recognize TL-Verilog scope and stage notation.
- Understand validity-based pipeline control and its distinction from clock gating.
- Explore Makerchip's waveform, NAV-TLV, and VIZ facilities.
- Organize repeated logic using hierarchical scopes.

## 17. Conclusion

Day 03 provided practical experience in describing digital hardware with TL-Verilog using the Makerchip IDE. The exercises began with Boolean logic and combinational circuits, then progressed to sequential designs, arithmetic datapaths, and multi-stage pipelines.

The later exercises introduced validity-based transaction control, clock-gating concepts, Makerchip visualization, and hierarchical organization of repeated hardware. Working through these examples helped build an understanding of how individual logic operations can be structured into larger digital systems.

These concepts form a useful foundation for studying processor datapaths, control logic, and pipeline organization in the RISC-V MYTH processor.

## 18. Tools and References

| **Resource** | **Link** |
|---|---|
| Makerchip IDE | [https://makerchip.com/](https://makerchip.com/) |
| Redwood EDA | [https://www.redwoodeda.com/](https://www.redwoodeda.com/) |
| TL-Verilog | [https://www.tl-x.org/](https://www.tl-x.org/) |
| RISC-V International | [https://riscv.org/](https://riscv.org/) |

