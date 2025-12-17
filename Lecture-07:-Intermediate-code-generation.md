![head](https://github.com/fran-moreno-velo/urium/blob/main/wiki/head.jpg)

# Lecture 07: Intermediate code generation


***

## Goals

* Describe the URIUM compiler's intermediate code instructions.
* Describe the intermediate code generation process in the URIUM compiler.

## Source code

The code for this lecture is as follows:

* [Access to code](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/Lecture07.rar)

The classes related with the intermediate code generation in the URIUM compiler are contained in the **urium.code** package.

## Intermediate code in the URIUM compiler

The URIUM compiler uses its own intermediate code consisting of a total of 24 instructions. It's a three-adress code where addresses are stored in the _target_, _source1_, and _source2_ fields. The instructions used are as follows:

* LABEL

    Describes a label that can be jumped to. The _target_ field stores the label's identifier.

* ASSIGN

    Describes an assignment statement. The _target_ field stores a reference to the target variable, and the _source1_ field stores the source of the assignment, which can be a reference to a variable or a constant value (a literal).

* ADD

    Describes an addition instruction. The _target_ field stores the reference to the destination variable, and the _source1_ and _source2_ fields store the operands.

* SUB

    Describes a subtraction instruction. The _target_ field stores the reference to the destination variable, and the _source1_ and _source2_ fields store the operands.

* MUL

    Describes a multiplication instruction. The _target_ field stores the reference to the destination variable, and the _source1_ and _source2_ fields store the operands.

* DIV

    Describes a division instruction. The _target_ field stores the reference to the destination variable, and the _source1_ and _source2_ fields store the operands.

* MOD

    Describes an instruction that computes the remainder of an integer division. The _target_ field stores the reference to the destination variable, and the _source1_ and _source2_ fields store the operands.

* INV

    Describes a sign change instruction. The _target_ field stores the reference to the target variable, and the _source1_ field stores the operand.

* AND

    Describes a logical conjunction (and) instruction. The _target_ field stores the reference to the destination variable, and the _source1_ and _source2_ fields store the operands.

* OR

    Describes a logical disjunction (or) instruction. The _target_ field stores the reference to the destination variable, and the _source1_ and _source2_ fields store the operands.

* NOT

    Describes a logical negation (not) instruction. The _target_ field stores the reference to the destination variable, and the _source1_ field stores the operand.

* JUMP

    Describes an unconditional jump instruction. The _target_ field stores the jump label identifier.

* JMPEQ

    Describes a jump instruction conditional on equality between the operands. The _target_ field stores the jump label. The _source1_ and _source2_ fields contain references to the data to be compared. If _source1_ is equal to _source2_, the jump occurs.

* JMPNE

    Describes a jump instruction conditional on unequality between the operands. The _target_ field stores the jump label. The _source1_ and _source2_ fields contain references to the data to be compared. If _source1_ is different from _source2_, the jump occurs.

* JMPGT

    Describes a jump instruction conditional on a "greater than" comparison. The _target_ field stores the jump label. The _source1_ and _source2_ fields contain references to the data to be compared. If _source1_ is greater than _source2_, the jump occurs.

* JMPGE

    Describes a jump instruction conditional on a "greater than or equal" comparison. The _target_ field stores the jump label. The _source1_ and _source2_ fields contain references to the data to be compared. If _source1_ is greater than or equal to _source2_, the jump occurs.

* JMPLT

    Describes a jump instruction conditional on a "less than" comparison. The _target_ field stores the jump label. The _source1_ and _source2_ fields contain references to the data to be compared. If _source1_ is less than _source2_, the jump occurs.

* JMPLE

    Describes a jump instruction conditional on a "less than or equal" comparison. The _target_ field stores the jump label. The _source1_ and _source2_ fields contain references to the data to be compared. If _source1_ is less than or equal to _source2_, the jump occurs.

* JMP1

    Describes a jump instruction conditioned on a Boolean value. The _target_ field stores the jump label. The _source1_ field contains the reference to the Boolean data. If _source1_ is 1 (encoded as true), the jump will occur.

* PARAM

    Describes an instruction for storing a procedure call parameter. Before calling the procedure, the parameters must be evaluated and their values stored. The _target_ field contains the value to be stored. The _source1_ and _source2_ fields contains the parameter position in the procedure call.

* CALL

    Describes a procedure call instruction. The _target_ field contains the procedure identifier (the procedure's start label). The call parameters must be stored in advance using PARAM instructions.

* ENDP

    Describes the termination instruction for a procedure. It does not require the use of any fields.

* PRECALL

    Describes a procedure call preparation instruction. The _target_ field contains the number of basic type parameters the call will have. The _source1_ field contains the number of reference type parameters the call will have. The procedure call process begins by indicating the number of parameters for the call (PRECALL), then the parameter values are calculated and stored in their location (PARAM), and finally the call is made (CALL).

* POINTER

    Describes an instruction that obtains a reference (the address) to a variable. The _target_ field contains the destination variable. The _source1_ field contains the variable to be referenced.

## Classes used to represent intermediate code

The **urium.code** package contains the following classes dedicated to representing instructions in intermediate code:

* **urium.code.CodeConstants**

    This is an interface that defines the constants that identify the types of instructions in the intermediate code.

* **urium.code.CodeAddress**

    Abstract class that describes an address in three-address code. Addresses used in instructions can be labels, literals (constant values), and variable references.

* **urium.code.CodeLabel**

    Subclass of **CodeAddress**. Defines a label that can be used as a field in intermediate code instructions.

* **urium.code.CodeLiteral**

    Subclass of **CodeAddress**. Defines a constant value (a literal) that can be used as a field in intermediate code instructions. The constant value is stored in hexadecimal format.

* **urium.code.CodeVariable**

    Subclass of **CodeAddress**. Defines a reference to a variable that can be used as a field in intermediate code instructions. Intermediate code generation transforms variable names to avoid duplication. The original name of the variable (initially described in a **urium.ast.struct.Variable** object) is stored in the _des_ field. The new name is stored in the _name_ field. The names of variables in intermediate code are "_local_i_" (for local variables), "_arg_i_" (for arguments), and "_tmp_i_" (for temporary variables). The class also contains information needed by the assembly code generator (the position it will occupy in the activation register or the processor register in which it will be stored).

* **urium.code.CodeInstruction**

    Class that represents an instruction in intermediate code. The kind field indicates the type of instruction (one of the codes defined in **CodeConstants**). The _target_, _source1_, and _source2_ fields contain the three addresses of the instruction. The _comment_ field is used to generate a comment associated with the instruction, intended to describe it in a more interpretable format.

* **urium.code.CodeInstructionList**

    Describes a list of instructions. This class eases the generation of intermediate code by developing the concatenation of instruction lists or adding new instructions to the list.

## Intermediate code generation

The URIUM compiler's semantic analyzer generates a **urium.ast.struct.LibraryDeclaration** class that stores all recognized information in a source file written in this language. The goal of the intermediate code generator is to transform this representation into a new representation based on intermediate code instructions. The result of the generation will be a new **urium.code.LibraryCodification** object.

The **urium.code.LibraryCodification** class contains the fields _name_, which stores the name of the library, _imported_, which contains the list of imported libraries, and _procedure_, which stores a representation of the procedures that have already been transformed into intermediate code. In addition to the _get..()_ methods, the class contains the _print()_ method, which generates a description of the intermediate code to a file.

The **urium.code.ProcedureCodification** class describes the intermediate code associated with a procedure in a library written in URIUM. The _label_ field stores the label that identifies the procedure and is placed as the initial label in the code. The _labelcount_ and _tmpcount_ fields are counters used to generate label names and temporary variables when generating the code. The _arg_ and _var_ fields contain references to the function's arguments and variables (local and temporary). The _astvar_ field maintains the description of variables contained in the abstract syntax tree. This list is maintained to locate the **CodeVariable** object associated with each **Variable** object in the abstract syntax tree. Finally, the _list_ field contains the list of instructions that the procedure executes in intermediate code. In addition to the _get..()_ methods, the class contains the _print()_ method, which generates a representation of the function on a file.

Intermediate code generation is performed in the private methods of the **urium.code.ProcedureCodification** class. The class contains several methods dedicated to generating intermediate code associated with the different structures of the abstract syntax tree. These methods include generic methods for generating code associated with a statement, an expression, and a condition. The _generateCodeOfStatement()_ method obtains the code associated with a statement in the form of a **CodeInstructionList** object. The _generateCodeForExpression()_ method stores the code associated with an expression in the _codelist_ parameter and returns a reference to the variable that stores the result of the expression. The _generateCodeForCondition()_ method obtains the code associated with a condition and requires the _LabelTrue_ and _LabelFalse_ labels to be passed as arguments to the call.

To enable the compiler to generate intermediate code files, the **urium.UriumCompiler** class has been modified. A new _createCodeFiles()_ method has been added to this class, which generates the intermediate code associated with the various libraries analyzed during the compilation process.

## Code structures

Intermediate code generation iterates through the instructions of each procedure (**Statement** objects defined in the body of the **Procedure** objects), generating a translation of these instructions into intermediate code (**CodeInstructionList**). Performing this translation sometimes requires creating new jump labels (calls to the _getNewLabel()_ method) or new temporary variables (calls to _getNewTemp()_). The structure of the intermediate code generated as a translation of the different instructions, expressions, and conditions used in URIUM is described below.

* Code structure that develops the IF-THEN statement

    ![IF](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-01.png)

* Code structure that develops the IF-THEN-ELSE statement

    ![IF-THEN-ELSE](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-02.png)

* Code structure that develops the WHILE statement

    ![WHILE](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-03.png)

* Code structure that develops the ENDP statement

    ![ENDP](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-04.png)

* Code structure that develops the ASSIGNMENT statement

    ![ASSIGN](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-05.png)

* Code structure that develops a procedure call statement

    ![CALL](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-06.png)

    The PRECALL instruction allocates memory for the call's arguments. Each argument must generate the code associated with computing its value and a PARAM instruction. The CALL instruction contains the start label of the called procedure.

* Code structure that develops a LITERAL expression (of type int, char or boolean)

    ![LITERAL](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-07.png)

* Code structure that develops a BOOLEAN expression

    ![BOOLEAN](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-08.png)

* Code structure that develops a unary arithmetic expression (a sign change)

    ![INV](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-09.png)

* Code structure that develops a binary arithmetic expression

    ![BINARY](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-10.png)

    The OP instruction can be ADD, SUB, MUL, DIV or MOD.

* Code structure that develops a reference to a variable

    ![VAR](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-11.png)

* Code structure that develops a reference to address of a variable

    ![OUT VAR](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-19.png)

* Code structure that develops a condition formed by the literal TRUE

    ![TRUE](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-12.png)

* Code structure that develops a condition formed by the literal FALSE

    ![FALSE](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-13.png)

* Code structure that develops a condition formed by the negation of another condition

    ![NOT](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-14.png)

* Code structure that develops a condition formed by the AND operation between two conditions

    ![AND](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-15.png)

* Code structure that develops a condition formed by the OR operation between two conditions

    ![OR](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-16.png)

* Code structure that develops a condition formed by the comparison between two expressions

    ![COND](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-17.png)

    The OP instruction can be one of JMPEQ, JMPNE, JMPGT, JMPGE, JMPLT or JMPLE.

* Code structure that develops a condition formed by a Boolean expression

    ![BOOL](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture07/lecture07-18.png)

## Examples

The source code for this lecture includes the '_examples_' directory with several examples of applications programmed in URIUM. The '_Compilation\_scripts_' subdirectory includes the compiler ('_urimc.jar_') and a script file ('_compile.bat_') with the execution command. To run the compilation, copy these two files to the application directory and run the script.

For example, the '3+2' directory contains an application written in URIUM. The contents of the '_Main.ur_' file are as follows.

```
 import urium.Console as Console;

 /**
  * Application that shows the result of a sum
  */
 library Main {

 /**
  * Application start procedure
  */
 public proc main() {
   int a=3;
   int b=2;
   int c= a+b;

   Console.print(a);
   Console.print(' ');
   Console.print('+');
   Console.print(' ');
   Console.print(b);
   Console.print(' ');
   Console.print('=');
   Console.print(' ');
   Console.print(c);
 }
}     
```

The compiler generates the intermediate code file '_Main.code_' with the following content:

```         
; %%%%%%%%%%%%%%%
; Main.main
; %%%%%%%%%%%%%%%
Main.main:
assign tmp_0, 0x3                              ; tmp_0 <- 3
assign local_0, tmp_0                          ; a <- tmp_0
assign tmp_1, 0x2                              ; tmp_1 <- 2
assign local_1, tmp_1                          ; b <- tmp_1
add tmp_2, local_0, local_1                    ; tmp_2 <- a + b
assign local_2, tmp_2                          ; c <- tmp_2
precall 0x4, 0x0
param local_0, 0x0, 0x0                        ; param[0] <- a
call urium.Console.print.int                   ; urium.Console.print.int()
precall 0x4, 0x0
assign tmp_3, 0x20                             ; tmp_3 <- 32
param tmp_3, 0x0, 0x0                          ; param[0] <- tmp_3
call urium.Console.print.char                  ; urium.Console.print.char()
precall 0x4, 0x0
assign tmp_4, 0x2b                             ; tmp_4 <- 43
param tmp_4, 0x0, 0x0                          ; param[0] <- tmp_4
call urium.Console.print.char                  ; urium.Console.print.char()
precall 0x4, 0x0
assign tmp_5, 0x20                             ; tmp_5 <- 32
param tmp_5, 0x0, 0x0                          ; param[0] <- tmp_5
call urium.Console.print.char                  ; urium.Console.print.char()
precall 0x4, 0x0
param local_1, 0x0, 0x0                        ; param[0] <- b
call urium.Console.print.int                   ; urium.Console.print.int()
precall 0x4, 0x0
assign tmp_6, 0x20                             ; tmp_6 <- 32
param tmp_6, 0x0, 0x0                          ; param[0] <- tmp_6
call urium.Console.print.char                  ; urium.Console.print.char()
precall 0x4, 0x0
assign tmp_7, 0x3d                             ; tmp_7 <- 61
param tmp_7, 0x0, 0x0                          ; param[0] <- tmp_7
call urium.Console.print.char                  ; urium.Console.print.char()
precall 0x4, 0x0
assign tmp_8, 0x20                             ; tmp_8 <- 32
param tmp_8, 0x0, 0x0                          ; param[0] <- tmp_8
call urium.Console.print.char                  ; urium.Console.print.char()
precall 0x4, 0x0
param local_2, 0x0, 0x0                        ; param[0] <- c
call urium.Console.print.int                   ; urium.Console.print.int()
;
;

```