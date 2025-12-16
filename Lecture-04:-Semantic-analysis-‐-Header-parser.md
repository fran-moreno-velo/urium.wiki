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
