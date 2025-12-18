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

## The Intel64 assembler

The URIUM compiler backend for MS-Windows uses the 64-bit version of MASM (Microsoft Macro Assembler). This version is called _ml64_ and is distributed freely, for example with the Visual Studio development environment. The assembler instructions use the standard Intel syntax (other assemblers, such as GAS, use the AT&T syntax). In this syntax, register names are written without any prefix, and the instructions place the target address first, followed by the source address. For example, the instruction

```
mov ebx eax
```

copies the value of the EAX register to the EBX register. To introduce indirect addressing, the base register plus the offset are enclosed in brackets. It is common to also include the size of the data being referenced. For example, the instruction

```
mov eax,  dword ptr [rsp + 16]
```

represents an instruction that loads a 32-bit value located at the address stored in the RSP register plus a 16-byte offset into the EAX register. The allowed data types are **byte ptr** (8 bits), **word ptr** (16 bits), **dword ptr** (32 bits), and **qword ptr** (64 bits).

The data section is indicated by the "_.data_" directive. This section describes the contents of the application's static memory, including global constants and variables. The format for defining these variables consists of an identifier, followed by the data type and the sequence of values assigned to the definition. The formats used can be **db** (byte), **dw** (16 bits), **dd** (32 bits), and **dq** (64 bits). Values can be included in decimal, hexadecimal (starting with the prefix '0x' or ending with the letter 'h'), octal (starting with the prefix '0o' or '0q' or ending with the letter 'o' or 'q'), and binary (starting with the prefix '0b' or ending with the letter 'b'). For example, the following statement declares a vector of 32-bit integers with the values 1 through 5.

```
my_vector dd  1, 2, 3, 4, 5
```

The variable identifier allows you to obtain the base address where its value is stored. This address can be assigned to a register using the **lea** pseudo-instruction. For example, the following instruction stores the memory address of the variable _my\_vector_ in the RAX register.

```
lea rax, [my_vector]
```

Constants are defined by their identifier, followed by '**equ**' and the value. For example, the following declaration sets the constant _vlength_ to 256.

```
vlength equ 0FFh
```

The procedure code is described in the "_.code_" section. The RSP register is used as the stack pointer, while the RBP register is used as the frame pointer (i.e., the base address of the procedure's activation record). The code for each procedure has the following structure. 

![PROCEDURE ASSEMBLER](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture09/procedure_assembler.png)

In operating systems, system calls are used when a running process needs to access a resource or execute a system service. In the old DOS operating system, these system calls were translated into software interrupts using the 21h code for the **int** assembly instruction. Other operating systems running on the Intel64 architecture use the **syscall** instruction to develop system calls. MS-Windows has eliminated this form of system calls and replaced them with calls to a set of functions included in a standard library called _kernel32.lib_. Thus, to use system calls (for example, to read or write to the console), it is necessary to use these functions and link the code with the _kernel32.lib_ library. The URIUM compiler also needs to use functions from the _shell32.lib_ library to manage application arguments.

The _ml64_ assembler has several command-line options that we need to use to generate the executable from the '.s' file generated by the URIUM compiler. Linking options are entered after the _/link_ option. The _/subsystem_ option indicates how to execute the generated exe file. URIUM uses the console environment for its executables. The _/defaultlib_ option allows you to add libraries to search for external references included in the assembler. URIUM needs to link with the _kernel32.lib_ and _shell32.lib_ libraries. The _/entry_ option sets the starting address of the executable. URIUM uses the label _Start_ as the application's entry point. The command line to generate the executable from the _App.s_ assembler file is as follows.

```
ml64.exe App.s /link /subsystem:console /defaultlib:kernel32.lib /defaultlib:shell32.lib /entry:Start
```


