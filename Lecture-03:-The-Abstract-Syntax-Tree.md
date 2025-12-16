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





