![head](https://github.com/fran-moreno-velo/urium/blob/main/wiki/head.jpg)

# Lecture 03: The Abstract Syntax Tree

***

## Goals

* Describe the data structure included into the URIUM compiler to store the information parsed from a source file.

## Source code

The code in this lecture adds 26 files to the URIUM compiler, distributed in 4 new packages.

* [Access to code](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture03/Lecture03.rar)

## Package structure of the Abstract Syntax Tree

The aim of the URIUM compiler's parsing phase is to read a source file and generate a data structure that stores all the information contained in that source file. This data structure is known as an _abstract_  _syntax_ _tree_. The classes used in the URIUM compiler to develop this data structure are found in the **urium.ast** package, which in turn includes three other subpackages. These packages are described below:

* **urium.ast**: It is the root package for all classes used in the data structure. The package only contains the classes that develop the type system, which are used by many of the classes in the various subpackages.

* **urium.ast.expression**: This package contains classes dedicated to describing the different arithmetic and logical expressions included in the URIUM language.

* **urium.ast.statement**: It is the package that includes the classes that describe the different statements of the URIUM language: (_if_, _while_, _endp_, etc.).

* **urium.ast.struct**: It is the package to which the classes that describe the high-level components of the URIUM language (libraries, procedures, etc.) belong.

## The urium.ast package

The **urium.ast** package contains classes dedicated to describing the URIUM language's type system. The package consists of one interface and two classes.

* **urium.ast.Access**: It is an interface that defines the constants used to describe the two types of access included in the language: _public_ and _private_.

* **urium.ast.Type**: It is a class that describes the data types included in the URIUM language. The class also defines the constants used to identify the types, as well as a set of predefined objects to represent these data types (_int_, _char_, _boolean_, _out_ _int_, _out_ _char_, _out_ _boolean_).

* **urium.ast.TypeSystem**: This is the class that develops the methods associated with the language's type system. The methods defined in this class are as follows:

   * _**boolean isInteger(DataType type)**_: Checks that a data type is an integer.
   * _**boolean isBoolean(DataType type)**_: Checks that a data type is a boolean.
   * _**boolean isChar(DataType type)**_: Checks that a data type is a character.
   * _**boolean isNumeric(DataType type)**_:Checks that a data type is numeric.
   * _**boolean isOrderable(DataType type1, DataType type2)**_: Checks that two data types can be sorted with '>' or '<'.
   * _**boolean isComparable(DataType type1, DataType type2)**_: Checks that two data types can be compared with '=' o '!='.
   * _**boolean isAssignable(DataType type1, DataType type2)**_: Tests whether a value of data type '_type2_' can be assigned to a variable of data type '_type1_'.
   * _**boolean isReference(DataType type)**_: Checks that a data type is a reference.
   * _**DataType getReference(DataType type)**_: Gets the reference type corresponding to a basic type.
   * _**int getNumberOfBytes(DataType type)**_: Gets the size (in bytes) of the data type.

## The urium.ast.struct package

The **urium.ast.struct** package contains classes dedicated to describing the high-level components (libraries, procedures) of the URIUM language. The package consists of four classes.

* **urium.ast.struct.LibraryDeclaration**: It is the class that contains all the information collected from a source file; that is, it constitutes the root of the abstract syntax tree to be built. It consists of the following components:

   * _**name**_: This is the full name of the library, including the path to the library's source file. For example, the library described in the file '_urium/Console.ur_' is described by the name "_urium.Console_".
   * _**imported**_: It is a hashtable with the names of the different libraries imported in the file and their aliases.
   * _**procedures**_: It is a vector that stores the list of descriptions of the procedures defined in the library.
   * _**isNative**_: It is a flag to indicate that it is a native library, that is, its object code has already been generated and should not be recompiled.

    The different methods of the class are limited to accessing and editing these fields.

* **urium.ast.struct.Procedure**: Describes a procedure defined within a library. It contains the following fields::

   * _**libname**_: It is the name of the library to which the procedure belongs.
   * _**name**_: It is the name of the procedure.
   * _**access**_: It is the type of access to the procedure (_public_ or _private_).
   * _**argument**_: Contains the list of arguments for the procedure call. Each argument is an object of the **Variable** class.
   * _**localVar**_: Contains the list of local variables defined in the procedure body. Each variable is an object of the **Variable** class.
   * _**body**_: Contains the procedure's statement block. It is an object of the **urium.ast.statement.BlockStatement** class.

   Most of the class's methods are dedicated to accessing and editing these fields. Listed below are some methods with different functionality.

   * _**int[] getArgumtentTypes()**_: Gets the list of argument types. Used to verify that no two procedures have the same name and the same argument types.
   * _**boolean match(String, int[])**_: Checks if the procedure corresponds to that name and those argument types.

* **urium.ast.struct.Variable**: Contains the description of a local variable or a procedure argument. The fields of the class are as follows:

   * _**name**_: Variable name.
   * _**type**_: Data type of the variable.

* **urium.ast.struct.SymbolTable**: This is the class that develops the compiler's symbol table. The symbol table contains the set of libraries analyzed by the compiler and is responsible for identifying the library and the procedure being analyzed at any given time. For this procedure, the symbol table constructs a stack of variable declaration scopes. When an instruction in the active procedure opens a new declaration scope (for example, a block of instructions in a while statement), a new scope is stacked in this class. Scopes are represented by hash tables that store variable names and references to the associated Variable objects. The methods defined in this class are as follows:

   * _**void addLibrary(LibraryDeclaration lib)**_: Adds a library to the symbol table.
   * _**LibraryDeclaration getLibrary(String libname)**_: Search the symbol table for a library with the given name.
   * _**LibraryDeclaration getActiveLibrary()**_: Gets the active library, that is, the library that is currently being analyzed.
   * _**void setActiveLibrary(String libname)**_: Sets the active library.
   * _**LibraryDeclaration[] getLibraries()**_: Gets the list of libraries as an array.
   * _**Procedure getActiveProcedure()**_: Gets the active procedure, that is, the procedure that is currently being analyzed.
   * _**void setActiveProcedure(String name, int[] type)**_: Sets the active procedure.
   * _**void createScope()**_: Creates a new scope (a hash table) and stores it at the top of the stack.
   * _**void deleteScope()**_: Removes the scope stored at the top of the stack.
   * _**void addLocalVariable(Variable var)**_: Adds a variable declaration to the active procedure and stores it in the top-of-stack scope.
   * _**void addArgument(Variable var)**_: Adds an argument to the active procedure and stores it in the top-of-stack scope.
   * _**Variable getVariable(String name)**_: Searches for a variable with the given name in all stack scopes.
   * _**Variable getVariableInScope(String name)**_: Searches for a variable with the given name in the top-of-stack scope.

## The urium.ast.statement package

The **urium.ast.statement** package contains classes that describe the various statements in the URIUM language. The package contents are as follows:

* **urium.ast.statement.Statement**: This is an abstract class that serves as a superclass for any class that defines an statement. The class only contains the abstract method _returns()_, which must verify whether the statement always reaches an _endp_ (_end-procedure_) or not (statements that always reach an _endp_ are the _endp_ statement itself, a block of statements that finish in an _endp_, and an _if-else_ statement where both options always reach an _endp_).

* **urium.ast.statement.IfStatement**: This is the class that describes an _if_ statement. Its fields are as follows:

   * _**condition**_: Describes the condition of the if statement. It is a reference to an **Expression** object. It must be of boolean type.
   * _**thenInst**_: Describes the statement to execute when the condition is true. It is a reference to a **Statement** object.
   * _**elseInst**_: Describes the statement to execute when the condition is false. It is a reference to a **Statement** object. If the statement does not have an _else_ clause, the field must have a null reference.

   The class's methods are limited to assigning and accessing the values ​​of these fields. The _returns()_ method returns _true_ if the _thenInst_ and _elseInst_ statements reach an _endp_.

* **urium.ast.statement.WhileStatement**: This is the class that describes a _while_ statement. It consists of the following fields:

   * _**condition**_: Describes the loop's control condition. It is a reference to a **Expression** object of boolean type.
   * _**body**_: Describes the body of the loop. It is a reference to a **Statement** object.

   The methods are limited to accessing and editing field values. The _returns()_ method always returns _false_.

* **urium.ast.statement.EndpStatement**: Describes an _endp_ statement that indicates the end of the procedure. It does not contain any fields. The _returns()_ method always returns _true_.

* **urium.ast.statement.AssignStatement**: This is the class that describes an assignment statement. Its fields are:

   * _**lefthand**_: Contains the reference to the variable that appears on the left side of the assignment. It is an object of the **Variable** class.
   * _**expression**_: Represents the right-hand side of the assignment, that is, the expression that calculates the value to be assigned. It is a reference to an object of the **Expression** class. The type of the expression must match the type of the variable.

   The _returns()_ method always returns _false_. The other methods simply retrieve and assign field values.

* **urium.ast.statement.CallStatement**: Describes a procedure call statement. It consists of the following fields.

   * _**procedure**_: Contains the reference to the procedure to call.
   * _**library**_: Contains the reference to the library to which the procedure belongs
   * _**call**_: This is the list of expressions to be used as arguments to the call.

* **urium.ast.statement.BlockStatement**: It is a class that describes a block of statements. It is often used as the body of _if_ and _while_ statements. Its fields are:

   * _**list**_: Contains the list of statements in the block, that is, the list of **Statement** objects.
   * _**returns**_: It is a flag that indicates whether the statement block always reaches an _endp_. This flag is updated every time a new statement is added to the block.

   The most important method is _addStatement(Statement)_, which adds a new statement to the block and updates the returns flag. The _returns()_ method gets the value of the flag.

## The urium.ast.expression package

The **urium.ast.expression** package contains classes that describe the different types of expressions supported by the URIUM language. These expressions are used as the right-hand side of assignments, as arguments in procedure calls, and as conditions in _if_ and _while_ statements. The package contents are as follows:

* **urium.ast.expression.Expression**: This is an abstract class that serves as a superclass for all classes that describe expressions. Its only field is _type_, which contains the data type of the expression.

* **urium.ast.expression.OperatorExpression**: It is an abstract class that encapsulates all expressions that represent an operation on other expressions. This class is developed by the **BinaryExpression** and **UnaryExpression** subclasses.

* **urium.ast.expression.LiteralExpression**: It is the abstract class that encapsulates all expressions that represent a literal value. This class is developed by the subclasses **BooleanLiteralExpression**, **CharLiteralExpression**, and **IntegerLiteralExpression**.

* **urium.ast.expression.ReferenceExpression**: It is an abstract class that encapsulates all expressions that represent a reference to a variable.

* **urium.ast.expression.BinaryExpression**: This class describes binary expressions, that is, expressions consisting of one operator and two operands. The class defines a series of constants to identify the different binary operators in the URIUM language: logical operators (AND and OR), arithmetic operators (PLUS, MINUS, PROD, DIV, and MOD), and comparison operators (EQ, NEQ, GT, GE, LT, and LE). The components of the class are as follows:

   * _**op**_: Binary operator code. Its value must be one of the constants defined in the class.
   * _**left**_: Left-hand operand of the expression. It is a reference to an **Expression** object.
   * _**right**_: The right-hand operand of the expression. It is a reference to an **Expression** object.

   The class's methods are the getters for these fields. The data type of the expression is passed in the constructor.

* **urium.ast.expression.UnaryExpression**: This class describes unary expressions, that is, expressions consisting of an operator and a single operand. The class defines a series of constants to identify the different unary operators in the URIUM language: the logical negation operator (NOT) and the unary arithmetic operators (PLUS and MINUS). It also includes a constant (NONE) to indicate that no unary operator is applied to the operand. The components of the class are as follows:

   * _**op**_: Unary operator code. Its value must be one of the constants defined in the class.
   * _**exp**_: Operand of the expression. It is a reference to an **Expression** object.

   The class's methods are the getters for these fields. The data type of the expression is passed in the constructor.

* **urium.ast.expression.BooleanLiteralExpression**: This class describes a boolean literal, that is, it represents the constants _true_ and _false_. Its only field is value, which stores the literal's value, and its only method is this field's getter. The class contains two constructors that allow the literal to be constructed by parsing the lexeme (the strings "_true_" and "_false_") or directly from the value. The data type of the expression is _boolean_.

* **urium.ast.expression.CharLiteralExpression**: This is the class dedicated to representing character literals. Its only field is _value_, which stores the value of the literal. The class contains two constructors: one based directly on the literal's value and another based on the lexeme. To parse the lexeme, the private method _getCharFromString(String)_ is used, which analyzes the different ways of representing a character literal defined in the URIUM language: editable characters (for example, '_a_'), non-editable characters described with the backslash (for example, '_\n_'), characters described in octal format (for example, '\071'), and characters described in Unicode format (for example, '\u007A'). The data type of the expression is _char_.

* **urium.ast.expression.IntegerLiteralExpression**: Describes integer literals. Its only field is value, which stores the literal's value, and its only method is _getValue()_, which returns the value of that field. Constructors allow objects to be created from the lexeme (e.g., "325") or directly from the value. The data type of the expression is _int_.

* **urium.ast.expression.CallParameters**: It is the only class in the package that is not a subclass of **Expression**. It describes the arguments to a procedure call, that is, the list of expressions used in the call definition. Its only field is _parameter_, which contains a list of expressions. The class's methods allow you to add expressions to the list ( _addParameter()_ ), get the list ( _getParameters()_ ), and get the data types of the expressions ( _getTypes()_ ). The latter method is used to locate the procedure version by considering the data types of the call. (The URIUM language supports procedure overloading, that is, defining procedures with the same name that differ in the data types of their arguments.)

* **urium.ast.expression.VariableExpression**: Describes an expression formed by referencing a local variable or a method argument. Its only field is _var_, which stores the reference to the **Variable** object that describes the variable. The data type of the expression corresponds to the data type of the variable.

* **urium.ast.expression.OutVariableExpression**: Describes an expression formed by referencing a variable used as an output argument in a call. That is, the address of the variable is passed in the call so that the called procedure can modify the value of the referenced variable. Its only field is _var_, which stores the reference to the **Variable** object that describes the variable. The data type of the expression is a reference to the data type of the variable.


