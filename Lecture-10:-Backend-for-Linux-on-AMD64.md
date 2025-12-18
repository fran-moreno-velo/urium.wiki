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


