# Day 5: Complete Pipelined RISC-V CPU Microarchitecture

## Introduction

Day 5 focuses on converting the basic RISC-V CPU developed on Day 4 into a pipelined processor. The main objective is to improve processor performance by dividing instruction execution into multiple stages and allowing different instructions to execute simultaneously.

In a conventional processor, instructions are executed sequentially. The next instruction must wait until the current instruction completes its execution. This reduces the overall utilization of processor resources.

Pipelining solves this problem by dividing instruction execution into smaller stages. Each stage performs a specific operation, and multiple instructions can occupy different stages during the same clock cycle.

In this implementation, a pipelined RISC-V processor is developed using **Transaction-Level Verilog (TL-Verilog)** in the **Makerchip IDE**.

The Day 5 implementation also focuses on handling data dependencies, control hazards, memory operations, and jump instructions.

## Objectives

The major objectives of Day 5 are:

- Understand the concept and operation of processor pipelining.
- Convert the existing RISC-V CPU into a pipelined architecture.
- Implement pipeline stages using TL-Verilog.
- Understand validity and invalid instruction handling.
- Implement retiming of processor operations.
- Identify and resolve Read After Write (RAW) hazards.
- Implement register bypassing techniques.
- Handle branch hazards using squashing techniques.
- Add data memory support for Load and Store instructions.
- Implement JAL and JALR jump instructions.
- Verify the complete pipelined RISC-V processor.

---

## 1. Introduction to Pipelining

Pipelining is a processor implementation technique in which instruction execution is divided into multiple stages.

Instead of completing one instruction before starting another, the processor overlaps the execution of multiple instructions.

Each pipeline stage performs a particular part of the instruction execution process.

### Working Principle

Consider three instructions: I1, I2, and I3.

In a pipelined processor, different instructions can be processed in different stages simultaneously.

For example:

| Clock Cycle | Stage 1 | Stage 2 | Stage 3 |
|---|---|---|---|
| 1 | I1 | - | - |
| 2 | I2 | I1 | - |
| 3 | I3 | I2 | I1 |
| 4 | I4 | I3 | I2 |
| 5 | I5 | I4 | I3 |

This overlapping execution improves instruction throughput.

### Advantages of Pipelining

1. **Increased Throughput:** More instructions can be processed over a given period.
2. **Better Resource Utilization:** Different processor units can operate simultaneously.
3. **Improved Performance:** Overlapping instruction execution improves overall processing efficiency.
4. **Efficient Execution:** The processor does not need to wait for every instruction to finish before beginning the next one.

### Pipelining Architecture

![Pipelining Architecture](images/day5_pipelining_architecture.png)

---

## 2. Pipelining the RISC-V CPU

In Day 4, a basic RISC-V CPU was developed with the essential instruction execution components.

In Day 5, the existing CPU is modified to support pipelined execution.

The processor operations are distributed across pipeline stages using TL-Verilog timing abstractions.

### Main Components

The pipelined RISC-V processor consists of:

- Program Counter (PC)
- Instruction Memory
- Instruction Decoder
- Register File
- Arithmetic Logic Unit (ALU)
- Control Logic
- Data Memory
- Branch Control Logic
- Jump Control Logic

The pipeline allows instruction processing to overlap while maintaining the correct execution sequence.

### Pipeline Implementation

TL-Verilog provides timing abstractions that help organize logic into pipeline stages.

Pipeline stages are represented using timing markers such as:

- `@0`
- `@1`
- `@2`
- `@3`

Signals can be transferred between stages using the appropriate pipeline timing references.

![RISC-V Pipeline Stages](images/day5_pipeline_stages.png)

---

## 3. Three-Cycle Valid Signal

An important concept in the pipelined RISC-V implementation is the use of a valid signal.

A valid signal indicates whether the instruction currently present in a pipeline stage represents a meaningful instruction.

During normal operation, instructions move through the pipeline. However, after reset or during control-flow changes, some pipeline stages may contain invalid instructions.

The valid signal prevents these invalid instructions from modifying the processor state.

### Importance of Validity

- Prevents invalid instructions from writing into the register file.
- Prevents incorrect program counter redirection.
- Ensures that only valid instructions update processor state.
- Helps maintain correct pipeline operation.

### Valid Signal Operation

When an instruction enters the pipeline, its validity is tracked as it moves through subsequent stages.

An instruction is allowed to update architectural state only when its valid condition is satisfied.

![Three Cycle Valid Signal](images/day5_three_cycle_valid_signal.png)

---

## 4. Handling Invalid Instructions

An invalid instruction is an instruction that should not perform any architectural operation.

Invalid instructions can occur during reset conditions, pipeline initialization, and control-flow changes.

If invalid instructions are allowed to execute normally, they may cause incorrect register updates or unwanted program counter changes.

### Handling Invalid Instructions

The following conditions are considered:

1. Invalid instructions should not write data into the register file.
2. Invalid instructions should not update the program counter through branch redirection.
3. The validity information should move correctly along with the instruction.
4. Only valid instructions should generate meaningful processor updates.

This ensures that unnecessary operations are prevented during pipelined execution.

![Invalid Instruction Handling](images/day5_invalid_instruction_handling.png)

---

## 5. Retiming in RISC-V

Retiming is the process of reorganizing logic across pipeline stages to improve the timing characteristics of a processor.

In TL-Verilog, pipeline stages can be introduced using timing abstractions.

The operations of the processor are distributed across stages without changing the intended functionality of the design.

### Importance of Retiming

- Organizes processor operations into separate stages.
- Helps improve the timing of the design.
- Supports overlapping instruction execution.
- Makes the design easier to understand and maintain.

### Retiming Implementation

The existing single-cycle RISC-V processor is modified to distribute its operations across pipeline stages.

Signals required by later stages are carried forward using TL-Verilog timing references.

![RISC-V Retiming](images/day5_retiming.png)

---

## 6. Pipeline Hazards

A pipeline hazard is a condition that prevents the next instruction from executing in its expected clock cycle.

When multiple instructions execute simultaneously, dependencies and control-flow changes can affect the correct execution of instructions.

Pipeline hazards are generally classified into three categories:

### 6.1 Structural Hazard

A structural hazard occurs when multiple instructions require the same hardware resource at the same time.

For example, two instructions may attempt to access a shared memory resource simultaneously.

### 6.2 Data Hazard

A data hazard occurs when an instruction depends on the result of an earlier instruction that has not yet completed its execution.

### 6.3 Control Hazard

A control hazard occurs when the processor encounters a branch or jump instruction that changes the normal program execution sequence.

![Types of Pipeline Hazards](images/day5_pipeline_hazards.png)

---

## 7. Read After Write (RAW) Hazard

A Read After Write hazard is a type of data dependency that occurs when an instruction tries to read a register before an earlier instruction has completed writing its result into that register.

### Example

Consider the following instructions:

```assembly
ADD x5, x1, x2
SUB x6, x5, x3
```

Explanation:

- The first instruction adds the values stored in `x1` and `x2`.
- The result is stored in register `x5`.
- The second instruction uses `x5` as one of its source operands.
- If the second instruction reads `x5` before the updated value is available, a RAW hazard occurs.

### Why Does RAW Hazard Occur?

In pipelined execution, instructions overlap.

Therefore, the result of an earlier instruction may not yet be available when a dependent instruction needs it.

### Solution

The RAW hazard can be handled using register bypassing (forwarding).

Instead of waiting for the result to be written into the register file, the required result is forwarded directly from the appropriate pipeline stage.

![RAW Hazard](images/day5_raw_hazard.png)

---

## 8. Register Bypassing

Register bypassing, also called forwarding, is a technique used to resolve data dependencies in pipelined processors.

It allows the result generated by an earlier instruction to be supplied directly to a dependent instruction without waiting for normal register-file writeback.

### Example

```assembly
ADD x5, x1, x2
SUB x6, x5, x3
```

The ADD instruction generates a result for `x5`.

The SUB instruction requires that result as an input.

With register bypassing, the ADD result can be forwarded to the SUB instruction.

### Advantages

- Reduces data dependency delays.
- Avoids unnecessary waiting for register writeback.
- Improves pipeline efficiency.
- Helps maintain correct instruction execution.

![Register Bypassing](images/day5_register_bypassing.png)

---

## 9. Branch Hazards

A branch hazard occurs when the processor encounters a branch instruction that changes the normal program execution sequence.

In RISC-V, branch instructions are used to make decisions based on register values.

Examples include:

```assembly
BEQ x1, x2, LABEL
BNE x1, x2, LABEL
BLT x1, x2, LABEL
BGE x1, x2, LABEL
```

The processor must determine whether the branch condition is satisfied.

If the branch is taken, the program counter must be updated with the branch target address.

### Why Do Branch Hazards Occur?

While a branch instruction is being evaluated, subsequent instructions may already have entered the pipeline.

If the branch is taken, those instructions may belong to the wrong execution path.

### Handling Branch Hazards

Branch hazards can be handled using techniques such as:

- Pipeline stalling.
- Pipeline flushing.
- Instruction squashing.
- Branch prediction.

In this implementation, squashing techniques are used to prevent incorrect instructions from updating the processor state.

![Branch Hazard](images/day5_branch_hazard.png)

---

## 10. Squashing Techniques

Squashing is a technique used to invalidate instructions that should not continue execution.

When a branch changes the program flow, instructions that were fetched from the incorrect execution path must not update the architectural state.

### Working Principle

1. The processor fetches and decodes instructions.
2. A branch instruction is evaluated.
3. If the branch is taken, the program counter is redirected.
4. Instructions belonging to the incorrect path are prevented from updating the register file.
5. The processor continues execution from the correct branch target.

### Importance of Squashing

- Prevents incorrect register updates.
- Handles control dependencies.
- Maintains correct program execution.
- Helps resolve branch-related pipeline problems.

![Instruction Squashing](images/day5_instruction_squashing.png)

---

## 11. Load and Store Instructions

Day 5 extends the RISC-V processor by adding support for memory operations.

Load instructions read data from memory and transfer it into registers.

Store instructions transfer data from registers into memory.

### Load Instructions

Load instructions are used to retrieve data from memory.

Examples:

```assembly
LW x5, 0(x1)
LH x6, 2(x1)
LB x7, 1(x1)
```

### Store Instructions

Store instructions are used to write register data into memory.

Examples:

```assembly
SW x5, 0(x1)
SH x6, 2(x1)
SB x7, 1(x1)
```

### Data Memory Integration

A data memory block is integrated into the RISC-V processor.

The processor generates the required memory address and control signals according to the instruction type.

For Load instructions, the memory data is transferred to the destination register.

For Store instructions, the register data is written into the selected memory location.

![Load Store Architecture](images/day5_load_store_architecture.png)

---

## 12. Implementation of Data Memory

The data memory block provides storage for values used by load and store instructions.

The memory interface is connected to the processor's execution and control logic.

### Main Operations

**Load Operation:**

1. Decode the load instruction.
2. Calculate the effective memory address.
3. Read data from the selected memory location.
4. Transfer the retrieved data to the destination register.

**Store Operation:**

1. Decode the store instruction.
2. Calculate the effective memory address.
3. Obtain the data from the source register.
4. Write the data into the selected memory location.

![Data Memory Implementation](images/day5_data_memory_implementation.png)

---

## 13. Testing Load and Store Instructions

After integrating the data memory, the processor is tested using suitable RISC-V instructions.

The main objective is to verify whether data is correctly transferred between the register file and memory.

### Verification Objectives

- Verify memory address calculation.
- Check Load instruction execution.
- Check Store instruction execution.
- Verify register updates after Load operations.
- Ensure correct memory write operations.
- Check the overall processor execution.

The results can be observed through the Makerchip visualization and simulation waveforms.

![Load Store Verification](images/day5_load_store_verification.png)

---

## 14. Jump Instructions – JAL and JALR

Jump instructions are used to change the normal execution sequence of a RISC-V program.

Day 5 also incorporates jump functionality into the pipelined processor.

Two important jump instructions are JAL and JALR.

### 14.1 JAL – Jump and Link

JAL stands for Jump and Link.

It is used to jump to a target address and store the return address in the destination register.

Syntax:

```assembly
JAL rd, offset
```

Operation:

- Calculate the jump target address.
- Store the return address (PC + 4) in the destination register.
- Redirect the program counter to the target address.

### 14.2 JALR – Jump and Link Register

JALR stands for Jump and Link Register.

It calculates the jump target using a register value and an immediate value.

Syntax:

```assembly
JALR rd, rs1, imm
```

Operation:

- Calculate the target address using `rs1 + imm`.
- Clear the least significant bit of the target address.
- Store the return address (PC + 4) in the destination register.
- Redirect the program counter to the calculated target address.

### Difference Between JAL and JALR

| Feature | JAL | JALR |
|---|---|---|
| Target address | PC-relative | Register-relative |
| Source register | Not required | Required |
| Return address | PC + 4 | PC + 4 |
| Destination register | rd | rd |
| Main purpose | Direct jump | Indirect jump |

![JAL and JALR Implementation](images/day5_jal_jalr_implementation.png)

---

## 15. Complete Pipelined RISC-V Core

After implementing the pipeline stages, validity handling, register bypassing, branch control, memory operations, and jump instructions, the complete pipelined RISC-V processor is assembled.

The final processor supports the relevant RV32I base integer instruction operations covered by the implementation.

### Main Functional Blocks

- Program Counter
- Instruction Memory
- Instruction Decoder
- Register File
- Arithmetic Logic Unit
- Pipeline Control
- Register Bypass Logic
- Branch Control
- Data Memory
- Jump Control

All these blocks work together to execute instructions through the pipeline.

<img width="959" height="476" alt="riscvday5diagram" src="https://github.com/user-attachments/assets/9ec69eac-4d05-4b94-b246-0f98133b4b3b" />

---

## 16. Simulation and Verification

Verification is an important part of processor development.

The pipelined RISC-V processor is tested to ensure that the implemented instructions execute correctly.

The simulation and visualization environment helps observe the internal operation of the processor.

### Verification Activities

1. Check pipeline stage operation.
2. Verify instruction execution.
3. Check register-file updates.
4. Verify RAW hazard handling.
5. Check register bypassing.
6. Verify branch redirection.
7. Check instruction squashing.
8. Test Load and Store operations.
9. Verify JAL and JALR instructions.
10. Observe the final processor output.

### Simulation Results

Add your actual Makerchip simulation screenshots and waveform captures below.

**Makerchip Simulation:**

![Makerchip Simulation](images/day5_makerchip_simulation.png)

**Pipeline Waveform:**

![Pipeline Waveform](images/day5_pipeline_waveform.png)

**Final Output:**

![Final RISC-V Output](images/day5_final_output.png)

---

## 17. Key Learnings

Through Day 5, the following concepts were explored and implemented:

- Understood the working principle of pipelined processors.
- Learned how instruction execution can be divided into pipeline stages.
- Understood validity and invalid instruction handling.
- Explored retiming using TL-Verilog.
- Studied different types of pipeline hazards.
- Understood Read After Write data dependencies.
- Learned register bypassing techniques.
- Explored branch hazards and instruction squashing.
- Integrated data memory for Load and Store operations.
- Implemented JAL and JALR jump functionality.
- Understood the verification of a pipelined RISC-V processor.

---

## 18. Conclusion

Day 5 completes the development of the pipelined RISC-V CPU by extending the basic processor designed on Day 4.

The implementation demonstrates how pipelining improves instruction throughput by allowing multiple instructions to occupy different processing stages simultaneously.

Important concepts such as validity, retiming, RAW hazard handling, register bypassing, branch squashing, memory integration, and jump operations are explored.

This implementation provides practical exposure to processor microarchitecture and the design of pipelined CPU cores using TL-Verilog and Makerchip.

The five-day RISC-V MYTH workshop helped build a foundation in processor architecture, instruction execution, digital design, and hardware implementation.

---

## References

1. [RISC-V MYTH Workshop – Day 5 Pipelining RISC-V](https://github.com/ananyarf/RISC-V-MYTH/tree/main/Day-05-Pipelining-RISC-V)
2. [RISC-V International](https://riscv.org/)
3. [Makerchip IDE](https://makerchip.com/)
4. [TL-Verilog](https://www.redwoodeda.com/)
5. [VLSI System Design](https://www.vlsisystemdesign.com/)

## Acknowledgements

I would like to express my sincere gratitude to the mentors and organizers of the RISC-V MYTH workshop for providing the opportunity to explore RISC-V processor architecture and practical hardware design.

Special thanks to:

- Kunal Ghosh – VLSI System Design
- Steve Hoover – Redwood EDA


