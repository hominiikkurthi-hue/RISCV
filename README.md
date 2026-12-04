# RISCV
# Day 01 – Exploring RISC-V Architecture and Instruction Set

## 1. Learning Objective

The main goal of Day 1 is to understand the fundamentals of RISC-V architecture, learn how a processor communicates with software, and explore how C programs are converted into RISC-V machine instructions.

By the end of this session, we will understand:
- Basic concepts of computer architecture.
- Introduction to RISC-V and ISA.
- Difference between RISC and CISC architectures.
- Software-to-hardware execution flow.
- GNU compiler toolchain.
- Signed and unsigned number representation.
- Basic RISC-V instruction formats and extensions.
- Introduction to the Spike simulator.

## 2. Understanding Computer Architecture

A computer system mainly consists of three important layers.

### 2.1 Application Software
Application software contains programs developed using languages such as C, C++, and Python.

### 2.2 System Software
System software connects application programs with the hardware. Examples include:
- Operating Systems
- Compilers
- Assemblers
- Linkers

### 2.3 Hardware
Hardware consists of physical components such as the CPU, memory, and input/output devices.

## 3. What is RISC-V?

RISC-V is an open-standard Instruction Set Architecture (ISA) based on Reduced Instruction Set Computer principles.

It defines the instructions that a processor can understand and execute.

**Important features:**
- Open and royalty-free ISA standard.
- Simple and modular instruction set.
- Supports 32-bit and 64-bit architectures.
- Allows custom instruction extensions.
- Suitable for embedded systems, processors, and research.
  
**RISCV ISA**
<img width="549" height="364" alt="image" src="https://github.com/user-attachments/assets/887838bd-bfe4-4a5e-b635-3e41f619e4e2" />


## 4. What is an Instruction Set Architecture (ISA)?

ISA stands for Instruction Set Architecture.

It acts as a communication interface between software and processor hardware.

It defines:
- Processor instructions.
- General-purpose registers.
- Data types and supported operations.
- Memory access instructions.
- Addressing and execution rules.

**Example:** An `ADD` instruction tells the processor to perform an addition operation.

## 5. RISC vs CISC

| RISC | CISC |
|---|---|
| Reduced Instruction Set Computer | Complex Instruction Set Computer |
| Simpler instruction design | More complex instruction design |
| Often uses fixed-length base instructions | Instructions may have variable lengths |
| Example: RISC-V, ARM | Example: x86 |

## 6. Software-to-Hardware Execution Flow

A C program cannot directly execute as processor machine instructions. It must pass through different stages.

```text
     C Source Program
            |
            v
         Compiler
            |
            v
      Assembly Code
            |
            v
         Assembler
            |
            v
        Machine Code
            |
            v
       RISC-V CPU
            |
            v
         Output
```

**Explanation:**

1. Write a program using C.
2. The compiler translates C code into assembly language.
3. The assembler converts assembly into machine code.
4. The processor fetches, decodes, and executes instructions.
5. The program produces the expected result.

## 7. Introduction to RISC-V Architecture Types

RISC-V supports different architectural configurations.

| Architecture | Description |
|---|---|
| RV32I | 32-bit base integer instruction set |
| RV64I | 64-bit base integer instruction set |
| RV128I | 128-bit base integer instruction set (defined as an extension direction in the specification) |

### Important RISC-V Extensions

| Extension | Purpose |
|---|---|
| I | Base integer instructions |
| M | Multiplication and division |
| A | Atomic operations |
| F | Single-precision floating point |
| D | Double-precision floating point |
| C | Compressed instructions |

Example: RV64IMAC represents a 64-bit RISC-V architecture with integer, multiplication/division, atomic, and compressed instruction support.

## 8. Introduction to GNU Compiler Toolchain

The GNU toolchain helps us compile, inspect, and execute programs developed for RISC-V processors.

| Tool | Function |
|---|---|
| GCC | Compiles C programs |
| RISC-V GCC | Generates RISC-V executable code |
| Assembler | Converts assembly into machine code |
| Linker | Combines object files and libraries |
| ObjDump | Displays assembly and machine instructions |
| Spike | Simulates RISC-V processor execution |
| Proxy Kernel (pk) | Provides a basic environment for running supported programs |

## 9. Practical Experiment 01 – Addition of First N Natural Numbers

### Objective
To write a simple C program and understand how it can be compiled for a RISC-V processor.

### C Program

**File name:** `sum_to_n.c`

```c
#include <stdio.h>

int main()
{
    int n = 100;
    int sum = 0;

    while (n > 0)
    {
        sum = sum + n;
        n--;
    }

    printf("Sum = %d\n", sum);

    return 0;
}
```

### Expected Output

```text
Sum = 15
```

### Step 1: Compile and execute using GCC

```bash
gcc sum_to_n.c -o sum_to_n
./sum_to_n
```

### Step 2: Cross-compile using RISC-V GCC

```bash
riscv64-unknown-elf-gcc -O1 -march=rv64i -mabi=lp64 sum_to_n.c -o sum_to_n.elf
```

### Step 3: View the generated assembly

```bash
riscv64-unknown-elf-objdump -d sum_to_n.elf
```

This command helps us observe the assembly instructions generated by the compiler.

### Step 4: Execute using Spike

```bash
spike pk sum_to_n.elf
```

Spike simulates the RISC-V processor and helps us understand program execution.

**Outputs**

**C Program: Sum of First N Natural Numbers**

<img width="959" height="539" alt="day1sumitoncode" src="https://github.com/user-attachments/assets/cd3eeced-11f6-4784-8b33-751fa2be0184" />

**Output of First N Natural Numbers**

<img width="959" height="533" alt="riscv1-4" src="https://github.com/user-attachments/assets/637fa4b6-32dc-4eb2-b7ab-d82e3a2eb956" />

**Understanding RISC-V Machine Code**

<img width="959" height="539" alt="riscv1-6" src="https://github.com/user-attachments/assets/f2bc9ef5-1e10-4244-84ac-48eca66d1622" />
<img width="959" height="536" alt="riscv1-7lab2" src="https://github.com/user-attachments/assets/9e158b46-4c9f-4870-89fd-b77c761ff2a2" />

## 10. Understanding Data Representation

A processor works with binary data (0s and 1s).

### Basic Data Units

| Data Unit | Size |
|---|---:|
| Bit | 1 bit |
| Byte | 8 bits |
| Halfword | 16 bits |
| Word | 32 bits |
| Doubleword | 64 bits |

### 10.1 Unsigned Numbers

Unsigned numbers represent only zero and positive values.

For an n-bit unsigned number:

Range = 0 to \(2^n-1\)

Example: 4-bit unsigned representation.

```text
0000 = 0
0001 = 1
0010 = 2
...
1111 = 15
```

Range: 0 to 15.

### 10.2 Signed Numbers

Signed numbers represent both positive and negative values.

RISC-V integer arithmetic uses two's complement representation.

For an n-bit signed number:

Range = \(-2^{n-1}\) to \(2^{n-1}-1\)

Example: 4-bit signed representation.

```text
0000 =  0
0001 =  1
0010 =  2
0111 =  7
1111 = -1
1110 = -2
1101 = -3
1000 = -8
```

### How to represent a negative number?

Example: Represent -5 using 8 bits.

1. Convert positive 5 into binary.

```text
00000101
```

2. Invert all bits.

```text
11111010
```

3. Add 1.

```text
11111010
       +1
---------
11111011
```

Therefore, -5 in 8-bit two's complement is `11111011`.

**Important:** The same binary pattern can represent different values depending on whether it is interpreted as signed or unsigned.

**Unsigned Integer Program**
<img width="958" height="533" alt="riscvday1last1" src="https://github.com/user-attachments/assets/8cac8087-7357-473c-b9c4-5607a62589d5" />

**Output of Unsigned Integer Program**
<img width="959" height="536" alt="riscvday1last0" src="https://github.com/user-attachments/assets/35a2965d-af80-4d95-b945-19353788d464" />

**Signed Integer Program**
<img width="959" height="525" alt="riscvlastday1" src="https://github.com/user-attachments/assets/ed3e1338-ab57-46fa-b6ee-9e8fbe57c999" />

**Output of Signed Integer Program**
<img width="958" height="514" alt="riscvlastday3" src="https://github.com/user-attachments/assets/54ffc48f-cd5b-4fe0-ac60-88808b7a53e6" />




## 11. Introduction to RISC-V Registers

RISC-V provides 32 general-purpose integer registers.

| Register | ABI Name | Purpose |
|---|---|---|
| x0 | zero | Always stores zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x3 | gp | Global pointer |
| x4 | tp | Thread pointer |
| x5–x7 | t0–t2 | Temporary registers |
| x8–x9 | s0–s1 | Saved registers |
| x10–x17 | a0–a7 | Function arguments and return values |
| x18–x27 | s2–s11 | Saved registers |
| x28–x31 | t3–t6 | Temporary registers |

## 12. Basic RISC-V Instructions

| Instruction | Meaning |
|---|---|
| ADD | Adds two registers |
| SUB | Subtracts two registers |
| ADDI | Adds an immediate value |
| AND | Performs bitwise AND |
| OR | Performs bitwise OR |
| XOR | Performs bitwise XOR |
| LW | Loads a 32-bit word |
| SW | Stores a 32-bit word |
| LD | Loads a 64-bit doubleword |
| SD | Stores a 64-bit doubleword |
| JAL | Jump and link |
| BEQ | Branch if equal |

## 13. Key Takeaways

After completing Day 1, the important concepts learned are:

1. Understood the fundamentals of RISC-V architecture.
2. Learned the purpose of Instruction Set Architecture.
3. Differentiated RISC and CISC architectures.
4. Explored the software-to-hardware execution process.
5. Understood the GNU compiler toolchain.
6. Learned basic signed and unsigned number representation.
7. Explored RISC-V registers and their ABI names.
8. Identified commonly used RISC-V instructions.
9. Understood the role of Spike simulator.

## 14. Day 1 Conclusion

Day 1 provided a foundation for understanding RISC-V architecture and processor instruction execution. These concepts will help us move towards assembly programming, processor architecture, and practical RISC-V development in the upcoming sessions.

---

**Learning Journey:** RISC-V Architecture | ISA | GNU Toolchain | Data Representation | Processor Fundamentals
