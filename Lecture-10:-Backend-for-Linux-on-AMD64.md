![head](https://github.com/fran-moreno-velo/urium/blob/main/wiki/head.jpg)

# Lecture 10: Backend for Linux on AMD64

***

## Goals

* Describe the GNU Assembler.
* Describe the assembly code generation process.
* Describe the assembly code prepared for native libraries.
* Describe the URIUM compilation process on the Linux platform.

## Source code

The code for this lecture is as follows:

* [Access to code](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture10/Lecture10.rar)

## The GNU assembler for AMD64 architecture

The URIUM compiler backend for Linux on AMD64 architecture uses the GNU assembler. This assembler is part of the _GNU Binutils_ package and is used as the default backend for the _GNU Compiler Collection_ (GCC). In the Linux shell, this assembler is accessed with the **as** command. This command takes AT&T syntax assembler files as input and generates object files as output. To obtain the final executable file, the object files must be linked with the **ld** command.

In this syntax, register names are prefixed with a '%' character, and constant values are prefixed with a '$' character. The destination address is written to the right of the instruction. For example, to copy the value of the EAX register to the EBX register, the following instruction is used.

```
movl   %eax,   %ebx
```

Indirect addressing is indicated by the offset followed by the base register in parentheses. For example, the following instruction loads the 32-bit value located at the position stored in RSP plus a 16-byte offset into the EAX register.

```
movl  16(%rsp),  %eax
```

The data size is included in the instruction name as a suffix. For example, the **mov** instruction is written **movb** to move 8-bit data, **movew** to move 16-bit data, **movl** to move 32-bit data, and **movq** to move 64-bit data.

The data section is indicated by the ".data" directive. This section describes the contents of the application's static memory, including global constants and variables. The format for defining these variables consists of an identifier, followed by the data type and the sequence of values assigned to the definition. The formats used can be **.byte** (byte), **.hword** (16 bits), **.word** (32 bits), **.quad** (64 bits), **.ascii** (string) and **.asciz** (null-terminated string). For example, the following statement declares a vector of 32-bit integers with the values 1 through 5.

```
my_vector:    .word  1, 2, 3, 4, 5
```

The variable identifier with the '$' prefix allows you to obtain the base address where its value is stored. For example, the following instruction stores the memory address of the variable _my\_vector_ in the RAX register.

```
movq $my_vector, %rax
```

Constants are defined by their identifier, followed by '=' and the value. For example, the following declaration sets the constant _vlength_ to 256.

```
vlength = 0xFF
```

The procedure code is described in the ".code" section. The RSP register is used as the stack pointer, while the RBP register is used as the frame pointer (i.e., the base address of the procedure's activation record). The code for each procedure has the following structure. 

![Access to code](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture10/procedure_assembler.png)

Compiling an assembler file (e.g. _App.s_) is done using the following shell commands.

```
as -o App.o  App.s

ld -o App   App.o
```

## The assembly code representation

The URIUM compiler backend dedicated to generating assembly code for Linux on AMD64 architecture is located in the **urium.linux\_amd64** package. The processor registers are described in the **urium.linux\_amd64.registers** package. The following classes have been defined to describe these registers:

* _**Register**_: Class that describes a register for the AMD64 architecture. The class contains a field with the register code, as well as the _getName()_ method, which returns the name of the register used in the assembly code, and the _getSize()_ method, which returns the register size.

* _**RegisterConstants**_: Interface that defines the codes used to identify AMD64 architecture registers and the codes to denote register sizes.

* _**RegisterSet**_: Class that displays the AMD64 architecture's register set. The class contains a static field for each register and the _To32Bits()_ and _To64Bits()_ methods to obtain a register representation with a different size.

* _**OffsetRegister**_: Auxiliary class that describes an indirect addressing, that is, a displacement over the content of a register.

The AMD64 instructions are defined in the **urium.linux_amd64.instructions** package. The classes used to represent this assembly code are described below.

* _**InstructionSet**_: This is an interface that defines the codes associated with the AMD64 assembler instructions used in the URIUM compiler.

* _**Instruction**_: Abstract class that describes an instruction for the AMD64 architecture. Instruction subclasses differ in how they address data.

* _**LabelInstruction**_: Describes an AMD64 instruction with an address corresponding to a label. Typically, it represents jumps.

* _**RRInstruction**_: Describes an AMD64 instruction that requires a source and a target register.

* _**RInstruction**_: Describes an AMD64 instruction that requires a single register.

* _**RIInstruction**_: Describes a two-address AMD64 instruction with direct (a register) and immediate (a value) addressing. For example, the addition of a value to a register.

* _**RDRInstruction**_: Describes an AMD64 instruction where the source uses indirect addressing (an offset over a register value) and the target uses direct addressing (a register). For example, a MOVL instruction to load a value from memory.

* _**DRRInstruction**_: Describes an AMD64 instruction where the source uses direct addressing (a register) and the target uses indirect addressing (an offset over a register value). For example, a MOVL instruction for storing a value in memory.

* _**NInstruction**_: Describes an AMD64 instruction that does not require any address.

* _**InstructionFactory**_: Class containing a set of static methods for creating AMD64 instructions. Only the instructions required by the URIUM compiler have been included.

## Assembly code generation

In addition to the classes dedicated to representing the AMD64 assembly code, the **urium.linux_amd64** package contains two classes dedicated to generating the assembly code: **LinuxAmd64LibraryAssembler** and **LinuxAmd64ProcedureAssembler**.

The **urium.linux_amd64.LinuxAmd64LibraryAssembler** class encapsulates the assembly code generated for the URIUM library. The class contains a list of **LinuxAmd64ProcedureAssembler** objects containing the generated assembly code for each procedure. The constructor receives a **LibraryCodification** object with the description of the intermediate code and constructs **LinuxAmd64ProcedureAssembler** objects from the corresponding **ProcedureCodification** objects (which contain the intermediate code for each procedure). The class contains the _generateFile()_ method that generates the assembly file (with a ".s" extension) associated with the library.

The **urium.linux_amd64.LinuxAmd64ProcedureAssembler** class translates intermediate code into assembly code for a procedure. The class contains the fields _label_ (the initial label of the method), _size_ (the size in bytes of the procedure's activation record), _callstack_ (the stack that stores the size of the memory reserved for the arguments of each procedure call), and _list_ (which stores the list of assembly instructions associated with the procedure). The _createFrameIntel64()_ method calculates the position of each variable in the procedure's activation record. On the Intel64 architecture, URIUM's basic types are stored in 32 bits, and references are stored in 64 bits. The class's essential method is _createAssembler()_, which receives the description of the procedure in intermediate code (**ProcedureCodification**) as input and generates the list of instructions in assembly. First, the procedure's input code is generated. Next, each instruction is traversed in intermediate code and translated into assembly code. Finally, the procedure's output code is generated. The _createAssembler()_ method is responsible for translating intermediate code instructions into assembly code instructions. Each type of intermediate code instruction has a corresponding _translate...()_ method that generates the associated assembly code.

The various URIUM compiler backends store all local and temporary variables, as well as procedure call arguments, in stack memory. Typically, an intermediate code instruction is translated into a set of AMD64 assembler instructions that: (1) load the operand values into the processor registers (usually in the %eax and %ebx registers); (2) execute the equivalent assembler instruction (usually storing the result in the %eax register); and (3) copy the result to stack memory. To solve steps (1) and (3), the _translateLoadIntValue()_ and _translateStoreIntValue()_ methods are used. These methods are described below.

* _**translateLoadIntValue()**_: Generates assembler instructions to load a value into a processor register. The function takes into account the different addressing options for the value. If it is an immediate address (the value is a literal), _translateLoadIntLiteral()_ is executed. If it is a direct address (the value is in a register or on the stack), _translateLoadIntWithDirectAddressing()_ is executed. If it is an indirect address (the value is an out variable), _translateLoadIntWithIndirectAddressing()_ is executed.

* _**translateLoadIntLiteral()**_: Generates assembler instructions to assign a constant value (a literal) to a register. To do this, it uses a **movl** instruction with immediate addressing.

* _**translateLoadIntWithDirectAddressing()**_: Generates instructions to load the value of a basic type variable. If the variable is stored on the stack, the **movl** instruction with direct addressing is used. If it is already stored in a register, the value does not need to be loaded.

* _**translateLoadIntWithIndirectAddressing()**_: Generates the instructions to load the value of an out variable (a reference). If the reference is stored in a register, a **movl** instruction with direct addressing is used. If the reference is stored on the stack, the value must first be loaded into a register (using a **movq** instruction to a 64-bit register) and then a **movl** instruction with direct addressing is performed from that register.

* _**translateStoreIntValue()**_: Generates instructions for storing a value contained in a register to a variable. In this case, we can find two types of addressing: direct and indirect. In the first case, the _translateStoreIntWithDirectAddressing()_ method is used. In the second case, _translateStoreIntWithIndirectAddressing()_ is used.

* _**translateStoreIntWithDirectAddressing()**_: Stores the value of a register in the position assigned to a basic variable. This is achieved by using a **movl** instruction with direct addressing.

* _**translateStoreIntWithIndirectAddressing()**_: Stores the value of a register in the position assigned to an out variable. To do this, you must first obtain the reference from memory using a **movq** instruction and then execute another **movl** instruction to store the value.

Once the auxiliary functions used in steps (1) and (3) have been discussed, we will explain how each intermediate code instruction is translated into assembler, assuming that both the operands and the result are stored in processor registers.

* _**LABEL**_: Translated as a label in assembly with the same identifier.

* _**ASSIGN**_: Generates a load followed by a store.

* _**ADD**_: Uses the **addl** assembly instruction.

* _**SUB**_: Uses the **subl** assembly instruction.

* _**MUL**_: Uses the **imull** assembly instruction.

* _**DIV**_: Uses the **idivl** assembly instruction. The quotient of the integer division is stored in the %eax register. The **idivl** instruction performs a 64-bit integer division where the dividend is stored in registers %edx:%eax, so a **cltd** instruction is added to sign-extends %eax to %edx:%eax.

* _**MOD**_: Uses the **idivl** assembly instruction with **cltd** to sign-extend %eax to %edx:%eax. The remainder of the integer division is stored in the edx register.

* _**INV**_: To generate a sign change, the **negl** assembly instruction is used.

* _**AND**_: Logical conjunction is calculated with the **andl** instruction.

* _**OR**_: Logical disjunction is calculated with the **orl** instruction.

* _**NOT**_: Logical negation is generated by an **xorl** instruction with a constant value of 1.

* _**JMPEQ**_: The equality-based conditional jump is generated with the **cmpl** instruction followed by a **je** instruction.

* _**JMPNE**_: The inequality-based conditional jump is generated with the **cmpl** instruction followed by a **jne** instruction.

* _**JMPGT**_: For the "greater than" conditional jump, the **cmpl** instruction is used, followed by a **jg** instruction.

* _**JMPGE**_: For the "greater than or equal to" conditional jump, the **cmpl** instruction is used, followed by a **jge** instruction.

* _**JMPLT**_: The "less than or equal to" conditional jump is generated by the **cmpl** instruction followed by a **jl** instruction.

* _**JMPLE**_: The "less than or equal to" conditional jump is generated by the **cmpl** instruction followed by a **jle** instruction.

* _**JUMP**_: The unconditional jump is generated with the **jmp** instruction.

* _**JMP1**_: For the jump conditional on a value being true is generated with a **cmpl** instruction using the constant value 1 followed by a **je** instruction.

* _**PARAM**_: To store a call parameter, the parameter value is loaded and stored in the specified stack position with a **movl** (if it is a basic data type) or **movq** (if it is a reference) instruction.

* _**PRECALL**_: The PRECALL instruction contains two values to calculate the space needed to store the parameters for the next call. These values refer to the number of base-type parameters (which require 4 bytes) and the number of out-type parameters (which require 8 bytes). The instruction translates into subtracting the calculated size from the %rsp register (stack pointer).

* _**CALL**_: To jump to the callee procedure, the **call** instruction is executed with the label of the procedure. Upon return from the call, the %rsp register is updated, freeing up the space reserved for the call parameters.

* _**ENDP**_: The end-of-procedure instruction is translated as a jump to the procedure's return label.

* _**POINTER**_: Stores the position of a variable (its reference) as the value of another variable.
