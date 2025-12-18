![head](https://github.com/fran-moreno-velo/urium/blob/main/wiki/head.jpg)

# Lecture 11: Backend for RISC-V simulator


***

## Goals

* Describe the general characteristics of the RISC-V processor.
* Describe the RARS simulator.
* Describe the assembly code generation process.
* Describe the assembly code prepared for native libraries.
* Describe the URIUM compilation process on RARS platform.

## Source code

The code for this lecture is as follows:

* [Access to code](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture11/Lecture11.rar)

## The RISC-V architecture

![RISC-V logo](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture11/RISC-V_Horizontal_Color.png)

RISC-V is an open-source hardware architecture that defines a RISC-like instruction set for microprocessor operation. The project began in 2010 at the[ University of California, Berkeley](https://www.berkeley.edu/). Its open design allows any manufacturer to build processors based on this architecture without licensing costs. RISC-V development is currently the responsibility of the [RISC-V International](https://riscv.org/) consortium.

RISC-V has achieved growing importance in the processor market thanks to its open, modular, and license-free nature, which has enabled rapid adoption by companies, research centers, and hardware manufacturers worldwide. Unlike proprietary architectures, RISC-V offers a flexible platform that fosters innovation, reduces development costs, and avoids vendor lock-in. This openness has driven its use in a wide range of sectors, from embedded devices and IoT systems to supercomputing and industrial applications, establishing it as a strategic alternative to traditional architectures such as ARM or x86.

The architecture is based on standardized variants for 32-bit, 64-bit, and 128-bit processors. Based on this basic definition, manufacturers can add additional functionality, which has also been standardized as extensions. Thus, a manufacturer can create a RISCV processor defined as RV32IMAFD, indicating that it is a processor based on the 32-bit RISCV architecture with integer multiplication and division instructions, atomic instructions, and a floating-point unit for single- and double-precision data.

![RISC-V extensions](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture11/riscv_extensions.png)

The RSICV architecture uses a general-purpose unit consisting of 32 registers (32-bit, 64-bit, or 128-bit depending on the variant). The registers are denoted as x0 to x31, but are given a mnemonic according to the Application Binary Interface specification. Register x0 contains the constant value 0. The remaining registers are free to use, but the convention establishes the standard usage of these registers. The temporary registers may be freely overwritten, but the remaining registers must be preserved across calls. It is the programmer's responsibility to guarantee the contents of these registers.

![RISC-V registers](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture11/riscv_registers.png)

