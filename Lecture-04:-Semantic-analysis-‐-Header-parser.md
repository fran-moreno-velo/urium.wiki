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

