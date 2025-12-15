![head](https://github.com/fran-moreno-velo/urium/blob/main/wiki/head.jpg)

# Lecture 01: Lexical Analyzer

***

## Goals
* Describe the Deterministic Finite Automaton that implements the lexical definition of URIUM.
* Describe the handwritten code that implements a lexical analyzer for the URIUM compiler.

## Source code

The source code for this lecture contains 6 files distributed in two packages. The **urium.parser** package contains the classes dedicated to developing the lexical analyzer. The **urium** package contains the **UriumCompiler** class, which in this case is limited to checking the operation of the lexical analyzer.

* [Access to code](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/lecture01.rar)

## Deterministic Finite Automata

The URIUM lexical specification consists of the description of the Deterministic Finite Automata associated with each lexical category. These automata can be combined to form a single DFA in which the final states are related to the lexical categories to be recognized. The content of the DFA that develops the URIUM lexical specification is described in detail below.

* Comments and blanks:

    The language accepts comments as defined in C, C++ and Java, that is, the multiline comment (starting with "/*" and ending with "*/") and the single-line comment (starting with "//" and ending with a newline). Blank characters are spaces, tabs and newlines. The following image shows the part of the DFA that handles comments and blanks. State 4 corresponds to the final state of a multiline comment. State 6 corresponds to the final state of a single-line comment. State 7 is the final state of blanks. State 1 is a final state associated with the DIV operator, that is, with division.

    ![Deterministic Finite Automaton Part 1](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/DFA1.png)

* Identifiers and reserved words

    Identifiers begin with a letter or an underscore and may be followed by any number of letters, digits and underscores. Keywords are first recognized as identifiers. The lexical analyzer checks the recognized lexeme in state 8. If the lexeme corresponds to a keyword, the corresponding token is generated, and otherwise, an identifier token is generated.

    ![Deterministic Finite Automaton Part 2](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/DFA2.png)

* Integer literals

    Integer literals can be defined in four different formats: decimal, octal, hexadecimal, and binary. The decimal format must start with a digit 1 through 9, followed by digits 0 through 9. The octal format starts with a digit 0 followed by digits 0 through 7. The hexadecimal format starts with "0x" or "0X" followed by hexadecimal digits (0-9, a-f, A-F). The binary format starts with "0b" or "0B" followed by binary digits (0 or 1).

    ![Deterministic Finite Automaton Part 3](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/DFA3.png)

* Char literals

    Character literals begin and end with a single quote. They support three formats: printable characters are enclosed in single quotes. Non-printable characters are denoted by an escape (backslash) character: \n denotes a line feed; \r denotes a carriage return; \t denotes a tab; \\ denotes a backslash; \' denotes a single quote; \" denotes a double quote. The third format uses the octal ASCII code for the desired character, preceded by the escape character.

    ![Deterministic Finite Automaton Part 4](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/DFA4.png)

* Separators

    The language separators are parentheses, braces, comma, dot, and semicolon.

![Deterministic Finite Automaton Part 5](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/DFA5.png)

* Logical operators

    The logical operators included are AND, OR, and NOT. The comparison operators are: equal, not equal, greater than, greater than or equal, less than, and less than or equal.

    ![Deterministic Finite Automaton Part 6](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/DFA6.png)

* Arithmetic operators

    The arithmetic operators included in the language are addition, subtraction, multiplication, division, and remainder. (The division operator is recognized in state 1).

    ![Deterministic Finite Automaton Part 7](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture01/DFA7.png)

## Code structure

The classes dedicated to developing the lexical analyzer are found in the **urium.parser** package. These classes are described below.

* **urium.parser.TokenConstants**:

    Interface that defines the codes associated with the different lexical categories of URIUM.

* **urium.parser.Token**:

    This class describes a token (a lexical component). The token attributes are as follows: the lexical category to which it belongs (_kind_), the token's lexeme (_lexeme_), the row in which the token begins in the input file (_row_), and the starting column in the input file (_column_). The constructor receives these values ​​as arguments. The remaining methods are getters and setters for these attributes.

* **urium.parser.LexicalError**:

    This class describes a lexical error. The error is identified by the character causing it and the row and column where it is located in the input file. This information is used to create the error message describing the lexical error.

* **urium.parser.BufferedCharStream**:

    This class develops a double-buffered input data stream that optimizes access to a character file and allows backtracking when reading. The lexical analyzer accesses the input file through this class, allowing it to move both forward and backward in the character stream. The class is also responsible for computing the row and column to which each of the characters stored in the buffer belongs at any given time. The class provides the following public methods: _getNextChar()_, to get the next character in the input string; _getRow()_, to get the row containing the last character read; _getColumn()_, to get the column containing the last character read; _retract(int)_, to move back a certain number of characters in the input stream; and _close()_, to close the data stream. The class has the following fields: _stream_, which stores the input data stream; _buffer_, which stores the bytes read from the input stream; _row_, which contains the row number corresponding to each character stored in the buffer; _column_, which contains the column number corresponding to each character stored in the buffer; _index_, which contains the position of the last character requested by the lexical analyzer; and _half_, which indicates whether the last block read was stored at the bottom or top of the buffer. The _load()_ method is responsible for reading a block of 1024 bytes from the input stream and storing it in the lower or upper part of the buffer, as well as updating the row and column values ​​corresponding to the loaded block.

* **urium.parser.Lexer**:

    This is the class that develops the URIUM lexical analyzer. The most important method of this class is _getNextToken()_, which obtains the next token from the input stream. This method simply calls the private _tokenize()_ method until a non-null value is obtained. The _tokenize()_ method applies the deterministic finite automaton to obtain a token from the input stream: it starts from the initial state; it performs all possible transitions of the automaton until it reaches a state in which there are no transitions for the corresponding character; it goes back to the last final state reached in the transitions, returning to the input stream the characters read in these last transitions; and it returns the lexical component associated with the final state reached and the list of characters read. When the final state corresponds to a comment or a blank, the method returns null. The method works by storing the characters that allowed the final state to be reached in the variable lexeme, and the characters read from the last final state to the current state in the variable tainting. The class is completed with the methods _transition(int,char)_, which contains the transitions of the deterministic finite automaton described in the previous section; _isFinal(int)_, which indicates the final states of the automaton; and _getToken(int, String, int, int)_, which generates the lexical component associated with each final state.

## The URIUM compiler

The main class of the URIUM compiler is located in the **urium** package and is called **UriumCompiler**. This class contains the _main()_ method that starts the application. In this lecture, the compiler only scans the working directory, opens the '_Main.ur_' file, and runs the lexical analyzer. If an error occurs, the compiler generates the '_UriumcErrors.txt_' file with a description of the detected error. If the lexical analysis is successful, the compiler generates the '_UriumcOutput.txt_' file with a list of the generated tokens.

The URIUM compiler consists of a file named '_uriumc.jar_'. This file can be run with the command '_java -jar uriumc.jar_'. The source code is distributed as an Eclipse IDE project. To generate the '_uriumc.jar_' file, the '_ANT_' tool, which is built into the Eclipse environment, is used. To do this, run the ANT configuration file ('_antbuild.xml_') using the '_Run As -> Ant Build_' option. 

## Examples

The source code for this lecture includes a directory called '_examples_' that contains several examples of applications programmed in URIUM. The '_Compilation\_scripts_' subdirectory includes the compiler ('_urimc.jar_') and a script file ('_compile.bat_') with the execution command. To run the compilation, copy these two files to the application directory and run the script.

Below is the content of the '_Main.ur_' file corresponding to the '3+2' example.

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
    int c= a+b;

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
}
```

The lexical analyzer generates the file '_UriumcOutput.txt_' with the following content:

```
[Row: 1][Column: 0][Kind: 8] import
[Row: 1][Column: 7][Kind: 18] urium
[Row: 1][Column: 12][Kind: 27] .
[Row: 1][Column: 13][Kind: 18] Console
[Row: 1][Column: 21][Kind: 1] as
[Row: 1][Column: 24][Kind: 18] Console
[Row: 1][Column: 31][Kind: 25] ;
[Row: 6][Column: 0][Kind: 10] library
[Row: 6][Column: 8][Kind: 18] Main
...
```
