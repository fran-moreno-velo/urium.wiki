![head](https://github.com/fran-moreno-velo/urium/blob/main/wiki/head.jpg)

# Lecture 05: Semantic analysis - Body parser


***

## Goals

* Complete the description of the two-step parsing structure of the URIUM compiler.
* Describe the URIUM compiler's semantic analyzer dedicated to extracting information from the body of procedures in the analyzed libraries.

## Source code

The code for this lecture is as follows:

* [Access to code](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture05/Lecture05.rar)

This lecture adds the **urium.parser.UriumBodyParser** class, which performs semantic parsing of procedure bodies, and modifies the **urium.UriumCompiler** class to perform this parsing on all libraries included in the symbol table.

The URIUM compiler uses a two-step structure to build the symbol table, which stores all the information analyzed for building an application. The first step, described in the previous lecture, builds the symbol table and adds the **urium.ast.struct.LibraryDeclaration** and **urium.ast.struct.Procedure** objects with the headers of the analyzed libraries. The semantic analysis stage is completed with a second step that analyzes the body of the procedures included in the URIUM source files.

The **urium.parser.UriumBodyParser** class is a modification of the **urium.parser.Parser** class in which the _parse()_ method now receives the symbol table and adds information from the procedure bodies. To perform this semantic analysis, methods have been added that perform semantic checks and semantic actions to construct the data structure to be stored in the symbol table. These new methods are described in the following sections.

## Semantic verifications

The objective of semantic analysis is to construct the _Abstract Syntax Tree_ in parallel with the syntactic verification process. To achieve this, it is necessary to include a series of auxiliary methods that verify the correctness of the semantic information obtained in the analysis. These methods are subsequently used within the semantic actions that construct the data structure. The semantic verification methods included in the **urium.parser.UriumBodyParser** class are listed below.

* _**boolean verifyReachableCode(Statement stm, BlockStatement block)**_: Checks that the statement to be added to a block is reachable.
* _**boolean verifyNonDuplicatedVariable(Token tk, SymbolTable symtab)**_: Checks that a variable is not duplicated, that is, there is no variable with the same name defined in the same scope..
* _**boolean verifyConditionType(Token tk, Expression expr)**_: Checks that a condition is a boolean expression.
* _**boolean verifyKnownVariable(Token tk, SymbolTable symtab)**_: Checks the existence of a variable in an assignment statement.
* _**boolean verifyAssignTypes(Token tk, Variable var, Expression expr)**_: Checks that the data types in an assignment statement are correct.
* _**boolean verifyKnownLibrary(Token tk, String name, SymbolTable symtab)**_: Checks the existence of a library in the symbol table.
* _**boolean verifyKnownProcedure(Token tk, CallParameters param, SymbolTable symtab)**_: Checks the existence of a procedure in the active library.
* _**boolean verifyKnownProcedure(Token tk, String procname, CallParameters param, LibraryDeclaration library)**_: Checks the existence of a public procedure in a certain library .
* _**boolean verifyBooleanTypes(Token tk, Expression exp1, Expression exp2)**_: Checks that both operands of a logical expression (AND, OR) are boolean .
* _**boolean verifyRelationTypes(Token tk, int relop, Expression exp1, Expression exp2)**_: Checks that the data types of the two operands of a relation are correct .
* _**boolean verifyBooleanType(Token tk, Expression expr)**_: Checks that an expression is of boolean type (to be able to apply NOT).
* _**boolean verifyNumericType(Token tk, Expression exp)**_: Checks that an expression is of numeric type (so that '+' and '-' can be applied). 
* _**boolean verifyNumericTypes(Token tk, Expression exp1, Expression exp2)**_: Checks that two expressions are of numeric type (so that '+', '-', '*' and '/' can be applied) . 
* _**boolean verifyIntegerTypes(Token tk, Expression exp1, Expression exp2)**_: Checks that two expressions are of integer type (so that '%' can be applied).
* _**boolean verifyIntegerValue(Token tk)**_: Checks that the value of an integer literal is correct.

