![head](https://github.com/fran-moreno-velo/urium/blob/main/wiki/head.jpg)

# Lecture 04: Semantic analysis - Header parser

***

## Goals

* Describe the two-step parsing structure of the URIUM compiler.
* Describe the URIUM compiler's semantic parser dedicated to extracting header information from URIUM libraries.

## Source code

The code for this lecture is as follows:

* [Access to code](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture04/Lecture04.rar)

The content consists of the **urium**, **urium.ast**, and **urium.parser** packages. The **urium** package contains the **UriumCompiler** class, which represents the main application class. The **UriumCompilerOptions** class has been added to this package. The **urium.ast** package describes the compiler's abstract syntax tree, as explained in the previous lecture. The **urium.parser** package contains the URIUM compiler parser. The **SemanticException** and **UriumHeaderParser** classes have been added since the previous lessons.

## The two-step parsing structure of the URIUM compiler

The URIUM language does not use header files that allow predeclaring the contents of a library; in other words, there are no ".h" or ".hpp" files like those used in C or C++. This makes it impossible to compile a URIUM file in a single pass. The reason is that if a single pass is performed, the compiler only knows the contents of the part of the file that has already been analyzed, but cannot know the contents of what remains to be analyzed. If a call to an unknown procedure _B()_ appears in the code of procedure _A()_, the compiler cannot know if this is an error or if procedure _B()_ is defined in the part of the file that remains to be analyzed.

The solution implemented in the URIUM compiler is to perform two passes. The first pass is performed with a parser called **UriumHeaderParser**. The aim of this first pass is to obtain the declaration of the procedures defined in the parsed file, but without parsing the body of these procedures. The result of this first pass is a **urium.ast.struct.LibraryDeclaration** data structure containing the list of procedures described in the file. These procedures are **urium.ast.struct.Procedure** objects in which the _body_ field is left empty, that is, the list of procedure instructions is not included. The main class, **UriumCompiler**, executes the **UriumHeaderParser** parser on the "_Main.ur_" file and on all files imported from it, storing the obtained **urium.ast.struct.LibraryDeclaration** objects in the symbol table (**urium.ast.struct.SymbolTable**).

The second pass is performed with the **UriumBodyParser** parser, which will be explained in the next lecture. In this second pass, the symbol table obtained in the first pass is used and the previously studied ".ur" files are re-parsed. At the beginning of the analysis of a file, the corresponding **urium.ast.struct.LibraryDeclaration** object is declared as the active library (_activeLibrary_) within the symbol table. Each time a procedure definition is reached in the file, the corresponding **urium.ast.struct.Procedure** object created in the first pass is searched for. In this second pass, the body of the procedure is parsed, obtaining the list of statements (**urium.ast.statement.Statement**) for the procedure and storing it in the _body_ field.

The result of the two passes is a symbol table where the **urium.ast.struct.LibraryDeclaration** objects contain all the information for the input URIUM files.

## The urium.parser.SemanticException class

The **urium.parser.SemanticException** class describes semantic errors. The URIUM compiler defines a total of 11 different semantic errors, identified by 11 constants. These errors are as follows:

* LIBRARY_NAME_EXCEPTION: This error is generated when the name of a library does not match the name of its source file.

* DUPLICATE_PROCEDURE_EXCEPTION: Error generated if two procedures with the same names and argument types are defined in a library.

* DUPLICATE_ARGUMENT_EXCEPTION: Error that occurs if two arguments with the same name are declared in a procedure.

* DUPLICATE_VARIABLE_EXCEPTION: Error that occurs if two variables with the same name are declared in a procedure in the same scope.

* UNKNOWN_LIBRARY_EXCEPTION: This error is generated if you try to import a non-existent library or try to use a library that has not been previously imported.

* UNKNOWN_PROCEDURE_EXCEPTION: Error that occurs when attempting to execute a nonexistent procedure. The reference to a procedure must match both the name and the data types used in the call.

* UNKNOWN_VARIABLE_EXCEPTION: Error thrown when trying to reference a non-existent variable in an expression.

* INVALID_CONDITION_EXCEPTION: Error occurs when the data type of the condition of an if or while statement is not a boolean.

* TYPE_MISMATCH_EXCEPTION: Error that is thrown when incorrect data types are used in an operation or when in an assignment the data type of the expression does not match the variable to be assigned.

* NUMBER_FORMAT_EXCEPTION: Error generated when a numeric literal is out of range.

* UNREACHABLE_CODE_EXCEPTION: Error that occurs in a statement block when a statement appears after an endp statement.

## The urium.parser.UriumHeaderParser class

The **urium.parser.UriumHeaderParser** class develops a recursive descent parser similar to the one presented in Lecture02, but limited to language header information. To do this, it replaces the parsing of the _ProcedureBody_ symbol with a method that reads a block of code enclosed in curly braces.

The BNF grammar that describes the header of URIUM files is as follows:

* CompilationUnit  ::=  ImportClauseList  UriumDecl
* ImportClauseList  ::=  ImportClause  ImportClauseList
* ImportClauseList  ::=  **lambda**
* ImportClause  ::=  **import**  **identifier**  ContinueImportName  ImportAlias  **semicolon**
* ContinueImportName ::= **dot**  **identifier**  ContinueImportName
* ContinueImportName ::= **lambda**
* ImportAlias ::= **as**  **identifier**
* Importalias ::= **lambda**
* UriumDecl ::= LibraryDecl
* UriumDecl ::= NativeDecl
* LibraryDecl  ::=  **library**  **identifier** ContinuLibraryName  **lbrace**  ProcedureList  **rbrace**
* ContinueLibraryName ::= **dot**  **identifier** ContinuLibraryName
* ContinueLibraryName ::= **lambda**
* ProcedureList  ::=  ProcedureDecl  ProcedureList
* ProcedureList  ::=  **lambda**
* NativeDecl ::= **native**  **identifier**  ContinueNativeName  **lbrace**  NativeProcedureList  **rbrace**
* ContinueNativeName ::= **dot**  **identifier**  ContinueNativeName
* ContinueNativeName ::= **lambda**
* NativeProcedureList ::= NativeProcedureDecl  NativeProcedureList
* NativeProcedureList ::= **lambda**
* ProcedureDecl  ::=  Access   **proc**   **identifier**   ArgumentDecl   ProcedureBody
* NativeProcedureDecl ::= Access **proc**  **identifier**  ArgumentDecl  **semicolon**
* Access ::= **public** 
* Access ::=  **private** 
* ArgumentDecl  ::=  **lparen**  ArgumentList  **rparen**
* ArgumentList  ::=  Argument  ContinueArgumentList
* ArgumentList  ::=  **lambda**
* ContinueArgumentList  ::=  **comma**  Argument  ContinueArgumentList
* ContinueArguments  ::=  **lambda**
* Argument  ::=  ArgumentType  **identifier**
* ArgumentType ::= **out** Type
* ArgumentType ::= Type
* Type ::= **int**
* Type  ::=  **char**
* Type  ::=  **boolean**
* ProcedureBody  ::= **lbrace** StatementList **rbrace**

The **urium.parser.UriumHeaderParser** class performs not only syntactical analysis but also semantic analysis. This means that at the same time as the syntactical analysis is performed, the analysis functions generate the abstract syntax tree structures that represent the analyzed library. This requires including a series of functions that perform semantic verifications and semantic actions.

* _**boolean verifyLibraryName(Token, String, LibraryDeclaration)**_: Checks that the library name corresponds to the source file name.
* _**boolean verifyNonDuplicatedProcedure(Token, Procedure, LibraryDeclaration)**_: Checks that a certain procedure has not been previously defined, that is, that procedures with the same names and data types are not repeated.
* _**boolean verifyNonDuplicatedArgument(Token, Function)**_: Checks that arguments with the same name are not repeated in a procedure.
* _**void actionLibraryProcedure(int, Token, Vector\<Variable\> , LibraryDeclaration)**_: Semantic action that creates a procedure within a library.
* _**void actionAddArgument(DataType , Token, Vector\<Variable\>)**_: Semantic action that adds an argument to an argument list .

To perform semantic analysis, it is necessary to modify the methods associated with each symbol to add semantic checks and actions and to return the corresponding data. The different analysis functions are described below:

* _**LibraryDeclaration parseCompilationUnit(String)**_: Parses the initial symbol. Returns the **LibraryDeclaration** object describing the parsed library as a synthesized attribute. The argument is used to check that the library name matches the parsed file name. .
* _**void parseImportClauseList(LibraryDeclaration)**_: Parses the list of imported libraries and adds them to the **LibraryDeclaration** object that describes the library being parsed .
* _**void parseImportClause(LibraryDeclaration)**_: Parses an import clause and adds the name of the imported library to the library being parsed.
* _**String parseContinueImportName(String)**_: Libraries in URIUM have compound names, consisting of identifiers separated by dots. This symbol receives a compound name and appends successive "dot ids," returning the full name.
* _**String parseImportAlias()**_: Gets the alias assigned to an imported library (or returns null if no alias is assigned).
* _**void parseUriumDecl(LibraryDeclaration)**_: Parses the declaration of a regular library or a native library and inserts the parsed information into the **LibraryDeclaration** object used as an argument.
* _**void parseLibraryDecl(LibraryDeclaration)**_: Parses the declaration of a regular library.
* _**String parseContinueLibraryName(String)**_: Receives a compound library name and appends successive "dot ids," returning the full name.
* _**void parseProcedureList(LibraryDeclaration)**_:  Parses a list of procedures of a regular library and adds them to the **LibraryDeclaration** object.
* _**void parseProcedureDecl(LibraryDeclaration)**_: Parses a procedure defined in a regular library and executes the semantic action _actionLibraryProcedure()_ to create a Procedure object and add it to the **LibraryDeclaration** object (which receives it as an inherited attribute).
* _**void parseNativeDecl(LibraryDeclaration)**_: Parses the declaration of a native library.
* _**String parseContinueNativeName(String)**_: Receives a compound library name and appends successive "dot ids," returning the full name.
* _**void parseNativeProcedureList(LibraryDeclaration)**_: Parses a list of procedures of a native library and adds them to the **LibraryDeclaration** object.
* _**void parseNativeProcedureDecl(LibraryDeclaration)**_: Parses a procedure defined in the native library and executes the semantic action _actionLibraryProcedure()_ to create a Procedure object and add it to the **LibraryDeclaration** object (which receives it as an inherited attribute).
* _**int parseAccess()**_: Parses the Access symbol. Generates the code corresponding to the access type found as a synthesized attribute: Access.PUBLIC_ACCESS or Access.PRIVATE_ACCESS.
* _**Vector\<Variable\> parseArgumentDecl()**_: Parses the arguments of a procedure. Generates, as a synthesized attribute, a vector of **Variable** objects that describes the arguments of the analyzed procedure.
* _**Vector\<Variable\> parseArgumentList()**_: Parses the list of arguments of a procedure. Generates, as a synthesized attribute, a vector of Variable objects that describes the arguments of the analyzed procedure.
* _**void parseContinueArgumentList(Vector\<Variable\>)**_: Receives as input a list of variables and stores in it the rest of the arguments of the procedure being analyzed.
* _**void parseArgument(Vector\<Variable\>)**_: Parses a procedure argument. To do this, it gathers information about the argument's data type and identifier and executes the semantic action _actionAddArgument()_. This action checks that the identifier is not duplicated and constructs and adds a **Variable** object with the description of the parsed argument.
* _**DataType parseArgumentType()**_: Parses the data type of a procedure. Returns a **DataType** object as a synthesized attribute.
* _**DataType parseType()**_: Parses a basic data type. Returns the data type as a synthesized attribute.
* _**void parseProcedureBody()**_: Parses the body of a procedure. The header parser doesn't perform any semantic action at this point, so the function simply iterates through a block of statements, counting the open and closed braces to detect the end of the statement block.

## The urium.UriumCompilerOptions class

Until now, the URIUM compiler was limited to analyzing a single source file. At this point, the compiler has been modified to analyze all source files included in an application. These source files correspond to the libraries imported directly and indirectly from the _Main.ur_ file. To locate these files, the compiler will allow you to specify the working directory and the include directories as call arguments.

The **urium.UriumCompilerOptions** class is used to parse compiler call arguments and store the entered options. The contents of this class are as follows.

* _**File workingdir**_: This is the field where the working directory is stored, that is, the directory where the _Main.ur_ file is located.
* _**Vector\<File\> includeDir**_: This is the field where the list of include directories is stored, that is, the directories in which the source files of the imported libraries will be searched (in addition to the working directory).
* _**UriumCompilerOptions(String\[\] args)**_: Constructor of the class that uses the arguments of the compiler call as parameters.
* _**File getWorkingDir()**_: Method that returns the path of the working directory.
* _**void addIncludeDir(File f)**_: Method that adds a directory to the include directory list.
* _**File getSourceFile(String name)**_: Method that obtains the source file associated with a library. This method searches for the source file in the optional directories. The search uses the full library name to verify the path to the source file. For example, the **urium.Console** library must be located in the path "_urium/Console.ur_".

The **urium.UriumCompiler** class has been modified to parse the headers of all application source files and store them in the symbol table. Two new methods have been added to this effect:

* _**LibraryDeclaration execHeaderParser(UriumCompilerOptions options, String filename)**_: This method finds a source file and applies the header parser to it to generate the corresponding **LibraryDeclaration** object.
* _**SymbolTable parseHeaders(UriumCompilerOptions options)**_: This method analyzes the '_Main.ur_' file and all the libraries imported into the application, storing all the **LibraryDeclaration** objects obtained by the header parser in the symbol table.

## Native libraries

To facilitate programming in URIUM, some basic libraries have been developed and distributed with the compiler. These libraries are native because they require operating system calls. This means that the URIUM compiler will not generate the object code for these libraries; this object code must be generated manually.

The **urium.Console** class contains a set of procedures dedicated to accessing the text console. This allows you to include input/output procedures in applications written in URIUM.

* _**print(char c)**_: Writes a character to the console.
* _**print(int i)**_: Writes an integer to the console.
* _**printBits(int i)**_: Writes an integer to the console in binary format.
* _**printHex(int i)**_: Writes an integer to the console in hexadecimal format.
* _**readInt(out int i)**_: Reads an integer from the console.
* _**readChar(out char c)**_: Read a character from the console.

The **urium.Program** class contains procedures dedicated to accessing the call arguments of applications written in URIUM. It also contains the _exit()_ procedure for terminating an application with a specific code.

* _**getArgCount(out int argc)**_: Gets the number of arguments.
* _**getArgLength(int index, out int length)**_: Gets the length of the i-th argument. Returns -1 if it does not exist.
* _**getIntArg(int index, out int arg)**_: Gets the i-th argument as an integer. Returns -1 if it does not exist or is not a number.
* _**getCharArg(int index, int pos, out char arg)**_: Gets the j-th character of the i-th argument. Returns '\0' if it does not exist.
* _**exit(int code)**_: Ends the program execution.

## Examples

The source code for this lecture includes the '_examples_' directory with several examples of applications programmed in URIUM. The '_Compilation\_scripts_' subdirectory includes the compiler ('_uriumc.jar_') and a script file ('_compile.bat_') with the execution command. To run the compilation, copy these two files to the application directory and run the script. The script file has been adapted to add the include directory.

```
java -jar uriumc.jar -I ../include
```

To test error detection, the directory '_0.1\_3+2\_with\_errors_' has been included with a version of the '3+2' example that includes three semantic errors. The code in the '_Main.ur_' file in this directory is as follows.

```
import urium.Console as Console;

/**
* Application that shows the result of a sum
*/
library Mainn { // ERROR: Incorrect library name

  /**
   * Application start procedure
   */
  public proc main() {
    int a=3;
    int b=2;
    int c;
    sum(a, b, out c);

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

  /**
   * Computes the sum of the first two arguments on the third argument
   */
  private proc sum(int a, int a, out int c) { // ERROR: Duplicated argument
    c = a + b;
  }

  /**
   * Duplicated procedure
   */
  private proc main() { // ERROR: Duplicated procedure
  }
}        
```

The compiler generates the file '_UriumCompilationErrors.txt_' with the following content:

```
[File Main.ur] 3 errors found:
Parse exception at row 6, column 8.
  Library name does not corresponds to file name.
Parse exception at row 31, column 30.
  Duplicate argument.
Parse exception at row 38, column 15.
  Duplicate procedure.
```