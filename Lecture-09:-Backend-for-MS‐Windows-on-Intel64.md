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

## The Intel64 assembly code representation

The URIUM compiler backend dedicated to generating assembly code for MS-Windows on Intel64 architecture is located in the **urium.win_x64** package. The processor registers are described in the **urium.win_x64.registers** package. The following classes have been defined to describe these registers:

* _**Register**_: Class that describes a register for the Intel64 architecture. The class contains a field with the register code, as well as the _getName()_ method, which returns the name of the register used in the assembly code, and the _getSize()_ method, which returns the register size.

* _**RegisterConstants**_: Interface that defines the codes used to identify Intel64 architecture registers and the codes to denote register sizes.

* _**RegisterSet**_: Class that displays the Intel64 architecture's register set. The class contains a static field for each register and the _To32Bits()_ and _To64Bits()_ methods to obtain a register representation with a different size.

* _**OffsetRegister**_: Auxiliary class that describes an indirect addressing, that is, a displacement over the content of a register.

The Intel64 instructions are defined in the **urium.win_x64.instructions** package. The classes used to represent this assembly code are described below.

* _**InstructionSet**_: This is an interface that defines the codes associated with the Intel64 assembler instructions used in the URIUM compiler.

* _**Instruction**_: Abstract class that describes an instruction for the Intel64 architecture. Instruction subclasses differ in how they address data.

* _**LabelInstruction**_: Describes an Intel64 instruction with an address corresponding to a label. Typically, it represents jumps.

* _**RRInstruction**_: Describes an Intel64 instruction that requires a source and a target register.

* _**RInstruction**_: Describes an Intel64 instruction that requires a single register.

* _**RIInstruction**_: Describes a two-address Intel64 instruction with direct (a register) and immediate (a value) addressing. For example, the addition of a value to a register.

* _**RDRInstruction**_: Describes an Intel64 instruction where the source uses indirect addressing (an offset over a register value) and the target uses direct addressing (a register). For example, a MOV instruction to load a value from memory.

* _**DRRInstruction**_: Describes an Intel64 instruction where the source uses direct addressing (a register) and the target uses indirect addressing (an offset over a register value). For example, a MOV instruction for storing a value in memory.

* _**NInstruction**_: Describes an Intel64 instruction that does not require any address.

* _**InstructionFactory**_: Class containing a set of static methods for creating Intel64 instructions. Only the instructions required by the URIUM compiler have been included.

## Assembly code generation

In addition to the classes dedicated to representing the Intel64 assembly code, the **urium.win_x64** package contains two classes dedicated to generating the assembly code: **WinX64LibraryAssembler** and **WinX64ProcedureAssembler**.

The **urium.win_x64.WinX64LibraryAssembler** class encapsulates the assembly code generated for the URIUM library. The class contains a list of **WinX64ProcedureAssembler** objects containing the generated assembly code for each procedure. The constructor receives a **LibraryCodification** object with the description of the intermediate code and constructs **WinX64ProcedureAssembler** objects from the corresponding **ProcedureCodification** objects (which contain the intermediate code for each procedure). The class contains the _generateFile()_ method that generates the assembly file (with a ".s" extension) associated with the library.

The **urium.win_x64.WinX64ProcedureAssembler** class translates intermediate code into assembly code for a procedure. The class contains the fields _label_ (the initial label of the method), _size_ (the size in bytes of the procedure's activation record), _callstack_ (the stack that stores the size of the memory reserved for the arguments of each procedure call), and _list_ (which stores the list of assembly instructions associated with the procedure). The _createFrameIntel64()_ method calculates the position of each variable in the procedure's activation record. On the Intel64 architecture, URIUM's basic types are stored in 32 bits, and references are stored in 64 bits. The class's essential method is _createAssembler()_, which receives the description of the procedure in intermediate code (**ProcedureCodification**) as input and generates the list of instructions in assembly. First, the procedure's input code is generated. Next, each instruction is traversed in intermediate code and translated into assembly code. Finally, the procedure's output code is generated. The _createAssembler()_ method is responsible for translating intermediate code instructions into assembly code instructions. Each type of intermediate code instruction has a corresponding _translate...()_ method that generates the associated assembly code.

The various URIUM compiler backends store all local and temporary variables, as well as procedure call arguments, in stack memory. Typically, an intermediate code instruction is translated into a set of Intel64 assembler instructions that: (1) load the operand values into the processor registers (usually in the **eax** and **ebx** registers); (2) execute the equivalent assembler instruction (usually storing the result in the **eax** register); and (3) copy the result to stack memory. To solve steps (1) and (3), the _translateLoadIntValue()_ and _translateStoreIntValue()_ methods are used. These methods are described below.

* _**translateLoadIntValue()**_: Generates assembler instructions to load a value into a processor register. The function takes into account the different addressing options for the value. If it is an immediate address (the value is a literal), _translateLoadIntLiteral()_ is executed. If it is a direct address (the value is in a register or on the stack), _translateLoadIntWithDirectAddressing()_ is executed. If it is an indirect address (the value is an out variable), _translateLoadIntWithIndirectAddressing()_ is executed.

* _**translateLoadIntLiteral()**_: Generates assembler instructions to assign a constant value (a literal) to a register. To do this, it uses a **mov** instruction with immediate addressing.

* _**translateLoadIntWithDirectAddressing()**_: Generates instructions to load the value of a basic type variable. If the variable is stored on the stack, the **mov** instruction with direct addressing is used. If it is already stored in a register, the value does not need to be loaded.

* _**translateLoadIntWithIndirectAddressing()**_: Generates the instructions to load the value of an out variable (a reference). If the reference is stored in a register, a **mov** instruction with direct addressing is used. If the reference is stored on the stack, the value must first be loaded into a register (using a **mov** instruction to a 64-bit register) and then a **mov** instruction with direct addressing is performed from that register.

* _**translateStoreIntValue()**_: Generates instructions for storing a value contained in a register to a variable. In this case, we can find two types of addressing: direct and indirect. In the first case, the _translateStoreIntWithDirectAddressing()_ method is used. In the second case, _translateStoreIntWithIndirectAddressing()_ is used.

* _**translateStoreIntWithDirectAddressing()**_: Stores the value of a register in the position assigned to a basic variable. This is achieved by using a **mov** instruction with direct addressing.

* _**translateStoreIntWithIndirectAddressing()**_: Stores the value of a register in the position assigned to an out variable. To do this, you must first obtain the reference from memory using a **mov** instruction and then execute another **mov** instruction to store the value.

Once the auxiliary functions used in steps (1) and (3) have been discussed, we will explain how each intermediate code instruction is translated into assembler, assuming that both the operands and the result are stored in processor registers.

* _**LABEL**_: Translated as a label in assembly with the same identifier.

* _**ASSIGN**_: Generates a load followed by a store.

* _**ADD**_: Uses the **add** assembly instruction.

* _**SUB**_: Uses the **sub** assembly instruction.

* _**MUL**_: Uses the **imul** assembly instruction.

* _**DIV**_: Uses the **idiv** assembly instruction. The quotient of the integer division is stored in the **eax** register. The **idiv** instruction performs a 64-bit integer division (registers **edx:eax**), but in URIUM the int data type is 32 bits in size. This causes a problem when dividing negative numbers. If the dividend is negative (bit 31 of **eax** = 1), the number must be extended to 64 bits (bits 0 to 31 of **edx** = 1) to obtain the correct result.

* _**MOD**_: Uses the **idiv** assembly instruction. The remainder of the integer division is stored in the **edx** register.

* _**INV**_: To generate a sign change, the **neg** assembly instruction is used.

* _**AND**_: Logical conjunction is calculated with the **and** instruction.

* _**OR**_: Logical disjunction is calculated with the **or** instruction.

* _**NOT**_: Logical negation is generated by an **xor** instruction with a constant value of 1.

* _**JMPEQ**_: The equality-based conditional jump is generated with the **cmp** instruction followed by a **je** instruction.

* _**JMPNE**_: The inequality-based conditional jump is generated with the **cmp** instruction followed by a **jne** instruction.

* _**JMPGT**_: For the "greater than" conditional jump, the **cmp** instruction is used, followed by a **jg** instruction.

* _**JMPGE**_: For the "greater than or equal to" conditional jump, the **cmp** instruction is used, followed by a **jge** instruction.

* _**JMPLT**_: The "less than or equal to" conditional jump is generated by the **cmp** instruction followed by a **jl** instruction.

* _**JMPLE**_: The "less than or equal to" conditional jump is generated by the **cmp** instruction followed by a **jle** instruction.

* _**JUMP**_: The unconditional jump is generated with the **jmp** instruction.

* _**JMP1**_: For the jump conditional on a value being true is generated with a **cmp** instruction using the constant value 1 followed by a **je** instruction.

* _**PARAM**_: To store a call parameter, the parameter value is loaded and stored in the specified stack position with a **mov** instruction.

* _**PRECALL**_: The PRECALL instruction contains two values to calculate the space needed to store the parameters for the next call. These values refer to the number of base-type parameters (which require 4 bytes) and the number of out-type parameters (which require 8 bytes). The instruction translates into subtracting the calculated size from the **rsp** register (stack pointer).

* _**CALL**_: To jump to the callee procedure, the call instruction is executed with the label of the procedure. Upon return from the call, the **rsp** register is updated, freeing up the space reserved for the call parameters.

* _**ENDP**_: The end-of-procedure instruction is translated as a jump to the procedure's return label.

* _**POINTER**_: Stores the position of a variable (its reference) as the value of another variable.

## Assembler code of the native libraries

The URIUM compiler is distributed with two native libraries that allow you to use the text console (reading and writing data to it) and access the application's input arguments (entered on the command line). The assembly code for these libraries is not generated by the compiler because it contains system calls that do not correspond to any language structure. To complete the MS-Windows backend on Intel64 architecture, it is necessary to develop the assembler for these libraries, as well as the code common to all applications defined in the _Kernel.s_ file.

The **urium.Console** library contains procedures for reading and writing data on the text console. The assembly code of this library requires the use of the operating system's _GetStdHandle_, _WriteFile_, and _ReadFile_ functions, which are located in the _kernel32.lib_ system library. The MS-Windows function calling convention establishes that the first four arguments to a function call are passed in the registers RCX, RDX, R8, and R9 (if they are floating-point values, registers XMM0 to XMM3 are used). The procedures in the **urium.Console** library first use the _GetStdHandle_ function to obtain the text console handle (code -10 obtains the read stream, and code -11 obtains the write stream), and then the _WriteFile_ or _ReadFile_ functions. The global variables _urium\_Console\_print\_char\_msg_ and _Written_ are required to use their positions as pointers in calls to these functions. The beginning of the _Console.s_ file is shown below.

```
;------------------------------------------------------------------
 ; Copyright (c) 2024, Francisco J. Moreno Velo 
 ; All rights reserved. 
 ;------------------------------------------------------------------

 extrn GetStdHandle: PROC
 extrn WriteFile: PROC
 extrn ReadFile: PROC

 .data
	urium_Console_print_char_msg db 'AB', 0
	Written db 0

 .code

 ;------------------------------------------------------------------
 ; urium_Console_print_char
 ;------------------------------------------------------------------

 urium_Console_print_char PROC
	LEA rax, [urium_Console_print_char_msg]
	MOV bl, byte ptr [rsp+8]
	MOV [rax],bl
	SUB rsp, 32
	MOV rcx, -11
	CALL GetStdHandle
	ADD rsp, 32
	SUB rsp, 48
	MOV rcx, rax
	LEA rdx, [urium_Console_print_char_msg]
	MOV r8, 1
	LEA r9, [Written]
	MOV qword ptr [rsp + 4 * 8], 0
	CALL WriteFile
	ADD rsp, 48
	RET 0
 urium_Console_print_char ENDP 
 
 ...
```

The **urium.Program** library contains procedures for accessing a program's call arguments and terminating its execution. The assembler for this library relies on accessing the global variables _urium\_Program\_argc_ and _urium\_Program\_argv_. These variables store the number of arguments entered on the command line and a list of references to the strings (list of ASCII characters) for those arguments. The beginning of the _Program.s_ file is as follows.

```
 ;------------------------------------------------------------------
 ; urium_Program_getArgCount_out_int
 ;------------------------------------------------------------------

 urium_Program_getArgCount_out_int PROC
	PUSH rbp
	SUB rsp, 32
	MOV rbp, rsp

	MOV eax, dword ptr[urium_Program_argc]
	MOV rbx, qword ptr[rbp+48]
	MOV dword ptr[rbx+0], eax

	MOV rsp, rbp
	ADD rsp, 32
	POP rbp
	RET 
 urium_Program_getArgCount_out_int ENDP 

 ...
 
```

All applications generated by the URIUM compiler begin with a common assembly code specified in the _Kernel.s_ file. This file uses the external functions _ExitProcess_ and _GetCommandLineW_ (included in the _kernel32.lib_ system library), and the _CommandLineToArgvW_ function (included in the _shell32.lib_ system library). This file defines the global variables _urium\_Program\_argc_ and _urium\_Program\_argv_ and the application entry point, indicated by the _Start_ label. The _Start_ procedure begins by reading the command line to update the values of _urium\_Program\_argc_ and _urium\_Program\_argv_. It then calls the URIUM application entry procedure (the _main()_ procedure in the _Main_ library) and, finally, calls the _ExitProcess_ function with a value of 0, indicating that the application has finished successfully. The code in the _Kernel.s_ file is as follows.

```
extrn ExitProcess: PROC   ; external functions in system libraries
 extrn GetCommandLineW: PROC 
 extrn CommandLineToArgvW: PROC

 ;------------------------------------------------------------------
 ; Program arguments
 ;------------------------------------------------------------------

 .data

	urium_Program_argc dd 0
	urium_Program_argv dq 0

 ;------------------------------------------------------------------
 ; Standard startup code
 ; Save the program arguments: 'argc' and 'argv'
 ; Invoke the procedure "Main.main"
 ;------------------------------------------------------------------

 .code

 Start PROC
	PUSH rbp
	SUB rsp, 32
	MOV rbp, rsp

	CALL GetCommandLineW
	SUB rsp, 32
	MOV rcx, rax
	LEA rdx, dword ptr[rsp+0]
	CALL CommandLineToArgvW
	MOV ebx, dword ptr[rsp+0]
	ADD rsp, 32
	MOV dword ptr[urium_Program_argc], ebx
	MOV qword ptr[urium_Program_argv], rax

	CALL Main_main
	MOV rcx, 0
	CALL ExitProcess

	MOV rsp, rbp
	ADD rsp, 32
	POP rbp
	RET
 Start ENDP
```

## The URIUM compilation process

The URIUM compiler is distributed with two native libraries called **urium.Console** and **urium.Program**. The URIUM language definitions for these libraries are located in the _/include_ directory within the examples section, and the assembly code version for MS-Windows on Intel64 architecture is located in the _/libWinX64_ directory.

To include the MS-Windows backend on Intel64, the **urium.UriumCompiler** and **urium.UriumCompilerOptions** classes had to be modified. The changes are as follows.

* _**UriumCompilerOptions**_: The back_end field has been included to select the compiled platform, and the NONE_MIPS32 and WIN_X64 constants have been defined as possible values. The _includeDir_ vector has also been included to store the search directories for imported libraries, and the _libDir_ vector to store the search directories for the native library assembly files. The _output_ field stores the desired name for the compiler's output file.

* _**UriumCompiler**_: Methods that execute the MS-Windows backend have been added. After the analysis phase and intermediate code generation are completed, the selected backend is executed. The _backendWinX64()_ method creates the '.s' file with the chosen name (the default is '_Application.s_'), copies the contents of the _Kernel.s_ file, and concatenates the assembler files of the libraries that make up the application. In the case of native libraries, the contents of the existing files are simply copied. Regular libraries are translated into assembler and added to the output file.

The compilation process consists of running the _uriumc.jar_ file in the application's root directory. This directory should have a '_Main.ur_' file containing the application's main library, which should have a _main()_ procedure indicating the entry point. The command line is as follows.

```
java -jar uriumc.jar options
```

The supported options are as follows:

* **-I dir_name**: Add a source file search directory.

* **-L dir_name**: Add a search directory for '.s' files.

* **-o name**: Sets the name of the executable to generate.

* **-v**: Verbose mode. Generates files with intermediate code.

* **-none_mips32**: Select the backend to generate MIPS32 assembler on the QtSpim simulator.

* **-win_x64**: Select the backend to generate an MS-Windows executable on Intel64 architecture.

The _/examples_ directory contains a folder named _/Compilation\_scripts/WinX64\_compilation_ that contains the files needed to compile. The '_Compile.bat_' file contains the compilation script, selecting the include directories. The '_Link.bat_' file contains the script with the _ml64_ execution command. For this script to work correctly, the _ml64_ path must be selected in each case. The directory also contains the _kernel32.lib_ and _shell32.lib_ files. To compile an application, the easiest way is to copy all the files from the _/WinX64\_compilation_ directory to the application root directory and execute the scripts.

## Examples

The code for this lecture includes the _/examples_ directory with several example applications written in URIUM. This directory also contains the _/include_ folder with the source files for the native libraries, the _/libNoneMips32_ folder with the MIPS32 assembler files for the native libraries, the _/libWinX64_ folder with the Intel64 assembler files for the native libraries, and the _/Compilation\_scripts_ folder with script files to compile the examples with the MIPS32 backend simulated with QtSpim and with the MS-Windows backend on the Intel64 architecture.

For example, the _0.1\_Argument\_analysis_ directory contains a URIUM application that analyzes call arguments and, if they are numbers, computes the minimum, maximum, and average values of these arguments. The source code contained in the _Main.ur_ file is as follows.

```
import urium.Console as Console;
 import urium.Program as Program;

 /**
 * Application using external arguments
 */
 library Main {

  /**
   * Application start procedure
   */
   public proc main() {
     int argc;
     Program.getArgCount(out argc);

     int index = 0;
     int arg;
     int count = 0;
     int min = -1;
     int max = -1;
     int acc = 0;
     while(index < argc)
     {
       Program.getIntArg(index,out arg);
       if(arg >= 0)
       {
         count = count + 1;
         if(arg < min || min < 0) min = arg;
         if(arg > max) max = arg;
         acc = acc + arg;
       }
       index = index +1;
     }

     printCount(count);
     printMin(min);
     printMax(max);
     printMean(acc/count);
   }

   /**
    * Writes the argument count
    */
   private proc printCount(int count)
   {
     Console.print('c');
     Console.print('o');
     Console.print('u');
     Console.print('n');
     Console.print('t');
     Console.print('=');
     Console.print(count);
     Console.print('\n');
   }

   /**
    * Writes the argument minimum
    */
   private proc printMin(int min)
   {
     Console.print('m');
     Console.print('i');
     Console.print('n');
     Console.print('=');
     Console.print(min);
     Console.print('\n');
   }

   /**
    * Writes the argument maximum
    */
   private proc printMax(int max)
   {
     Console.print('m');
     Console.print('a');
     Console.print('x');
     Console.print('=');
     Console.print(max);
     Console.print('\n');
   }

   /**
    * Writes the argument mean
    */
   private proc printMean(int mean)
   {
     Console.print('m');
     Console.print('e');
     Console.print('a');
     Console.print('n');
     Console.print('=');
     Console.print(mean);
     Console.print('\n');
   }
 }
```

After copying the files from the _/WinX64\_compilation_ folder to the _0.1\_Argument\_analysis_ example directory, the compilation, linking and execution processes can be performed.

The compilation script launches the URIUM compiler with the options **-win_x64** (MS-Windows backend on Intel64), **-I ../include** (native library source files folder), **-L ../libWinX64** (native library assembler files folder) and **-o App** (name of the executable file to generate).

![COMPILE SCRIPT](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture09/compile_script.png)

The linking script runs the _ml64_ assembler on the _App.s_ file with the link options _/subsystem:console_ (console execution environment), _/defaultlib:kernel32.lib_ (add the _kernel32.lib_ library as a source for external functions), _/defaultlib:shell32.lib_ (add the _shell32.lib_ library as a source for external functions) and _/entry:Start_ (define the Start label as the entry point for the application code).

![LINK SCRIPT](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture09/link_script.png)

Once the _App.exe_ executable has been generated, a test can be performed using the values "10 20 30 40 50" as command line arguments and obtaining the number of arguments, the minimum, maximum and average values as shown in the image.

![EXECUTE SCRIPT](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture09/execute_script.png)
