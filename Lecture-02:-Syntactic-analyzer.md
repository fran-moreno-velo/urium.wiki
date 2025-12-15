![head](https://github.com/fran-moreno-velo/urium/blob/main/wiki/head.jpg)

# Lecture 02: Syntactic analyzer

***

## Goals

* Describe the grammar of the URIUM programming language.
* Describe the handwritten code that implements a parser for the URIUM programming language.

## Source code

The code for this lecture contains eight files, six of which correspond to the lexical analyzer described in the previous lecture. The added files correspond to the URIUM language's recursive descent parser and the class dedicated to describing syntax exceptions.

* [Access to code](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture02/Lecture02.rar)

## URIUM grammar in EBNF format

A URIUM file describes a library of procedures. Libraries can be standard (they must be compiled to translate them into assembler) or native (developed with specific assembly code that must not be overridden). Procedures consist of a list of statements. Statements can be variable declarations, conditional (_if_) statements, loops (_while_) statements, procedure calls, or statement blocks. Procedure calls can pass parameters by value or by reference (with the '_out_' modifier). Expressions consist of literals and references to variables combined using arithmetic and logical operators.

The grammar of the URIUM programming language in EBNF format is described below.

* CompilationUnit  :  ( ImportClause  )\*  UriumDecl
* ImportClause  :  **import**  **identifier** (**dot** **identifier**)\*  (**as** **identifier**)? **semicolon**
* UriumDecl : LibraryDecl  |  NativeDecl
* LibraryDecl  :  **library**  **identifier** (**dot**  **identifier**)\* **lbrace** ( ProcedureDecl )\*  **rbrace**
* NativeDecl  :  **native**  **identifier** (**dot**  **identifier**)\* **lbrace**  ( NativeProcedureDecl )\*  **rbrace**
* ProcedureDecl  :  Access  **proc**  **identifier**  ArgumentDecl  ProcedureBody
* NativeProcedureDecl  :  Access  **proc**  **identifier**  ArgumentDecl  **semicolon**
* Access :  **public** |  **private**
* ArgumentDecl  :  **lparen**  ( Argument ( **comma**  Argument )\* )? **rparen**
* Argument  :  Type  **identifier**
* Type : **int** | **char** | **boolean**
* ProcedureBody  : **lbrace** ( Statement )\* **rbrace**
* Statement  :  ( Decl | IdStm | IfStm | WhileStm | EndpStm | NoStm | BlockStm )
* Decl  :  Type  **identifier**  Assignement  ( **comma**  **identifier**  Assignement )\*  **semicolon**
* Assignement  :  ( **assign**  Expr  )?
* IfStm  :  **if**  **lparen**  Expr  **rparen**  Statement  ( **else**  Statement )?
* WhileStm  :  **while**  **lparen**  Expr   **rparen**  Statement
* EndpStm  :  **endp**  **semicolon**
* NoStm  :  **semicolon**
* IdStm  :  **identifier** ( **assign**  Expr  |  ProcedureCall  |  **dot**  **identifier**  ProcedureCall )  **semicolon**
* ProcedureCall  :  **lparen**  (  Parameter  ( **comma**  Parameter  )\* )?  **rparen**
* Parameter  :  **out**  **identifier**  |  Expr
* BlockStm  :  **lbrace**  ( Statement )\*  **rbrace**
* Expr  :  AndExpr ( **or**  AndExpr  )\*
* AndExpr  :  RelExpr ( **and**  RelExpr )\*
* RelExpr  :  SumExpr  ( RelOp  SumExpr  )?
* RelOp  :  ( **eq**  | **ne**  | **gt**  | **ge**  | **lt**  | **le** )
* SumExpr  :  UnOp  ProdExpr  ( SumOp   ProdExpr )\*
* UnOp  :  ( **not**  | **minus**  | **plus** )?
* SumOp  :  ( **minus**  | **plus** )
* ProdExpr  :  Factor  ( MultOp  Factor  )\* 
* MultOp  :  ( **prod** | **div**  | **mod ** )
* Factor  :  ( Literal   | Reference   |  **lparen**  Expr  **rparen**)
* Literal  :  ( **integer\_literal**  |  **char\_literal**  |  **true**  |  **false** )
* Reference  :  **identifier**
