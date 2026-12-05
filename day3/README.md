# Day 03 – Digital Logic Design Using TL-Verilog

**Workshop:** RISC-V Based MYTH Workshop  
**Instructor:** Steve Hoover – Founder, Redwood EDA  
**Platform:** Makerchip IDE  
**HDL:** Transaction-Level Verilog (TL-Verilog)

---

## 1. Overview

Day 3 focuses on the fundamentals of digital logic design and the implementation of combinational, sequential and pipelined circuits using Transaction-Level Verilog (TL-Verilog).

The objective is to understand how individual logic gates can be combined to construct complex digital systems and how these concepts form the foundation of processor architecture.

In this session, I explored the Makerchip online IDE, where hardware designs can be written, compiled, simulated and analyzed using waveforms and automatically generated pipeline diagrams.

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

Digital circuits operate using binary values, represented by logic 0 and logic 1.

Logic gates are the basic building blocks used to construct digital circuits.

### 2.1 Logic Gates

The seven fundamental logic gates are:

1. AND Gate
2. OR Gate
3. NOT Gate
4. NAND Gate
5. NOR Gate
6. XOR Gate
7. XNOR Gate

### Boolean Expressions

| Gate | Boolean Expression | Function |
|---|---|---|
| AND | Y = A · B | Output is 1 when both inputs are 1 |
| OR | Y = A + B | Output is 1 when at least one input is 1 |
| NOT | Y = A' | Produces the complement of input |
| NAND | Y = (A · B)' | Complement of AND |
| NOR | Y = (A + B)' | Complement of OR |
| XOR | Y = A ⊕ B | Output is 1 when inputs are different |
| XNOR | Y = (A ⊕ B)' | Output is 1 when inputs are equal |

### 2.2 Boolean Operators and Verilog Notation

Boolean expressions can be represented in hardware description languages using different operators.

| Operation | Verilog Operator | Example |
|---|---|---|
| Bitwise AND | `&` | `A & B` |
| Bitwise OR | `|` | `A | B` |
| Bitwise NOT | `~` | `~A` |
| XOR | `^` | `A ^ B` |
| XNOR | `~^` | `A ~^ B` |
| Logical AND | `&&` | `A && B` |
| Logical OR | `||` | `A || B` |
| Logical NOT | `!` | `!A` |
| Equality | `==` | `A == B` |
| Conditional Selection | `?:` | `S ? A : B` |

**Bitwise vs Logical Operations**

- Bitwise operators perform operations on corresponding bits of vectors.
- Logical operators evaluate expressions as Boolean conditions and return a single Boolean result.

**Screenshot – Logic Gates and Truth Tables**

<img width="3000" height="2000" alt="image" src="https://github.com/user-attachments/assets/a86a4b8a-e613-4692-bfeb-c9775450d0ab" />


## 3. Combinational Circuit Design

A combinational circuit is a digital circuit in which the output depends only on the current input values.

It does not store previous values and does not require a clock for its logical operation.

Examples include:

- Adders
- Multiplexers
- Encoders
- Decoders
- Comparators

### 3.1 Full Adder

A full adder is a combinational arithmetic circuit that adds three one-bit inputs.

**Inputs:**
- A – First operand.
- B – Second operand.
- Cin – Carry input.

**Outputs:**
- Sum – Result bit.
- Cout – Carry output.

### Full Adder Truth Table

| A | B | Cin | Sum | Cout |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

### Boolean Equations

```text
Sum  = A ^ B ^ Cin

Cout = (A & B) | (B & Cin) | (A & Cin)
```

Multiple full adders can be connected to construct a multi-bit ripple-carry adder.

For example, four cascaded full adders form a 4-bit ripple-carry adder.

**Screenshot – Full Adder Implementation**

![Full Adder](images/03_full_adder.png)

### 3.2 Multiplexer (MUX)

A multiplexer is a combinational circuit that selects one input from multiple input signals based on a select signal.

For a 2:1 multiplexer:

- Inputs: X1 and X2.
- Select: S.
- Output: F.

### Truth Table

| S | Output |
|---|---|
| 0 | X2 |
| 1 | X1 |

### Boolean Expression

```text
F = (S & X1) | (~S & X2)
```

### TL-Verilog Implementation

```verilog
$out = $sel ? $in1 : $in2;
```

**Working:**

- When `$sel = 1`, the output receives `$in1`.
- When `$sel = 0`, the output receives `$in2`.

Larger multiplexers can be constructed by combining smaller multiplexers.

**Screenshot – Multiplexer Implementation**

<img width="959" height="475" alt="day3commux" src="https://github.com/user-attachments/assets/8a2a350a-daee-4ce9-aa27-99fdaf450612" />


### 3.3 Basic Logic Operations in TL-Verilog

TL-Verilog simplifies signal declaration and connectivity compared with conventional RTL coding.

Signals are represented using the `$` prefix.

**Implementation:**

```verilog
$out = !$in1;         
$out = $in1 && $in2;  
$out = $in1 || $in2;  
$out = $in1 ^ $in2;   
```

These expressions demonstrate the implementation of NOT, AND, OR and XOR operations.

<img width="959" height="539" alt="day3combinationalgates" src="https://github.com/user-attachments/assets/a93d03a6-290a-402f-9d73-19e660b42111" />


### 3.4 Vector Operations

A vector is a collection of multiple bits treated as a single signal.

TL-Verilog supports arithmetic and logical operations directly on vector signals.

**Implementation:**

```verilog
$out[4:0] = $in1[3:0] + $in2[3:0];
```

| Signal | Width | Description |
|---|---|---|
| `$in1[3:0]` | 4 bits | First operand |
| `$in2[3:0]` | 4 bits | Second operand |
| `$out[4:0]` | 5 bits | Addition result |

A 5-bit output is used to accommodate a possible carry generated while adding two 4-bit unsigned operands.

**Output**

<img width="959" height="494" alt="day3combinationaladdition" src="https://github.com/user-attachments/assets/9cc6c457-e1d4-40f8-9895-c266874e93f7" />


### 3.5 Combinational Calculator

A combinational calculator was implemented to perform four arithmetic operations:

1. Addition
2. Subtraction
3. Multiplication
4. Division

The operation is selected using a 2-bit opcode.

**TL-Verilog Implementation:**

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

### Opcode Mapping

| Opcode | Operation |
|---|---|
| `2'b00` | Addition |
| `2'b01` | Subtraction |
| `2'b10` | Multiplication |
| `2'b11` | Division |

The arithmetic results are computed in parallel, and the opcode-controlled conditional expression selects the required result.

The division operation includes a zero-divisor check. If the divisor is zero, the output is assigned `32'hDEAD_BEEF`.

**Screenshot – Combinational Calculator**


## 4. Makerchip IDE – Initial Setup

Makerchip is an online hardware design and simulation platform used throughout the workshop.

It provides an integrated environment for:

- Writing TL-Verilog code.
- Compiling hardware designs.
- Running simulations.
- Analyzing waveforms.
- Viewing automatically generated pipeline diagrams.

The initial exercise involved opening Makerchip IDE, executing the provided Pythagoras example and exploring the editor, waveform viewer, diagram and compilation log.

**Screenshot – Makerchip IDE**

![Makerchip IDE](images/01_makerchip_ide.png)

## 5. Sequential Logic

Sequential circuits differ from combinational circuits because their outputs depend on both current inputs and previously stored values.

They use storage elements such as flip-flops to retain information between clock cycles.

### 5.1 Clock and Flip-Flops

A flip-flop stores one bit of information and updates its state at a specified clock edge.

The clock synchronizes the operations performed by different parts of the circuit.

**Reset Operation:**

A reset signal initializes the circuit to a known state.

Without proper initialization, storage elements may begin with unknown or uninitialized values.

### 5.2 Fibonacci Sequence

The Fibonacci sequence is used to demonstrate sequential data dependencies.

Each new Fibonacci number is generated by adding the two preceding numbers.

**Mathematical Expression:**

```text
F(n) = F(n-1) + F(n-2)
```

**TL-Verilog Implementation:**

```verilog
$num[31:0] = $reset ? 1 : (>>1$num + >>2$num);
```

### Explanation

| Expression | Description |
|---|---|
| `$num[31:0]` | 32-bit pipeline signal |
| `$reset` | Reset condition |
| `>>1$num` | Value from one cycle earlier |
| `>>2$num` | Value from two cycles earlier |
| `?:` | Conditional selection operator |

When reset is asserted, the signal is initialized to 1.

Otherwise, the current value is generated by adding the values from the previous two cycles.

**Screenshot – Fibonacci Implementation and Waveform**

![Fibonacci](images/06_fibonacci.png)

### 5.3 Counter Circuit

A counter is a basic sequential circuit that increments its stored value on successive clock cycles.

**TL-Verilog Implementation:**

```verilog
$num[31:0] = $reset ? 0 : (>>1$num + 1);
```

**Working:**

1. When reset is asserted, the counter is initialized to zero.
2. Otherwise, the previous cycle's value is incremented by one.
3. The updated value is retained for the next cycle.

This example demonstrates feedback through sequential state.

**Screenshot – Counter Waveform**

![Counter](images/07_counter.png)

### 5.4 Sequential Calculator

The combinational calculator was modified to introduce sequential behavior.

The first operand is obtained from the previous cycle's output.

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

This modification introduces feedback from the previous output, making the calculator sequential.

## 6. Pipelined Logic

### 6.1 Introduction to Pipelining

Pipelining is a technique in which a complex operation is divided into multiple smaller stages.

Instead of performing all operations within a single clock cycle, intermediate results are captured between stages using pipeline registers.

### Benefits of Pipelining

- Improves operating frequency potential.
- Increases transaction throughput.
- Improves hardware utilization.
- Reduces combinational delay per pipeline stage.

### 6.2 Pythagoras Pipeline

The Pythagoras theorem is used to demonstrate the implementation of a multi-stage pipeline.

**Mathematical Expression:**

```text
c = sqrt(a² + b²)
```

The calculation is divided into three stages.

| Pipeline Stage | Operation |
|---|---|
| Stage 1 | Calculate a² and b² |
| Stage 2 | Add the squared values |
| Stage 3 | Calculate the square root |

**Pipeline Operation:**

1. Stage 1 computes the squares of both inputs.
2. Stage 2 adds the intermediate results.
3. Stage 3 calculates the final square root.

The intermediate results are transferred between stages using pipeline registers.

**RTL View and Timing Abstract View:**

- RTL View represents the logic and register structure.
- Timing Abstract View represents the pipeline stages and movement of signals through them.

**Screenshot – Pythagoras Pipeline**

![Pythagoras Pipeline](images/08_pythagoras_pipeline.png)

### 6.3 Pipeline Retiming

Pipeline retiming involves changing the placement of operations and registers across pipeline stages to modify the timing distribution of a design.

In TL-Verilog, stage assignments are represented using `@` notation.

**Example:**

```verilog
@1
   $aa_sq[31:0] = $aa * $aa;
```

The square operation is assigned to stage 1.

Changing stage assignments allows operations to be redistributed across different stages.

### 6.4 High-Frequency Design Using Pipelining

Consider the complete Pythagoras calculation:

```text
c = sqrt(a² + b²)
```

If all operations are performed in a single clock cycle, the circuit must complete:

1. Squaring the first input.
2. Squaring the second input.
3. Adding the squared values.
4. Computing the square root.

The total combinational delay can become large.

By dividing the calculation into separate stages, the clock period is determined by the delay of the slowest pipeline stage rather than the combined delay of all operations.

### Pipeline Execution Example

| Clock Cycle | Stage 1 | Stage 2 | Stage 3 |
|---|---|---|---|
| 1 | A | – | – |
| 2 | B | A | – |
| 3 | C | B | A |
| 4 | D | C | B |

Here, transaction A progresses through the pipeline while subsequent transactions enter earlier stages.

This overlapping execution increases throughput.

**Important Design Considerations:**

- Pipelining can increase maximum operating frequency.
- Throughput improves after the pipeline is filled.
- Latency may increase because the result passes through multiple stages.
- Additional pipeline registers introduce area and clock-power overhead.
- The slowest stage determines the achievable clock period.

**Screenshot – Pipeline Timing Diagram**

![Pipeline Timing](images/09_pipeline_timing.png)

## 7. Pipeline Signals and Identifiers

TL-Verilog uses specific symbols and naming conventions to represent pipeline signals, scopes and stage relationships.

| Notation | Description |
|---|---|
| `$signal` | Pipeline signal |
| `|name` | Pipeline scope |
| `/name` | Hierarchical scope |
| `@n` | Pipeline stage |
| `?$valid` | Validity-based conditional scope |
| `*reset` | SystemVerilog interface signal |
| `>>1$signal` | Signal value from one cycle earlier |
| `>>2$signal` | Signal value from two cycles earlier |

### Pipeline Practice

A pipeline diagram was reproduced using the Makerchip environment.

The exercise involved identifying the pipeline structure and observing how signals are represented across different stages.

The reproduced diagram showed four unassigned values and six pipeline stages.

This exercise helped reinforce the relationship between pipeline stage declarations and the automatically generated NAV-TLV diagram.

## 8. Integrating Counter and Calculator Pipeline

The earlier counter and calculator examples were extended into a combined pipeline exercise.

This implementation brings together:

- Sequential state.
- Arithmetic operations.
- Pipeline stages.
- Counter logic.
- Signal dependencies.
- Waveform analysis.

The objective was to understand how multiple logic operations can be organized within a pipelined design.

The Makerchip waveform and diagram provide visibility into the movement of values across clock cycles.

## 9. Two-Cycle Calculator

For high-frequency designs, it may be beneficial to distribute calculator operations across multiple stages.

In this exercise, the calculator is divided into two stages.

### Stage 1

- Obtain the operands.
- Perform addition.
- Perform subtraction.
- Perform multiplication.
- Perform division.

### Stage 2

- Select the required arithmetic result based on the opcode.
- Generate the final output.

**TL-Verilog Implementation:**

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

The arithmetic operations are described in stage 1, while result selection and output generation are described in stage 2.

**Screenshot – Two-Cycle Calculator**

![Two Cycle Calculator](images/10_two_cycle_calculator.png)

## 10. Validity in TL-Verilog

Validity is an important concept in transaction-level hardware design.

It indicates whether a particular pipeline transaction contains meaningful data.

Unlike conventional RTL, TL-Verilog provides a dedicated validity-based conditional scope.

### Syntax

```verilog
?$valid
   @1
      // Logic for valid transactions
```

When `$valid` is asserted, the logic inside the scope is considered active for a valid transaction.

When validity is deasserted, the associated pipeline data can be treated as don't-care values, subject to the design's validity and dependency rules.

### Advantages of Validity

- Identifies meaningful transactions.
- Simplifies pipeline control.
- Improves design readability.
- Helps avoid treating invalid data as meaningful results.
- Supports optimization by identifying unnecessary computations.

**Screenshot – Validity-Based Pipeline**

![Validity](images/11_validity_pipeline.png)

### 10.1 Validity and Clock Gating

Clock gating is a low-power design technique used to reduce unnecessary clock switching activity.

Clock transitions contribute to dynamic power consumption because of switching activity in the clock network.

If a register does not need to update, unnecessary clock transitions can be avoided through appropriate clock-gating logic.

**Important Difference:**

- Validity identifies whether a transaction contains meaningful data.
- Clock gating controls whether the clock is delivered to a sequential element or group of elements.

Validity does not automatically imply that the clock is gated. Actual clock gating requires suitable clock-control structures and implementation support.

## 11. Pythagoras Pipeline with Validity

The Pythagoras pipeline was extended by introducing a validity condition.

This exercise combines pipeline stages, reset handling, validity and accumulation of results.

### 11.1 SystemVerilog and TL-Verilog Sections

**TL-Verilog version declaration:**

```verilog
\m5_TLV_version 1d: tl-x.org
```

**SystemVerilog section:**

```verilog
\SV
   `include "sqrt32.v";
   m4_include_lib(https://raw.githubusercontent.com/stevehoover/makerchip_examples/refs/heads/master/pythagoras_viz.tlv)

   m5_makerchip_module
```

- `sqrt32.v` provides the square-root implementation.
- `m4_include_lib` includes the external Pythagoras visualization and logging library.
- `m5_makerchip_module` provides Makerchip module infrastructure.

### 11.2 Reset Signal Mapping

```verilog
$reset = *reset;
```

Here:

- `$reset` is a TL-Verilog pipeline signal.
- `*reset` refers to the reset signal provided through the SystemVerilog interface.

### 11.3 Pythagoras Pipeline Implementation

```verilog
|calc
   ?$valid
      @1
         $aa_sq[7:0] = $aa[3:0] ** 2;
         $bb_sq[7:0] = $bb[3:0] ** 2;

      @2
         $cc_sq[8:0] = $aa_sq + $bb_sq;

      @3
         $cc[4:0] = sqrt($cc_sq);
```

### Pipeline Stages

| Stage | Operation |
|---|---|
| `@1` | Calculate the squares of two inputs |
| `@2` | Add the squared values |
| `@3` | Calculate the square root |

The validity scope ensures that the calculation is associated with valid transactions.

### 11.4 Accumulating the Result

```verilog
@4
   $tot_dist[63:0] = $reset ? '0 :
                     $valid ? >>1$tot_dist + $cc :
                              $RETAIN;
```

The final stage maintains an accumulated distance.

- During reset, the accumulator is initialized to zero.
- For a valid transaction, the previous accumulated value is added to the new distance.
- Otherwise, `$RETAIN` preserves the previous state.

**Screenshot – Pythagoras Pipeline with Validity**

![Pythagoras Validity](images/12_pythagoras_validity.png)

## 12. Two-Cycle Calculator with Validity

The two-cycle calculator was further extended using validity-based pipeline control.

The objective is to ensure that the output is treated as meaningful only when the corresponding transaction has progressed through the pipeline.

This exercise demonstrates the combination of:

- Two-stage calculator architecture.
- Arithmetic result generation.
- Opcode-based result selection.
- Validity propagation.
- Reset handling.
- Pipeline output control.

The validity signal provides a way to distinguish valid transactions from inactive pipeline cycles.

## 13. Makerchip Visualization – VIZ Tab

Makerchip provides multiple views for understanding a hardware design.

The NAV-TLV diagram is generated automatically based on pipeline scopes, stage assignments and signal dependencies.

The VIZ tab provides a separate graphical visualization of the design.

Unlike the NAV-TLV diagram, the VIZ tab requires visualization code to be included in the source.

### 13.1 The `\viz_js` Block

`\viz_js` is a JavaScript-based visualization block that uses the Fabric.js drawing library.

It allows the designer to create graphical representations of the hardware simulation.

### 13.2 Components of a Visualization Block

| Component | Purpose |
|---|---|
| `box` | Defines the visualization area and appearance |
| `init()` | Initializes graphical objects |
| `render()` | Updates graphical objects during simulation |
| `where` | Defines the position of the visualization relative to its parent |

### 13.3 Accessing Signal Values

The visualization block provides methods to read simulation signals.

```javascript
'$out'.asInt()       // Read signal as an integer
'$valid'.asBool()    // Read signal as a Boolean
'$out'.asHexStr()    // Read signal as hexadecimal
```

Signals from previous stages can also be accessed using stage references.

```javascript
'>>1$out'
```

### 13.4 Steps to Enable Visualization

1. Complete the TL-Verilog implementation.
2. Compile the design and verify that the log does not contain errors.
3. Add the `\viz_js` block at the appropriate scope and indentation.
4. Compile the design again.
5. Open the VIZ tab.
6. Step through the simulation and observe the changing signal values.

**Common Issue:** If the VIZ tab displays "This model has no visualization", check whether the design contains a valid `\viz_js` block.

**Screenshot – Makerchip VIZ Tab**

![Makerchip Visualization](images/13_makerchip_viz.png)

## 14. Hierarchical Design in TL-Verilog

Hierarchy is used to organize a complex hardware design into smaller, logically related sections.

It allows repeated hardware structures to be represented efficiently without duplicating the same implementation.

In TL-Verilog, hierarchical scopes are represented using the `/` prefix, while pipeline scopes and timing stages are represented using `|` and `@` respectively.

### 14.1 Scope Types

| Notation | Description | Purpose |
|---|---|---|
| `|name` | Pipeline scope | Defines a pipeline |
| `/name` | Hierarchical scope | Groups and organizes hardware |
| `@n` | Pipeline stage | Specifies the timing stage |

### 14.2 Example – Distance Calculation

Consider the calculation of distance from the origin using the Pythagoras theorem.

```text
Distance = sqrt(x² + y²)
```

**TL-Verilog Implementation:**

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

### 14.3 Understanding Hierarchical Replication

```verilog
/coord[1:0]
```

This creates two instances:

```text
/coord[0]
/coord[1]
```

Each instance contains its own `$value` and `$sq` signals and performs the same squaring operation independently.

This is conceptually similar to an array of module instances or a Verilog generate construct.

### 14.4 Accessing Signals Across Hierarchical Scopes

Within a hierarchical scope, signals can be referenced directly.

```verilog
$sq
```

To access a signal from another scope, the hierarchical path is used.

```verilog
/coord[0]$sq
/coord[1]$sq
```

This allows signals from different replicated instances to be accessed and combined.

### 14.5 Benefits of Hierarchical Design

- Reduces repetitive code.
- Supports scalable hardware replication.
- Organizes related signals into logical groups.
- Simplifies complex design structures.
- Improves code readability and maintainability.

**Screenshot – Hierarchical Design**

![Hierarchical Design](images/14_hierarchical_design.png)

## 15. Key Takeaways

The Day 3 workshop covered the transition from fundamental digital logic to more structured hardware design using TL-Verilog.

| Area | Concepts Learned |
|---|---|
| Digital Logic | Logic gates, truth tables, Boolean operators |
| Combinational Logic | Full adders, multiplexers, vector operations |
| Arithmetic Design | Addition, subtraction, multiplication, division |
| Sequential Logic | Clock, flip-flops, reset, feedback |
| Sequential Examples | Fibonacci sequence and counters |
| Pipelining | Pipeline stages, registers and retiming |
| Performance | Throughput, latency and clock frequency |
| Pipeline Control | Validity and transaction management |
| Power Optimization | Clock gating concepts |
| Visualization | Waveforms, NAV-TLV and VIZ |
| Hierarchical Design | Scope creation and hardware replication |

## 16. Conclusion

Day 3 provided practical exposure to the methodology of digital hardware design using TL-Verilog and Makerchip.

Starting from fundamental logic gates, the workshop progressively introduced combinational circuits, sequential behavior, pipelined computation, validity-based control and hierarchical hardware organization.

An important takeaway was understanding how TL-Verilog simplifies pipeline description by allowing operations to be assigned directly to stages, reducing the need for manually connecting intermediate registers.

The concepts covered in this session establish the foundation for understanding datapath construction, control logic and pipeline organization in a RISC-V processor.

## 17. References

- [RISC-V MYTH Workshop – Day 03 Reference](https://github.com/ananyarf/RISC-V-MYTH/tree/main/Day-03-RISC-V)
- [Makerchip IDE](https://makerchip.com/)
- [Redwood EDA](https://redwoodeda.com/)
- [TL-Verilog](https://www.tl-x.org/)

---

**Day 03 Completed – Digital Logic Design Using TL-Verilog**

*Learning digital hardware design through practical implementation, simulation and pipeline analysis.*
