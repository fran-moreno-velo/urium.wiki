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

## Semantic actions

Semantic actions are methods dedicated to building the structures of the _Abstract Syntax Tree_. These methods are inserted into the syntactic verification process so that the AST is built in parallel with the syntactic analysis process. The semantic actions included in the **urium.parser.UriumBodyParser** class are listed below.

* _**void actionAddStatement(BlockStatement block, Statement stm)**_: Semantic action to add a statement to a block of statements.
* _**void actionSetProcedureBody(Token tk, BlockStatement block, SymbolTable symtab)**_: Semantic action to assign the body of a procedure.
* _**Variable actionAddDeclaration(SymbolTable symtab, DataType type,Token tid)**_: Semantic action that adds the declaration of a variable .
* _**void actionAddAssignment(BlockStatement block, Token tid, Variable var, Expression exp)**_: Semantic action that adds an assignment statement.
* _**Statement actionGetStatementFromBlock(BlockStatement block)**_: Semantic action that obtains the instruction associated with a variable declaration. If there are no initializations, it returns null. If there is only one initialization, it returns that assignment. If there is more than one (in a list of declarations), it returns the block of assignments.
* _**Statement actionIfStatement(Token tk, Expression cond, Statement thenStm, Statement elseStm)**_: Semantic action that creates an _if_ statement .
* _**Statement actionWhileStatement(Token tk, Expression cond, Statement body)**_: Semantic action that creates a _while_ statement.
* _**Statement actionEndpStatement(Token tk, SymbolTable symtab)**_: Semantic action that creates an end-of-procedure statement.
* _**Statement actionAssignStatement(Token tk, Expression exp, SymbolTable symtab)**_: Semantic action that creates an assignment statement.
* _**Statement actionCallStatement(Token tk, CallParameters param, SymbolTable symtab)**_: Semantic action that creates a call instruction to a procedure in the same library.
* _**Statement actionCallStatement(Token tid, String name,  CallParameters param, SymbolTable symtab)**_: Semantic action that creates a call instruction to a procedure in an imported library .
* _**Expression actionOrExpression(Token tk, Expression exp1, Expression exp2)**_: Semantic action that creates a binary expression that defines an OR between two expressions.
* _**Expression actionAndExpression(Token tk, Expression exp1, Expression exp2)**_: Semantic action that creates a binary expression that defines an AND between two expressions.
* _**Expression actionRelExpression(Token tk, int op, Expression exp1, Expression exp2)**_: Semantic action that creates a binary expression that defines a relation between two expressions.
* _**Expression actionUnaryExpression(Token tk, int op, Expression exp)**_: Semantic action that creates a unary expression on another expression.
* _**Expression actionSumExpression(Token tk,int op, Expression exp1, Expression exp2)**_: Semantic action that creates a binary expression in the form of addition or subtraction.
* _**Expression actionProdExpression(Token tk, int op, Expression exp1, Expression exp2)**_: Semantic action that creates a binary expression in the form of a product, division or remainder.
* _**LiteralExpression actionIntegerLiteral(Token tk)**_: Semantic action that creates a literal of integer type.
* _**Expression actionReferenceExpression(Token tid, SymbolTable symtab)**_: Semantic action that creates a reference to a variable.
* _**Expression actionVariableExpression(Token tid, SymbolTable symtab)**_: Semantic action that creates a reference to a variable.
* _**Expression actionOutParameter(Token tid, SymbolTable symtab)**_: Semantic action that creates an output parameter.

## Attributed grammar of the URIUM language

Semantic analysis requires modifying the grammar to be analyzed by incorporating attributes into the symbols in the grammar. These attributes can be inherited (if they represent information communicated to the symbol parser) or synthesized (if they represent information that the symbol constructs in parallel with its syntactic analysis). Semantic actions and checks are introduced into the syntactic rules to construct the values ​​of the synthesized attributes.

The semantic analysis of the procedure body starts from a situation in which the header information for all the libraries involved has already been analyzed and included in the symbol table. That is, this semantic analysis starts from a **SymbolTable** object containing the list of **LibraryDeclaration** objects that describe the libraries to be used. Each **LibraryDeclaration** object contains the list of **Procedure** objects that describe the procedures included in the library, but initially these **Procedure** objects have their body field set to null, that is, they do not yet contain the description of the statements for each procedure.

The aim of the body parser is to analyze a "_.ur_" file and first find which library included in the symbol table it represents. This library is assigned as the active library. From here, the parser scans the "_.ur_" file, analyzing the procedures. Each time it encounters a procedure declaration, it looks for the associated **Procedure** object. This object has already been created in the header parsing stage, although its body field must be null. The corresponding **Procedure** object is assigned as the active procedure, which means that the body to be analyzed corresponds to that procedure. Once the active procedure is assigned, the parser scans the procedure body, constructing a **BlockStatement** object containing the description of the statements in the procedure body. Finally, this **BlockStatement** object is assigned to the body field of the active procedure.

Considering the above process, most symbols in the grammar will use the **SymbolTable** object as an inherited attribute, as it contains all the information collected so far. The attributes added to each symbol are described below. The corresponding syntactic rules have been modified to incorporate calls to the semantic actions that construct the values ​​of these attributes. In some cases, where the attribute values ​​are easy to calculate, the code has been included directly in the rule instead of a call to a semantic action.

* _**CompilationUnit**_: Use the symbol table as an inherited attribute.

* _**ImportClauseList**_: It does not require inherited or synthesized attributes since all the information it provides has already been included in the header parsing stage.

* _**ImportClause**_: It does not require inherited or synthesized attributes.

* _**ContinueImportName**_:  It does not require inherited or synthesized attributes.

* _**ImportAlias**_:  It does not require inherited or synthesized attributes.

* _**UriumDecl**_: Use the symbol table as an inherited attribute.

* _**LibraryDecl**_: Use the symbol table as an inherited attribute.

* _**ContinueLibraryName**_: It does not require inherited or synthesized attributes.

* _**ProcedureList**_: Use the symbol table as an inherited attribute.

* _**NativeDecl**_: It uses the symbol table as an inherited attribute. Native libraries will not be covered since their procedures are only declared, and their body doesn't need to be processed.

* _**ContinueNativeName**_: It does not require inherited or synthesized attributes.

* _**NativeProcedureList**_: Use the symbol table as an inherited attribute.

* _**ProcedureDecl**_: It uses the symbol table as an inherited attribute. This symbol rule collects information about the procedure to be analyzed, assigns it as the active procedure, and analyzes its body.

* _**NativeProcedureDecl**_: Uses the symbol table as an inherited attribute but does not make any modifications.

* _**Access**_: It does not require inherited or synthesized attributes since the access type of the procedure (public or private) has already been recognized in the header parsing stage.

* _**ArgumentDecl**_: It uses a synthesized attribute containing the list of type codes for the procedure's arguments to be analyzed. This information is used to search for the procedure within the active library.

* _**ArgumentList**_: It uses a list of type codes as an inherited attribute and adds any new codes it recognizes.

* _**ContinueArgumentList**_:  It uses a list of type codes as an inherited attribute and adds any new codes it recognizes.

* _**Argument**_: Uses a list of type codes as an inherited attribute and adds the data type of the parsed argument to it.

* _**ArgumentType**_: Parses a data type and returns the **DataType** object as a synthesized attribute.

* _**Type**_: Parses a basic data type and returns the **DataType** object as a synthesized attribute.

* _**ProcedureBody**_: It receives the symbol table as an inherited attribute and recognizes the procedure body. To do this, it creates an empty **BlockStatement** object and sends it as an inherited attribute to the **StatementList** symbol so that it can add the procedure body instructions. Finally, it executes the semantic action _actionSetProcedureBody()_ to assign the body to the active procedure.

* _**StatementList**_: It receives the symbol table and a **BlockStatement** object as inherited attributes. The grammar of this symbol collects the **Statemen**t objects generated as attributes synthesized by the **Statement** symbol and adds them to the statement block using the _actionAddStatement()_ method.

* _**Statement**_: Receives the symbol table as an inherited attribute and generates a **Statement** object as a synthesized attribute.

* _**Decl**_: This symbol recognizes a list of variable declarations. It inherits the symbol table as an attribute. It includes the data type of the declaration, the identifier of the first variable, and its possible initialization. As semantic actions, it must add the variable declaration (_actionAddDeclaration()_) and add the possible initialization as an assignment statement enclosed in a block. It generates the block with all the assignment statements corresponding to the initializations of the declared variables as a synthesized attribute.

* _**ContinueDecl**_: Continues recognizing a list of variable declarations. It receives as inherited attributes the symbol table, the data type of the declaration, and the instruction block used to store the assignments corresponding to the initializations of the declared variables.

* _**Assignment**_: Recognizes the optional initialization of a variable in its declaration. It inherits the symbol table and generates the **Expression** object describing the initialization expression (or null if there is no initialization) as a synthesized attribute.

* _**IdStm**_: Recognizes a statement that begins with an identifier. It uses the symbol table as an inherited attribute. The grammar of this symbol takes the initial identifier and sends it as an inherited attribute to the **ContinueIdStm** symbol, returning the **Statement** object generated by this symbol as a synthesized attribute.

* _**ContinueIdStm**_: It recognizes an instruction that begins with an identifier. It uses the symbol table and the instruction's beginning identifier as inherited attributes. Three cases arise from this identifier. The first is an assignment instruction. In this case, the **Expression** object that describes the right side of the assignment is collected, and the _actionAssignStatement()_ action is executed. The second option is a call to a procedure in the same library. In this case, the **CallParameters** object that describes the call arguments is collected, and the _actionCallStatement()_ action is executed. The last possibility is a call to a procedure in an external library. In this case, the full name of the procedure and the **CallParameters** object that describes the call arguments are collected, and the corresponding _actionCallStatement()_ action is executed. In all three cases, the result of the actions is returned as a synthesized attribute of the symbol.

* _**ContinueDotId**_: This symbol recognizes a complete name consisting of identifiers separated by periods. The symbol receives the currently recognized string as a synthesized attribute and adds new dot-identifier chunks to complete the name.

* _**ProcedureCall**_: Recognizes the arguments of a procedure call. It receives the symbol table as an inherited attribute and returns a **CallParameters** object as a synthesized attribute. The grammar of this symbol consists of constructing an empty **CallParameters** object and passing it as an inherited attribute to the **ParameterList** symbol, which will add the expressions to this container object. Finally, the object is returned as a synthesized attribute.

* _**ParameterList**_: It receives as inherited attributes the symbol table and a **CallParameters** object and stores in this object the list of expressions parsed as parameters of a call. It recognizes the first expression using the **Parameter** symbol and the rest using the **ContinueParameterList** symbol.

* _**ContinueParameterList**_: Recognizes the rest of the parameters of a procedure call and stores them in the **CallParameters** object.

* _**Parameter**_: Recognizes a call parameter, which can be an expression or a reference to an output variable. It receives the symbol table as an inherited attribute and returns the representation of the parameter as a synthesized attribute.

* _**IfStm**_: Recognizes an if statement. It uses the symbol table as an inherited attribute. The grammar collects the information associated with this statement (condition, then statement, and else statement) and launches the semantic action _actionIfStatement()_, returning the **IfStatement** object as a synthesized attribute.

* _**ElseStm**_: Recognizes the optional else clause of an if statement. Uses the symbol table as an inherited attribute. Generates the **Statement** object as a synthesized attribute with the description of the else statement, or a null reference if the else clause does not appear.

* _**WhileStm**_: Recognizes a while statement. It uses the symbol table as an inherited attribute. The grammar collects the information associated with this statement (condition and loop body) and launches the semantic action _actionWhileStatement()_, returning the **WhileStatement** object as a synthesized attribute.

* _**EndpStm**_: Recognizes an end-of-procedure statement. Uses the symbol table as an inherited attribute. Launches the semantic action _actionEndpStatement()_, returning the **EndpStatement** object as a synthesized attribute.

* _**NoStm**_: Recognizes a statement with no content. Returns a null reference as a synthesized attribute.

* _**BlockStm**_: It recognizes a block of statements. It receives the symbol table as an inherited attribute. First, it must create a new variable declaration scope (_symtab.createScope()_) and an empty **BlockStatement** object to store the statements recognized in the block. It then calls the **StatementList** symbol using the **BlockStatement** object as an inherited attribute. This symbol will be responsible for entering the block's contents. Finally, the variable declaration scope is destroyed (_symtab.deleteScope()_) and the **BlockStatement** object is returned as a synthesized attribute.

* _**Expr**_: This symbol is responsible for recognizing any type of URIUM expression. It receives the symbol table as an inherited attribute and generates an **Expression** object as a synthesized attribute. Its grammar obtains a first **Expression** object as a synthesized attribute of the **AndExpr** symbol and sends it as an inherited attribute to the **ContinueExpr** symbol, which is responsible for adding any additional expressions connected by OR operators. It returns the result of the **ContinueExpr** symbol as a synthesized attribute.

* _**ContinueExpr**_: Recognizes an OR operation on a previously parsed expression. It receives the symbol table and the already recognized expression as inherited attributes. If it recognizes an OR operation with a new expression, it executes the _actionOrExpression()_ method to construct a **BinaryExpression** object describing the OR operation between the inherited expression and the recognized one. If no OR operation appears (lambda rule), it simply returns the inherited expression as a synthesized attribute.

* _**AndExpr**_: Recognizes an expression that can be composed of AND operators. It receives the symbol table as an inherited attribute and generates an **Expression** object as a synthesized attribute. First, it stores the obtained **Expression** object as a synthesized attribute of the **RelExpr** symbol and sends it as an inherited attribute to the **ContinueAndExpr** symbol, which is responsible for adding any additional expressions connected by AND operators. It returns the result of the **ContinueAndExpr** symbol as a synthesized attribute.

* _**ContinueAndExpr**_: Recognizes an AND operation on a previously parsed expression. It receives the symbol table and the already recognized expression as inherited attributes. If an AND operation is recognized, it executes the _actionAndExpression()_ method, which constructs a **BinaryExpression** object describing the AND operation between the inherited expression and the recognized one. If no AND operation appears (lambda rule), it simply returns the inherited expression as a synthesized attribute..

* _**RelExpr**_: Recognizes an expression that may include a relational operator (equal, not equal, greater than, etc.). It receives the symbol table as an inherited attribute and generates an **Expression** object as a synthesized attribute. It stores the resulting **Expression** object as a synthesized attribute of the **SumExpr** symbol and sends it as an inherited attribute to the **ContinueRelExpr** symbol, which is responsible for adding the relational operator if one exists. It returns the result of the **ContinueRelExpr** symbol as a synthesized attribute.

* _**ContinueRelExpr**_: Recognizes a possible relational operation between a previously parsed expression and a new expression. It receives the symbol table and the already recognized expression as inherited attributes. If the relational operator is recognized, it executes the _actionRelExpression()_ action, which constructs a **BinaryExpression** object describing the relational operation. If no relational operation appears (lambda rule), it simply returns the inherited expression as a synthesized attribute.

* _**RelOp**_: Recognizes a relational operator. It does not require any inherited attributes. It returns the code from the **BinaryExpression** class that describes the relational operator as a synthesized attribute..

* _**SumExpr**_: It recognizes an arithmetic expression, that is, an expression that can include addition operators. It receives the symbol table as an inherited attribute and generates an **Expression** object as a synthesized attribute. The first step is to parse a possible unary operator (a sign change, for example). It then stores the obtained **Expression** object as a synthesized attribute of the **ProdExpr** symbol and applies the unary operator to it using the semantic action _actionUnaryExpression()_. The next step is to recognize the **ContinueSumExpr** symbol by passing it the already analyzed expression as an inherited attribute. This symbol is responsible for adding possible addition or subtraction operations to expressions. Finally, it returns the result of the **ContinueSumExpr** symbol as a synthesized attribute.

* _**ContinueSumExpr**_: Recognizes a possible addition or subtraction operation between a previously parsed expression and a new expression. It receives the symbol table and the already recognized expression as inherited attributes. If it recognizes the addition or subtraction operator, it executes the _actionSumExpression()_ action, which constructs a **BinaryExpression** object describing the arithmetic operation. If no operation appears (lambda rule), it simply returns the inherited expression as a synthesized attribute.

* _**UnOp**_: Recognizes a unary operator. It does not require any inherited attributes. It returns the code from the **UnaryExpression** class that describes the operator found as a synthesized attribute.

* _**SumOp**_: Matches an addition or subtraction operator. It doesn't require any inherited attributes. It returns the code from the **BinaryExpression** class that describes the found operator as a synthesized attribute.

* _**ProdExpr**_: Recognizes an expression that can include multiplication, division, or remainder operators. It receives the symbol table as an inherited attribute and generates an Expression object as a synthesized attribute. It stores the obtained **Expression** object as a synthesized attribute of the **Factor** symbol and passes it as an inherited attribute to the **ContinueProdExpr** symbol. This symbol is responsible for adding possible multiplication or division operations between expressions. Finally, it returns the result of the **ContinueProdExpr** symbol as a synthesized attribute..

* _**ContinueProdExpr**_: Recognizes a possible multiplication or division operation between a previously parsed expression and a new expression. It receives the symbol table and the already recognized expression as inherited attributes. If it recognizes the multiplication or division operator, it executes the _actionProdExpression()_ method, which constructs a **BinaryExpression** object describing the arithmetic operation. If no operation appears (lambda rule), it simply returns the inherited expression as a synthesized attribute.

* _**ProdOp**_: Matches a multiplication, division, or remainder operator. It does not require any inherited attributes. It returns the code from the **BinaryExpression** class that describes the operator found as a synthesized attribute..

* _**Factor**_: Recognizes a factor, that is, an expression that can be a literal, a reference, or a generic expression enclosed in parentheses. It receives the symbol table as an inherited attribute and generates an **Expression** object as a synthesized attribute. If it is a literal, it returns the value returned by the **Literal** symbol as a synthesized attribute. If it is a reference, it returns the value returned by the **Reference** symbol as a synthesized attribute. If it is a generic expression enclosed in parentheses, it returns the value returned by the **Expr** symbol as a synthesized attribute.

* _**Literal**_: It recognizes a literal, that is, a constant value of a certain data type. It receives the symbol table as an inherited attribute and generates an **Expression** object as a synthesized attribute. If it recognizes an integer literal, it constructs the synthesized attribute using the semantic action _actionIntegerLiteral()_. If it is a character or **Boolean** literal, the corresponding **CharLiteralExpression** or **BooleanLiteralExpression** object is created directly.

* _**Reference**_: Recognizes a reference to a variable. It receives the symbol table as an inherited attribute and uses the semantic action _actionReferenceExpression()_ to generate a **VariableExpression** object, which it returns as a synthesized attribute.

## Examples

The source code for this lecture includes the '_examples_' directory with several examples of applications programmed in URIUM. The '_Compilation\_scripts_' subdirectory includes the compiler ('_urimc.jar_') and a script file ('_compile.bat_') with the execution command. To run the compilation, copy these two files to the application directory and run the script.

To test error handling, the directory '_0.1\_3+2\_with\_errors_' has been included with a version of the '3+2' example that includes several semantic exceptions. The code in the '_Main.ur_' file in this directory is as follows.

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
    int c = a + b;
    
    Consolee.print(a);   // ERROR: Unknown library
    Console.println();   // ERROR: Unknown procedure  
    c = a + d;           // ERROR: Unknown variable
    int cond = a < b;    // ERROR: Type mismatch
    if( cond ) {         // ERROR: Invalid condition
       Console.print(a);
    }
    int d = 12345678901234567890; // ERROR: Number out of range

    Console.print(a);   
    Console.print(' ');
    Console.print('+');
    Console.print(' ');
    Console.print(b);
    Console.print(' ');
    Console.print('=');
    Console.print(' ');
    Console.print(c);

    endp;
    Console.print('\n');  // ERROR: Unreacheable code
  }

}
```

The compiler generates the file '_UriumCompilationErrors.txt_' with the following content:

```
[File Main.ur] 7 errors found:
Parse exception at row 17, column 4.
  Unknown library.
Parse exception at row 18, column 4.
  Unknown procedure.
Parse exception at row 19, column 12.
  Unknown variable.
Parse exception at row 20, column 8.
  Type mismatch.
Parse exception at row 21, column 6.
  Non-boolean expression.
Parse exception at row 24, column 12.
  Invalid literal value.
Parse exception at row 37, column 23.
  Unreachable code.
```