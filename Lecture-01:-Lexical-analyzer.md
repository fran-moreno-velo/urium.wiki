![head](https://github.com/fran-moreno-velo/urium/blob/main/wiki/head.jpg)

# Lecture 01: Lexical Analyzer

***

## Goals
* Describe the Deterministic Finite Automaton that implements the lexical definition of URIUM.
* Describe the handwritten code that implements a lexical analyzer for the URIUM compiler.

## Source code

The source code for this lecture contains 6 files distributed in two packages. The urium.parser package contains the classes dedicated to developing the lexical analyzer. The urium package contains the UriumCompiler class, which in this case is limited to checking the operation of the lexical analyzer.

* [Access to code](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/lecture01.rar)

## Deterministic Finite Automata

The URIUM lexical specification consists of the description of the Deterministic Finite Automata associated with each lexical category. These automata can be combined to form a single DFA in which the final states are related to the lexical categories to be recognized. The content of the DFA that develops the URIUM lexical specification is described in detail below.

* Comments and blanks:

> The language accepts comments as defined in C, C++ and Java, that is, the multiline comment (starting with "/*" and ending with "*/") and the single-line comment (starting with "//" and ending with a newline). Blank characters are spaces, tabs and newlines. The following image shows the part of the DFA that handles comments and blanks. State 4 corresponds to the final state of a multiline comment. State 6 corresponds to the final state of a single-line comment. State 7 is the final state of blanks. State 1 is a final state associated with the DIV operator, that is, with division.

> ![Deterministic Finite Automaton Part 1](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/DFA1.png)

* Identifiers and reserved words

> Identifiers begin with a letter or an underscore and may be followed by any number of letters, digits and underscores. Keywords are first recognized as identifiers. The lexical analyzer checks the recognized lexeme in state 8. If the lexeme corresponds to a keyword, the corresponding token is generated, and otherwise, an identifier token is generated.

> ![Deterministic Finite Automaton Part 2](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/DFA2.png)

* Integer literals

> Integer literals can be defined in four different formats: decimal, octal, hexadecimal, and binary. The decimal format must start with a digit 1 through 9, followed by digits 0 through 9. The octal format starts with a digit 0 followed by digits 0 through 7. The hexadecimal format starts with "0x" or "0X" followed by hexadecimal digits (0-9, a-f, A-F). The binary format starts with "0b" or "0B" followed by binary digits (0 or 1).

> ![Deterministic Finite Automaton Part 3](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/DFA3.png)

* Char literals

> Character literals begin and end with a single quote. They support three formats: printable characters are enclosed in single quotes. Non-printable characters are denoted by an escape (backslash) character: \n denotes a line feed; \r denotes a carriage return; \t denotes a tab; \\ denotes a backslash; \' denotes a single quote; \" denotes a double quote. The third format uses the octal ASCII code for the desired character, preceded by the escape character.

> ![Deterministic Finite Automaton Part 4](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/DFA4.png)

* Separators

> The language separators are parentheses, braces, comma, dot, and semicolon.

> ![Deterministic Finite Automaton Part 5](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/DFA5.png)

* Logical operators

> The logical operators included are AND, OR, and NOT. The comparison operators are: equal, not equal, greater than, greater than or equal, less than, and less than or equal.

> ![Deterministic Finite Automaton Part 6](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/DFA6.png)

* Arithmetic operators

> The arithmetic operators included in the language are addition, subtraction, multiplication, division, and remainder. (The division operator is recognized in state 1).

> ![Deterministic Finite Automaton Part 7](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/DFA7.png)
