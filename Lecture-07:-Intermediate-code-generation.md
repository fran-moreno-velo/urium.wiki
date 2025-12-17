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

