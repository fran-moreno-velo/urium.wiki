![head](https://github.com/fran-moreno-velo/urium/blob/main/wiki/head.jpg)

# Lecture 09: Backend for MS-Windows on Intel64


***

## Goals

* Describe the general features of the Intel64 architecture.
* Describe the 64-bit version of the Microsoft Macro Assembler (MASM).
* Describe the assembly code generation process.
* Describe the assembly code prepared for native libraries.
* Describe the URIUM compilation process on the MS-Windows platform.

## Source code

The code for this lecture is as follows:

* [Access to code](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture09/Lecture09.rar)

## The Intel64 architecture

[Intel](https://intel.com/) is the manufacturer of the most widely used processors in personal computers. Founded in 1968, the company began designing the first commercial microprocessor, the Intel 4004, in 1971 and achieved global expansion in 1981, when IBM decided to use its 8088 processor as the basis for its IBM PC. Since then, Intel has continued to evolve its technology, developing the x86 processor family in its various versions.

The [Intel64 architecture](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture09/325462-sdm-vol-1-2abcd-3abcd.pdf) was released in 2003. Initially developed by AMD (the architecture is also known as AMD64 and was first used in the AMD Opteron processor) it was adapted by Intel from its Pentium 4 processor. The architecture is a 64-bit extension of the 32-bit x86 architecture and maintains backward compatibility with both 32-bit and 16-bit instruction sets.

The architecture consists of sixteen 64-bit general-purpose registers, eight 80-bit floating-point registers, and sixteen 128-bit registers for vector operations. Segment registers and status registers are also included. The architecture allows addressing up to 2^64 bytes of virtual memory and 2^48 bytes of physical memory, depending on the implementation. A diagram of the registers in this architecture is shown below.

![REGISTERS](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture09/Intel64_registers.png)

Backward compatibility allows registers to be accessed in 32-bit, 16-bit, and 8-bit modes. General-purpose registers can be accessed as 64-bit registers using the names RAX, RBX, RCX, RDX, RBP, RSI, RDI, RSP, R8, R9, R10, R11, R12, R13, R14, and R15. The least significant 32 bits of these registers can be used as 32-bit registers named EAX, EBX, ECX, EDX, EBP, ESI, EDI, ESP, R8D, R9D, R10D, R11D, R12D, R13D, R14D, and R15D. Similarly, the 16 least significant bits can be used as 16-bit registers named AX, BX, CX, DX, BP, SI, DI, SP, R8W, R9W, R10W, R11W, R12W, R13W, R14W, and R15W. The 8 least significant bits of the general-purpose registers can be used as AL, BL, CL, DL, BPL, SIL, DIL, SPL, R8B, R9B, R10B, R11B, R12B, R13B, R14B, and R15B. For compatibility with the 16-bit instruction set, the registers AH, BH, CH, and DH, which denote bits 8 through 15 of the RAX, RBX, RCX, and RDX registers, are also accepted.

The extended functionality registers can be used as 64-bit registers (MMX0 to MMX7) or as 80-bit registers (FPR0 to FPR7). Floating-point instructions are executed in these registers. These registers can support different extended instruction sets, known as SSE1, SSE2, SSE3, and SSE4, which have been added over the different evolutions of the X86 family of processors. The extended instruction set also uses the sixteen 128-bit registers to perform SIMD (Single Instruction Multiple Data) instructions on packed data, which accelerates vector instructions. Recent versions of the architecture have added 256-bit registers called YMM and 512-bit registers called ZMM.

The URIUM language does not support floating-point data types or extended type instructions. Its basic data types (_int_, _char_, and _boolean_) are stored in 32 bits, and references (values of _out_ variables) occupy 64 bits on this architecture. Therefore, the URIUM compiler uses only general-purpose registers in its 32- and 64-bit versions.

