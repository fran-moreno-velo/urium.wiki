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
* MultOp  :  ( **prod** | **div**  | **mod** )
* Factor  :  ( Literal   | Reference   |  **lparen**  Expr  **rparen**)
* Literal  :  ( **integer\_literal**  |  **char\_literal**  |  **true**  |  **false** )
* Reference  :  **identifier**

## URIUM grammar in BNF format

To develop a hand-written parser, it is easier to use an LL(1) grammar in BNF notation. A grammar symbol can be recognized by analyzing the prediction tokens of its rules. Prediction tokens are the tokens with which a rule can begin, or the tokens that can follow the symbol if the rule is empty. The LL(1) condition is that it is possible to determine which rule of a symbol to parse based on the next token to be parsed. To meet this condition, the prediction sets of the rules of a symbol must be disjoint sets.

When transforming the EBNF grammar of URIUM to a BNF grammar the result is the following:

|  Rule  |  Prediction set |
|--------|-----------------|
| CompilationUnit ::= ImportClauseList  UriumDecl | import, library, native |
| ImportClauseList ::= ImportClause ImportClauseList | import |
| ImportClauseList ::= lambda | library, native |
| ImportClause ::= import  identifier ContinueImportName  ImportAlias semicolon | import |
| ContinueImportName ::= dot  identifier ContinueImportName | dot |
| ContinueImportName ::= lambda | as, semicolon |
| ImportAlias ::= as  identifier | as |
| Importalias ::= lambda | semicolon |
| UriumDecl ::= LibraryDecl | library |
| UriumDecl ::= NativeDecl | native |
| LibraryDecl ::= library identifier ContinueLibraryName lbrace ProcedureList rbrace | library |
| ContinueLibraryName ::= dot identifier ContinueLibraryName | dot |
| ContinueLibraryName ::= lambda | lbrace |
| ProcedureList ::= ProcdedureDecl ProcedureList | public, private |
| ProcedureList ::= lambda | rbrace |
| NativeDecl ::= native identifier ContinueNativeName lbrace NativeProcedureList rbrace | native |
| ContinueNativeName ::= dot identifier ContinueNativeName | dot |
| ContinueNativeName ::= lambda | lbrace |
| NativeProcedureList ::= NativeProcedureDecl NativeProcedureList | public, private |
| NativeProcedureList ::= lambda | rbrace |
| ProcedureDecl ::= Access proc identifier ArgumentDecl ProcedureBody | public, private |
| NativeProcedureDecl  ::= Access proc identifier ArgumentDecl semicolon | public, private |
| Access ::= public | public |
| Access ::= private | private |
| ArgumentDecl := lparen ArgumentList rparen | lparen |
| ArgumentList ::= Argument ContinueArgumentList | out, int, char, boolean |
| ArgumentList ::= lambda | rparen |
| ContinueArgumentList::= comma Argument ContinueArgumentList | comma |
| ContinueArgumentList::= lambda | lparen |
| Argument ::= ArgumentType identifier | out, int, char, boolean |
| ArgumentType ::= out Type | out |
| ArgumentType ::=  Type | int, char, boolean |
| Type ::= int | int |
| Type ::= char | char |
| Type ::= boolean | boolean |
| ProcedureBody ::= lbrace StatementList rbrace | lbrace |
| StatementList ::= Statement StatementList | int, char, boolean, identifier, if, while, endp, semicolon, lbrace |
| StatementList ::= lambda | rbrace |
| Statement ::= Decl | int, char, boolean |
| Statement ::= IdStm | identifier |
| Statement ::= IfStm | if |
| Statement ::= WhileStm | while |
| Statement ::= EndpStm | endp |
| Statement ::= NoStm | semicolon |
| Statement ::= BlockStm | lbrace |
| Decl ::= Type identifier Assignment ContinueDecl semicolon | int, char, boolean |
| ContinueDecl ::= comma identifier Assignment ContinueDecl | comma |
| ContinueDecl ::= lambda | semicolon |
| Assignment ::= assign Expr | assign |
| Assignment ::= lambda | comma, semicolon |
| IfStm ::= if lparen Expr rparen Statement ElseStm | if |
| ElseStm ::= else Statement | else |
| ElseStm ::= lambda | int, char, boolean, identifier, if, while, endp, semicolon, lbrace, rbrace |
| WhileStm ::= while lparen Expr rparen Statement | while |
| EndpStm ::= endp semicolon | endp |
| NoStm ::= semicolon | semicolon |
| IdStm ::= identifier ContinueIdStm semicolon | identifier |
| ContinueIdStm ::= Assignment | assign |
| ContinueIdStm ::= ProcedureCall | lparen |
| ContinueIdStm ::= dot identifier ContinueDotId  ProcedureCall | dot |
| ContinueDotId ::= dot identifier ContinueDotId | dot |
| ContinueDotId ::= lambda | lparen |
| ProcedureCall ::= lparen ParameterList rparen | lparen |
| ParameterList ::= Parameter ContinueParameterList | out, identifier, integer\_literal, char\_literal, true, false, plus, minus, not, lparen |
| ParameterList ::= lambda | rparen |
| ContinueParameterList ::= comma Parameter ContinueParameterList | comma |
| ContinueParameterList ::= lambda | rparen |
| Parameter ::=  out identifier | out |
| Parameter ::=  Expr | identifier, integer\_literal, char\_literal, true, false, plus, minus, not, lparen |
| BlockStm ::= lbrace StatementList rbrace | lbrace |
| Expr ::= AndExpr ContinueExpr | not, minus, plus, integer\_literal, char\_literal, true, false, identifier, lparen |
| ContinueExpr ::= or AndExpr ContinueExpr | or |
| ContinueExpr ::= lambda | comma, rparen, semicolon |
| AndExpr ::= RelExpr ContinueAndExpr | not, minus, plus, integer\_literal, char\_literal, true, false, identifier, lparen |
| ContinueAndExpr ::= and RelExpr ContinueAndExpr | and |
| ContinueAndExpr ::= lambda | or, comma, rparen, semicolon |
| RelExpr ::= SumExpr ContinueRelExpr | not, minus, plus, integer\_literal, char\_literal, true, false, identifier, lparen |
| ContinueRelExpr ::= RelOp SumExpr | eq, ne, gt, ge, lt, le |
| ContinueRelExpr ::= lambda | and, or, comma, rparen, semicolon |
| RelOp ::= eq | eq |
| RelOp ::= ne | ne |
| RelOp ::= gt | gt |
| RelOp ::= ge | ge |
| RelOp ::= lt | lt |
| RelOp ::= le | le |
| SumExpr ::= UnOp ProdExpr ContinueSumExpr | not, minus, plus, integer\_literal, char\_literal, true, false, identifier, lparen |
| ContinueSumExpr ::= SumOp ProdExpr ContinueSumExpr | plus, minus |
| ContinueSumExpr ::= lambda | eq, ne, gt, ge, lt, le, and, or, comma, rparen, semicolon |
| UnOp ::= not | not |
| UnOp ::= minus | minus |
| UnOp ::= plus | plus |
| UnOp ::= lambda | integer\_literal, char\_literal, true, false, identifier, lparen |
| SumOp ::= minus | minus |
| SumOp ::= plus | plus |
| ProdExpr ::= Factor ContinueProdExpr | integer\_literal, char\_literal, true, false, identifier, lparen |
| ContinueProdExpr ::= MultOp Factor ContinueProdExpr | prod, div, mod |
| ContinueProdExpr ::= lambda | plus, minus, eq, ne, gt, ge, lt, le, and, or, comma, rparen, semicolon |
| MultOp ::= prod | prod |
| MultOp ::= div | div |
| MultOp ::= mod | mod |
| Factor ::= Literal | integer\_literal, char\_literal, true, false |
| Factor ::= Reference | identifier |
| Factor ::= lparen Expr rparen | lparen |
| Literal ::= integer\_literal | integer\_literal |
| Literal ::= char\_literal | char\_literal |
| Literal ::= true | true |
| Literal ::= false | false |
| Reference ::= identifier | identifier |
