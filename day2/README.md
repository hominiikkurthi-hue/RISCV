# Day 02 – Application Binary Interface (ABI)

## 1. Introduction

Day 2 of the RISC-V MYTH Workshop focuses on understanding the Application Binary Interface (ABI) and how software communicates with the RISC-V processor using registers and function calls.

In this session, I explored how a C program can call an assembly-language function, how arguments are passed through registers, and how the RISC-V processor executes instructions.

I also studied different RISC-V instruction formats, including I-Type, R-Type and S-Type instructions.

Additionally, I performed a practical experiment to calculate the sum of numbers from 1 to 9 using a C program and a custom RISC-V assembly function.

## 2. Objectives

- Understand the concept of Application Binary Interface (ABI).
- Learn the difference between API, ABI and ISA.
- Understand RISC-V registers and their ABI names.
- Study different RISC-V instruction formats.
- Understand I-Type, R-Type and S-Type instructions.
- Learn how function arguments are passed through registers.
- Understand how C programs communicate with assembly functions.
- Explore RISC-V assembly instructions.
- Compile and execute a RISC-V program using the Spike simulator.
- Observe the generated assembly and disassembled instructions.

## 3. Understanding Application Binary Interface (ABI)

Application Binary Interface (ABI) is a set of rules that defines how compiled software components communicate with each other at the machine-code level.

ABI specifies:

- How function arguments are passed.
- How return values are transferred.
- Which registers are used for different purposes.
- How the stack is managed.
- How functions call and return to other functions.

### 3.1 Difference Between API, ABI and ISA

| Term | Full Form | Description |
|---|---|---|
| API | Application Programming Interface | Defines how software applications communicate with libraries. |
| ABI | Application Binary Interface | Defines how compiled programs communicate at the binary level. |
| ISA | Instruction Set Architecture | Defines the instructions supported by a processor. |

## 4. RISC-V Registers and ABI Names

RISC-V contains 32 general-purpose integer registers, numbered from x0 to x31.

Each register has a corresponding ABI name and a specific purpose.

| Register | ABI Name | Purpose |
|---|---|---|
| x0 | zero | Always contains zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x3 | gp | Global pointer |
| x4 | tp | Thread pointer |
| x5–x7 | t0–t2 | Temporary registers |
| x8–x9 | s0–s1 | Saved registers |
| x10–x17 | a0–a7 | Function arguments |
| x18–x27 | s2–s11 | Saved registers |
| x28–x31 | t3–t6 | Temporary registers |

### Important Registers

- `a0–a7`: Used to pass function arguments.
- `a0–a1`: Used for function return values.
- `ra`: Stores the return address.
- `sp`: Points to the stack.
- `t0–t6`: Temporary registers.
- `s0–s11`: Saved registers.

## 5. Introduction to RISC-V Instruction Formats

In RISC-V, instructions are encoded using different formats depending on the operation being performed.

Each instruction format contains different fields that specify the operation, source registers, destination registers and immediate values.

In this experiment, we studied three important instruction formats:

### 5.1 I-Type Instructions – Load Operations

I-Type instructions are commonly used for immediate operations and loading data from memory.

**Example:**

```asm
ld x8, 16(x23)
```

**Explanation:**

| Field | Description |
|---|---|
| `ld` | Load Doubleword |
| `x8` | Destination register (rd) |
| `16` | Immediate offset |
| `x23` | Base/source register (rs1) |

**Working:**

1. Initially, assume the contents of `x23` are zero.
2. The immediate offset 16 is added to the contents of `x23`.
3. The effective memory address becomes 0 + 16 = 16.
4. The 64-bit data stored at that memory location is loaded into destination register `x8`.

**Effective Address:**

```text
Effective Address = rs1 + Immediate
```

**Other Load Instructions:**

| Instruction | Description |
|---|---|
| `lb` | Load Byte (signed) |
| `lh` | Load Halfword (signed) |
| `lw` | Load Word (signed) |
| `ld` | Load Doubleword |
| `lbu` | Load Byte Unsigned |
| `lhu` | Load Halfword Unsigned |

**I-Type Instruction Format:**

<img width="922" height="117" alt="image" src="https://github.com/user-attachments/assets/657f3c9e-d97a-402a-9dca-027c8df3a7e5" />


### 5.2 R-Type Instructions – Register Operations

R-Type instructions are used for operations involving two source registers.

**Example:**

```asm
add x8, x24, x8
```

**Explanation:**

| Field | Description |
|---|---|
| `add` | Addition operation |
| `x8` | Destination register (rd) |
| `x24` | First source register (rs1) |
| `x8` | Second source register (rs2) |

**Working:**

1. Read the contents of register `x24`.
2. Read the contents of register `x8`.
3. Add both values.
4. Store the result in destination register `x8`.

**Operation:**

```text
x8 = x24 + x8
```

**R-Type Instruction Format:**

<img width="1392" height="155" alt="image" src="https://github.com/user-attachments/assets/8f150bbb-0023-4749-af7e-c2188cbfe046" />


### 5.3 S-Type Instructions – Store Operations

S-Type instructions are used to store data from a register into memory.

**Example:**

```asm
sd x8, 8(x23)
```

**Explanation:**

| Field | Description |
|---|---|
| `sd` | Store Doubleword |
| `x8` | Source register (rs2) |
| `8` | Immediate offset |
| `x23` | Base register (rs1) |

**Working:**

1. Assume the contents of `x23` are zero.
2. Add the immediate offset 8 to the contents of `x23`.
3. The effective memory address becomes 8.
4. The 64-bit data stored in register `x8` is written into memory at address 8.

**Effective Address:**

```text
Effective Address = rs1 + Immediate
```

Unlike I-Type instructions, S-Type instructions do not contain a destination register (rd). They use rs1 and rs2 as source registers.

**S-Type Instruction Format:**

<img width="928" height="95" alt="image" src="https://github.com/user-attachments/assets/29cd6e0f-1657-4985-8739-2f51c14e778c" />


### 5.4 RISC-V Register Unit

RISC-V provides 32 general-purpose integer registers in its standard integer register file.

Since each register is identified using 5 bits:

```text
Number of Registers = 2^5 = 32
```

These registers are numbered from `x0` to `x31`.

Each register has a specific ABI name and purpose.

**Important Points:**

- Each general-purpose register is 32 bits wide in RV32.
- Each general-purpose register is 64 bits wide in RV64.
- Register x0 always contains zero.
- Registers are used for arithmetic, logical operations, data transfer and function calling.

## 6. Practical Experiment – Sum of Numbers from 1 to 9 Using ABI

### 6.1 Experiment Objective

To write a C program that calls a custom RISC-V assembly function to calculate the sum of numbers from 1 to 9 and execute the program using the Spike simulator.

### Step 1: Clone the RISC-V Workshop Repository

First, I cloned the RISC-V workshop collateral repository into the Ubuntu environment.

**Command:**

```bash
git clone https://github.com/kunalg123/riscv_workshop_collaterals.git
```

Navigate into the repository:

```bash
cd riscv_workshop_collaterals
```

Explore the available folders and files:

```bash
ls
```

The repository contains the required workshop files, scripts, testbench and toolchain-related resources.

**Screenshot – Repository Setup**

<img width="959" height="539" alt="riscvday2last5" src="https://github.com/user-attachments/assets/a9af51d0-b047-4af0-a21c-f0caf00e57d0" />


### Step 2: Create the C Program

Create a C source file named `1to9_custom.c`.

**Command:**

```bash
leafpad 1to9_custom.c &
```

Write the following C program:

```c
#include<stdio.h>

extern int load(int x, int y);

int main() {
    int result = 0;
    int count = 9;

    result = load(0x0, count+1);

    printf("Sum of number from 1 to %d is %d\n",
           count, result);
}
```

**Explanation:**

- `#include<stdio.h>` – Includes the standard input/output library.
- `extern int load(int x, int y);` – Declares an external assembly function.
- `result` – Stores the returned sum.
- `count = 9` – Specifies the upper limit.
- `load(0x0, count+1)` – Calls the assembly function with two arguments.
- `printf()` – Displays the calculated result.

**Important:** The first argument is passed through `a0`, and the second argument is passed through `a1` according to the RISC-V calling convention.

**Screenshot – C Program**

<img width="957" height="536" alt="riscvday2last2" src="https://github.com/user-attachments/assets/97a4d259-12b0-4ba2-8a8e-374075442bd2" />


### Step 3: Write the RISC-V Assembly Function

Create an assembly file named `load.S`.

**Command:**

```bash
leafpad load.S &
```

Write the following assembly code:

```asm
.section .text
.global load
.type load, @function

load:
    add a4, a0, zero
    add a2, a0, a1
    add a3, a0, zero

loop:
    add a4, a3, a4
    addi a3, a3, 1
    blt a3, a2, loop

    add a0, a4, zero
    ret
```

**Explanation of Assembly Instructions:**

| Instruction | Description |
|---|---|
| `add` | Adds two register values |
| `addi` | Adds an immediate value to a register |
| `blt` | Branches if the first register is less than the second |
| `ret` | Returns from the function |
| `zero` | Register that always contains zero |

**Working of the Assembly Program:**

1. `a0` receives the first argument (0).
2. `a1` receives the second argument (10).
3. `a4` is initialized to zero to store the accumulated sum.
4. `a2` stores the loop limit.
5. `a3` acts as the loop counter.
6. The loop adds the counter value to the accumulated sum.
7. `blt` checks the loop condition.
8. The final sum is copied into `a0`.
9. `ret` returns the result to the C program.

**Screenshot – Assembly Program**

<img width="959" height="539" alt="riscvday2last3" src="https://github.com/user-attachments/assets/d3fe5517-60d9-4f5c-bf8e-aec34083a210" />


### Step 4: Execute the Program Using Spike

After creating both the C and assembly files, execute the program using the Spike RISC-V simulator.

**Command:**

```bash
spike pk 1to9_custom.o
```

### Output

```text
bbl loader
Sum of number from 1 to 9 is 45
```

**Expected Result:**

```text
1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 = 45
```

The program successfully executed and displayed the expected sum.

**Screenshot – Execution Output**

<img width="959" height="539" alt="riscvday2last4" src="https://github.com/user-attachments/assets/2e35447b-21f7-457b-b910-1344cd73c292" />


## 7. Understanding the RISC-V Disassembly

Disassembly is the process of converting machine-code instructions into human-readable assembly instructions.

It helps us understand how the compiler translates program operations into RISC-V instructions.

In this experiment, I explored the generated RISC-V disassembly and observed instructions such as:

- `jal` – Jump and Link.
- `neg` – Negation pseudo-instruction.
- `jr` – Jump Register.
- `slli` – Shift Left Logical Immediate.
- `bne` – Branch if Not Equal.
- `addi` – Add Immediate.
- `ret` – Return from function.

These instructions help us understand how the processor executes program operations at the assembly level.

**Screenshot – RISC-V Disassembly**

<img width="959" height="537" alt="riscvday2last1" src="https://github.com/user-attachments/assets/30a2dc70-bdaf-440f-b259-73d4f252d617" />


## 8. Function Calling Convention – Working Flow

The following flow explains how the C program communicates with the assembly function.

```text
        C Program
            |
            v
    Call load(0, 10)
            |
            v
  Pass Arguments Through
       a0 and a1
            |
            v
    Assembly Function
            |
            v
    Execute Addition Loop
            |
            v
     Calculate Sum = 45
            |
            v
    Store Result in a0
            |
            v
      Return to C Program
            |
            v
       Print Result
            |
            v
       Output = 45
```

## 9. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Ubuntu | Linux development environment |
| Oracle VirtualBox | Runs the Ubuntu virtual machine |
| Leafpad | Writing C and assembly source files |
| RISC-V GNU Toolchain | Compiling and generating RISC-V code |
| Spike Simulator | Simulating RISC-V program execution |
| RISC-V ISA | Instruction set architecture |

## 10. Key Learnings

Through this practical session, I learned:

1. The importance of ABI in communication between software components.
2. How RISC-V registers are identified using ABI names.
3. How function arguments are passed through `a0` and `a1`.
4. How I-Type, R-Type and S-Type instructions work.
5. How a C program communicates with an assembly function.
6. How assembly instructions perform arithmetic operations.
7. How loops and branch instructions work in RISC-V.
8. How the assembly function returns its result through `a0`.
9. How to execute a RISC-V program using the Spike simulator.
10. How to understand generated RISC-V assembly and disassembly.

## 11. Conclusion

Day 2 provided practical knowledge of the Application Binary Interface, RISC-V register conventions and instruction formats.

By studying I-Type, R-Type and S-Type instructions, I understood how RISC-V performs memory access, register operations and data storage.

Through the sum-of-numbers experiment, I learned how a C program communicates with an assembly function through registers, how arithmetic operations are performed using RISC-V instructions, and how the final result is returned to the calling program.

The successful execution of the program using the Spike simulator helped me understand the connection between high-level C programming and low-level RISC-V assembly instructions.

## 12. References

- [RISC-V MYTH – Reference Repository](https://github.com/ananyarf/RISC-V-MYTH/)
- [RISC-V Workshop Collaterals](https://github.com/kunalg123/riscv_workshop_collaterals)
- [RISC-V International](https://riscv.org/)
- [RISC-V Specifications](https://riscv.org/technical/specifications/)

---

**Day 2 Completed – Application Binary Interface (ABI)**

*Learning RISC-V architecture through practical implementation and simulation.*
