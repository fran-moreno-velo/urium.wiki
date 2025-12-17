![head](https://github.com/fran-moreno-velo/urium/blob/main/wiki/head.jpg)

# Lecture 08: Backend for MIPS32 emulator


***

## Goals

* Describe the general characteristics of the MIPS32 processor.
* Describe the use of stack memory at runtime by the URIUM compiler.
* Describe the procedure call and return process in URIUM.
* Describe the assembly code generation process.
* Describe the assembly code prepared for native libraries.
* Describe the URIUM compilation process on the MIPS32 platform.

## Source code

The code for this lecture is as follows:

* [Access to code](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture08/Lecture08.rar)

## The MIPS32 architecture

MIPS (Microprocessor without Interlocked Pipeline Stages) is the name of a family of RISC processors developed by [MIPS Technologies](https://mips.com/) (now part of [GlobalFoundries](https://gf.com/)). For decades, MIPS ISA-based processors have been the basic hardware of numerous workstations, game consoles, automotive systems, and networking equipment. In 2021, the company decided to abandon the MIPS architecture and focus on RISCV. However, the MIPS32 architecture remains a very good starting point for compiler development due to the simplicity and power of its instruction set. Some of the most interesting features of the MIPS architecture are the following:

* It describes RISC processors, whose code is easier for a compiler to generate.

* It is very well documented ([Architecture](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture08/MD00082-2B-MIPS32INT-AFP-02.50.pdf)) ([Instruction Set](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture08/MD00086-2B-MIPS32BIS-AFP-02.50.pdf)) ([Privileged Resource Architecture](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture08/MD00090-2B-MIPS32PRA-AFP-02.50.pdf)).

* It is a 32/64-bit architecture.

* It contains a floating-point unit that supports both 32-bit (float) and 64-bit (double) IEEE Standard 754 formats.

* We can simulate the assembly code using the QT-SPIM simulator.

The architecture has a general purpose unit consisting of 32 32-bit registers ($0 to $31) and a floating point unit with 32 32-bit registers ($f0 to $f31) that can be used as 16 64-bit registers to store data in double format.

![Architecture](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture08/mips-architecture.png)

General-purpose registers can be used freely in instructions, although it should be noted that register $0 is hard-wired to 0 and register $31 stores the return address when executing a JAL (jump and link) instruction. The remaining registers can be used freely, although it is recommended to follow a register usage convention that specifies the type of data to be stored in each register. This convention includes using a series of aliases to refer to registers. The following table describes the MIPS register usage convention.

![Registers](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture08/mips-registers.png)
