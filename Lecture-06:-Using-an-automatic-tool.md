![head](https://github.com/fran-moreno-velo/urium/blob/main/wiki/head.jpg)

# Lecture 06: Using an automatic tool

***

## Goals

* Introduce the JavaCC automatic parser generation tool.
* Describe the lexical specification of URIUM in the JavaCC tool format.
* Describe the semantic specification for the first parsing pass of the URIUM compiler in JavaCC format.
* Describe the semantic specification for the second parsing pass of the URIUM compiler in JavaCC format.

## Source code

The code for this lecture is as follows:

* [Access to code](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture06/Lecture06.rar)

In this lecture, we added the **urium.parserjj** package, which contains the URIUM compiler parsers developed using the JavaCC tool. The classes in this package are automatically generated based on the JavaCC specification. These classes are similar to those included in the **urium.parser** package, which were programmed by hand as explained in the previous lectures. The only class not automatically generated is **urium.parserjj.SemanticException**, which was copied directly from the hand-developed package.

The parser used for the first stage of parsing (the library headers) is described in the _UriumHeaderParser.jj_ file. The parser used for the second stage of parsing (the procedure bodies) is described in the _UriumBodyParser.jj_ file.

