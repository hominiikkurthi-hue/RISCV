# Day 02 – Application Binary Interface (ABI) in RISC-V

## 1. Learning Objectives

The objective of Day 2 is to understand how software communicates with processor hardware using the Application Binary Interface (ABI).

Topics covered:
- Introduction to Application Binary Interface (ABI).
- Difference between API and ABI.
- RISC-V register naming conventions.
- Understanding XLEN in RISC-V.
- RV32 and RV64 architectures.
- Memory organization and byte addressing.
- Little-endian representation.
- Load and Store instructions.
- RISC-V function calling conventions.
- Register usage and stack operations.

---

## 2. What is Application Binary Interface (ABI)?

ABI stands for Application Binary Interface.

It defines the rules that allow compiled programs, libraries, and operating systems to communicate with each other at the machine-code level.

ABI specifies:
- How function arguments are passed.
- How functions return values.
- Which registers are used and preserved.
- How the stack is organized.
- How data is represented in memory.

### Why is ABI important?

ABI provides a standard communication method between different software components. It ensures that programs compiled using compatible tools can work together correctly.

## 3. Difference Between API and ABI

| API | ABI |
|---|---|
| Application Programming Interface | Application Binary Interface |
| Works at source-code level | Works at binary-code level |
| Defines functions and their usage | Defines machine-level calling conventions |
| Mainly used by programmers | Used by compilers, linkers and operating systems |

## 4. Introduction to RISC-V Registers

RISC-V provides 32 general-purpose integer registers, numbered from x0 to x31.

Each register has a specific ABI name and purpose.

| Register | ABI Name | Description |
|---|---|---|
| x0 | zero | Always contains zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x3 | gp | Global pointer |
| x4 | tp | Thread pointer |
| x5–x7 | t0–t2 | Temporary registers |
| x8–x9 | s0–s1 | Saved registers |
| x10–x17 | a0–a7 | Argument registers |
| x18–x27 | s2–s11 | Saved registers |
| x28–x31 | t3–t6 | Temporary registers |

### Important Register Categories

**1. Temporary Registers (t0–t6)**

Used for temporary calculations. The calling function does not need to preserve their values.

**2. Saved Registers (s0–s11)**

Used to store values that must be preserved across function calls.

**3. Argument Registers (a0–a7)**

Used to pass function arguments. Registers a0 and a1 are also used for return values.

---

## 5. Understanding XLEN in RISC-V

XLEN represents the width of the integer registers in a RISC-V architecture.

| Architecture | Register Width | Address Size |
|---|---|---|
| RV32I | 32 bits | 32 bits |
| RV64I | 64 bits | 64 bits |

### RV32 Architecture

- Uses 32-bit integer registers.
- Supports 32-bit base integer operations.
- Commonly used in embedded applications.

### RV64 Architecture

- Uses 64-bit integer registers.
- Supports 64-bit base integer operations.
- Suitable for systems requiring larger address spaces and data widths.

---

## 6. Memory Organization in RISC-V

Memory is organized into individual byte-addressable locations.

Important points:
- One byte contains 8 bits.
- A halfword contains 16 bits.
- A word contains 32 bits.
- A doubleword contains 64 bits.
- Every byte has its own memory address.

### Example: Memory Storage

Consider the 32-bit hexadecimal value:

`0x12345678`

It occupies four consecutive memory locations.

| Address | Stored Data |
|---|---|
| 1000 | 78 |
| 1001 | 56 |
| 1002 | 34 |
| 1003 | 12 |

This example follows little-endian byte ordering.

## 7. Little-Endian Representation

Little-endian is a memory arrangement in which the least significant byte is stored at the lowest memory address.

Example:

```text
32-bit value = 0x12345678

Memory Address     Data
     1000           78
     1001           56
     1002           34
     1003           12
```

**Key Point:** The least significant byte is stored first in memory.

---

## 8. RISC-V Load and Store Instructions

RISC-V follows a load-store architecture.

This means arithmetic operations are generally performed using registers, while separate instructions transfer data between memory and registers.

### Load Instructions

| Instruction | Function |
|---|---|
| LB | Load signed byte |
| LBU | Load unsigned byte |
| LH | Load signed halfword |
| LHU | Load unsigned halfword |
| LW | Load signed word |
| LWU | Load unsigned word (RV64I) |
| LD | Load doubleword (RV64I) |

### Store Instructions

| Instruction | Function |
|---|---|
| SB | Store byte |
| SH | Store halfword |
| SW | Store word |
| SD | Store doubleword (RV64I) |

### Example Assembly Code

```asm
ld   x8, 16(x23)
add  x8, x24, x8
sd   x8, 8(x23)
```

Explanation:

1. `LD` loads data from memory into register x8.
2. `ADD` adds the contents of x24 and x8.
3. `SD` stores the result into memory.

---

## 9. RISC-V Function Calling Convention

The function calling convention defines how one function transfers control and data to another function.

Important registers:

| Register | Purpose |
|---|---|
| a0–a7 | Function arguments |
| a0–a1 | Return values |
| ra | Return address |
| sp | Stack pointer |
| s0–s11 | Preserved registers |
| t0–t6 | Temporary registers |

### Example: Function Call

```c
int add(int a, int b)
{
    return a + b;
}

int main()
{
    int result = add(10, 20);
    return 0;
}
```

In a typical RISC-V calling convention:
- The first argument is passed through a0.
- The second argument is passed through a1.
- The return value is placed in a0.

---

## 10. Understanding Stack and Stack Pointer

The stack is a memory area used to manage function calls and local data.

The stack pointer (`sp`) identifies the current top of the stack.

Important concepts:
- Stack allocation.
- Stack deallocation.
- Saving registers.
- Restoring registers.
- Function call management.

The standard RISC-V ABI requires 16-byte stack alignment at procedure entry.

---

## 11. Practical Learning and Experiments

The following practical activities help understand the concepts introduced in this session.

| Experiment | Description |
|---|---|
| Experiment 1 | Identifying RISC-V registers and ABI names |
| Experiment 2 | Understanding RV32 and RV64 register widths |
| Experiment 3 | Exploring little-endian memory representation |
| Experiment 4 | Analyzing load and store instructions |
| Experiment 5 | Understanding function arguments and return values |
| Experiment 6 | Exploring stack pointer operations |

### Practical Screenshot Documentation

Add your actual screenshots below the corresponding headings.

### 1. Application Binary Interface – Basic Understanding

<!-- Add your screenshot here -->

### 2. RISC-V Register Names and Their Functions

<!-- Add your screenshot here -->

### 3. RV32 and RV64 – Understanding XLEN

<!-- Add your screenshot here -->

### 4. Memory Organization and Addressing

<!-- Add your screenshot here -->

### 5. Little-Endian Data Representation

<!-- Add your screenshot here -->

### 6. RISC-V Load and Store Instructions

<!-- Add your screenshot here -->

### 7. Function Calling Convention

<!-- Add your screenshot here -->

### 8. Stack Pointer and Register Operations

<!-- Add your screenshot here -->

---

## 12. Key Takeaways

After completing Day 2, I understood:

1. The purpose of Application Binary Interface.
2. The difference between API and ABI.
3. RISC-V register names and their functions.
4. The difference between RV32 and RV64.
5. How data is stored in memory.
6. Little-endian byte ordering.
7. Load and Store instruction operations.
8. Function calling conventions.
9. Stack pointer and register preservation.

## 13. Conclusion

Day 2 provided a deeper understanding of the Application Binary Interface and its role in RISC-V processor architecture. Learning register conventions, memory organization, load-store operations, and function calls builds the foundation for understanding RISC-V assembly programming and processor execution.

---

**Learning Journey:** RISC-V Architecture | ABI | Registers | Memory Organization | Load & Store | Function Calling Conventions

**Next:** Day 03 – RISC-V Instruction Set and Assembly Programming
