
# Lecture 05: Semantic analysis - Body parser


***

## Goals

* Complete the description of the two-step parsing structure of the URIUM compiler.
* Describe the URIUM compiler's semantic analyzer dedicated to extracting information from the body of procedures in the analyzed libraries.

## Source code

The code for this lecture is as follows:

* [Access to code](file:///C:/Datos/Investigaci%C3%B3n/Urium/Course/lecture05/Lecture05.rar)

This lecture adds the **urium.parser.UriumBodyParser** class, which performs semantic parsing of procedure bodies, and modifies the **urium.UriumCompiler** class to perform this parsing on all libraries included in the symbol table.

The URIUM compiler uses a two-step structure to build the symbol table, which stores all the information analyzed for building an application. The first step, described in the previous lecture, builds the symbol table and adds the **urium.ast.struct.LibraryDeclaration** and **urium.ast.struct.Procedure** objects with the headers of the analyzed libraries. The semantic analysis stage is completed with a second step that analyzes the body of the procedures included in the URIUM source files.

The **urium.parser.UriumBodyParser** class is a modification of the **urium.parser.Parser** class in which the _parse()_ method now receives the symbol table and adds information from the procedure bodies. To perform this semantic analysis, methods have been added that perform semantic checks and semantic actions to construct the data structure to be stored in the symbol table. These new methods are described in the following sections.