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

## Code to parse a symbol

The parser contains a lexical analyzer (_lexer_) and references to the last recognized token (_prevToken_) and the next token to be recognized (_nextToken_). To recognize a token, the _match()_ method is used, which has the following definition:

```
    /**
     * Consumes a token from the input stream
     */
    private void match(int kind) throws SintaxException 
    {
        if(nextToken.getKind() == kind) 
        {
            prevToken = nextToken;
            nextToken = lexer.getNextToken();
        }
        else throw new SintaxException(nextToken,kind);
    }
```

To recognize a non-terminal symbol described by several rules, the prediction sets of these rules must be taken into account. Let be a grammar containing a symbol A with three syntactic rules and their corresponding prediction sets:

| Rule | Prediction set |
|------|----------------|
| A ::=  B  C  D | token1, token2, token3 |
| A ::=  token7   E  token8   F | token7 |
| A ::= G  token9 | token4, token5 |

The method that parses symbol A studies the category of the next token, checks which prediction set it belongs to, and executes the corresponding rule. If the next token doesn't belong to any rule, a syntactical error is generated. 

```
    /**
     * Parses the <A> symbol
     * 
     * <A> ::= <B>  <C>  <D>
     * <A> ::= TOKEN7  <E>  TOKEN8  <F>
     * <A> ::= <G> TOKEN9
     */
    private void parseA() throws SintaxException
    {
        int[] expected = { TOKEN1, TOKEN2, TOKEN3, TOKEN7, TOKEN4, TOKEN5 };
        switch(nextToken.getKind()) 
        {
        case TOKEN1:
        case TOKEN2:
        case TOKEN3:
            parseB();
            parseC();
            parseD();
            break;
        case TOKEN7:
            match(TOKEN7);
            parseE();
            match(TOKEN8);
            parseF();
            break;
        case TOKEN4:
        case TOKEN5:
            parseG();
            match(TOKEN9);
            break;
        default:
            throw new SintaxException(nextToken,expected);
        }
    }    

```

## The SyntaxException class

The **SyntaxException** class represents a syntactic error. These errors occur when the parsed token does not match any of the expected tokens. These types of exceptions can be thrown in the _parse...()_ methods when the next token does not belong to the prediction set of any of the symbol's rules, and in the _match()_ method when the next token does not match the token to be recognized. The first constructor shown corresponds to the exception thrown by the _match()_ method, while the second constructor is the one used in the _parse...()_ methods.

```
package urium.parser;

/**
 * Class describing a syntactic exception 
 * 
 * @author Francisco J. Moreno Velo
 */
public class SyntaxException extends Exception implements TokenConstants {

    //----------------------------------------------------------------//
    //                         Private members                        //
    //----------------------------------------------------------------//

    /**
     * Serial version uid
     */
    private static final long serialVersionUID = 20240002L;

    /**
     * Error message
     */
    private String msg;

    //----------------------------------------------------------------//
    //                             Constructor                        //
    //----------------------------------------------------------------//

    /**
     * Constructor 
     */
    public SyntaxException(Token token, int expected) 
    {
        this.msg = "Syntax exception at row "+token.getRow();
        msg += ", column "+token.getColumn()+".\n";
        msg += "  Found "+token.getLexeme()+"\n";
        msg += "  while expecting "+getLexemeForKind(expected)+".\n";
    }
	
    /**
     * Constructor 
     */
    public SintaxException(Token token, int[] expected) 
    {
        this.msg = "Syntax exception at row "+token.getRow();
        msg += ", column "+token.getColumn()+".\n";
        msg += "  Found "+token.getLexeme()+"\n";
        msg += "  while expecting one of\n";
        for(int i=0; i<expected.length; i++) 
        {
            msg += "    "+getLexemeForKind(expected[i])+"\n";
        }
    }

    //----------------------------------------------------------------//
    //                           Public methods                       //
    //----------------------------------------------------------------//
	
    /**
     * Error message
     */
    public String toString() 
    {
        return this.msg;
    }
	
    /**
     * A description for the lexical category
     */
    private String getLexemeForKind(int kind) 
    {
        switch(kind) 
        {
        case AS: return "as";
        case BOOLEAN: return "boolean";
        case CHAR:  return "char";
        case ELSE:  return "else";
        case ENDP: return "endp";
        case FALSE: return "false";
        case IF: return "if";
        case IMPORT: return "import";
        case INT: return "int";
        case LIBRARY: return "library";
        case NATIVE: return "native";
        case OUT: return "out";
        case PRIVATE: return "private";
        case PROC: return "proc";
        case PUBLIC: return "public";
        case TRUE: return "true";
        case WHILE: return "while";
        case IDENTIFIER: return "IDENTIFIER";
        case INTEGER_LITERAL: return "INTEGER_LITERAL";
        case CHAR_LITERAL: return "CHAR_LITERAL";
        case LPAREN: return "(";
        case RPAREN: return ")";
        case LBRACE: return "{";
        case RBRACE: return "}";
        case SEMICOLON: return ";";
        case COMMA: return "COMMA";
        case DOT: return "DOT";
        case ASSIGN: return "=";
        case EQ: return "==";
        case LE: return "<=";
        case LT: return "<";
        case GE: return ">=";
        case GT: return ">";
        case NE: return "!=";
        case OR: return "||";
        case AND: return "&&";
        case NOT: return "!";
        case PLUS: return "+";
        case MINUS: return "-";
        case PROD: return "*";
        case DIV: return "/";
        case MOD: return "%";
        default: return "";
        }
    }
}
```

## Error handling

The implementation of a recursive descent parser described in the previous section allows you to check whether a given input file is correct or not. If an error occurs, the parser aborts its execution by throwing an exception and reporting that the result is incorrect. When the input file contains multiple errors, the parser only detects and reports the first one. In a compilation process, this forces the programmer to correct errors one by one without knowing in advance how many errors there are in total. To detect all the syntax errors in an input file, it is necessary to apply error-handling techniques that allow the parser to resynchronize after an error occurs so it can continue parsing the input.

Top-down parsing allows for easy error-handling techniques using synchronization tokens. The technique consists of analyzing each symbol in the grammar, considering whether it will be correct, and if a syntactical error is detected, advancing in the token chain until either the token that should be at the end of the symbol is consumed or the token corresponding to the beginning of the next symbol is reached. To handle errors, the syntactical parser must incorporate two fields that track the number of errors detected (_errorCount_) and the error message to display, grouping all detected errors (_errorMsg_). When a new error is detected, the _catchError()_ method must be called, which increments the error count and adds a description to the error message. The _skipTo()_ method must then be used to advance to one of the synchronization tokens.

```
    /**
     * Error counter
     */
    private int errorCount;

    /**
     * Error message
     */
    private String errorMsg;
	
    /**
     * Gets the error counter
     */
    public int getErrorCount()
    {
        return this.errorCount;
    }

    /**
     * Gets the error message
     */
    public String getErrorMsg()
    {
        return this.errorMsg;
    }
	
    /**
     * Stores a new error
     */
    private void catchError(Exception ex)
    {
        this.errorCount++;
        this.errorMsg += ex.toString();
    }

    /**
     * Synchronizes the token sequence
     */
    private void skipTo(int[] left, int[] right) 
    {
        boolean flag = false;
        if(prevToken.getKind() == EOF || nextToken.getKind() == EOF) flag = true;
        for(int i=0; i<left.length; i++)
            if(prevToken.getKind() == left[i]) flag = true;
        for(int i=0; i<right.length; i++)
            if(nextToken.getKind() == right[i]) flag = true;

        while(!flag) 
        {
            prevToken = nextToken;
            nextToken = lexer.getNextToken();
            if(prevToken.getKind() == EOF || nextToken.getKind() == EOF) flag = true;
            for(int i=0; i<left.length; i++)
                if(prevToken.getKind() == left[i]) flag = true;
            for(int i=0; i<right.length; i++)
                if(nextToken.getKind() == right[i]) flag = true;
        }
    }
```

To include error handling in the parser, the code associated with parsing a symbol must be wrapped in a try-catch block. If a syntax exception occurs, the error is captured and the parser is synchronized. For the example in the previous section, if the synchronization tokens for A are {_token10_} on the left and {_token11_, _token12_} on the right, the code would look like this.

```
    /**
     * Parses the <A> symbol
     * 
     * <A> ::= <B>  <C>  <D>
     * <A> ::= TOKEN7  <E>  TOKEN8  <F>
     * <A> ::= <G> TOKEN9
     */
    private void parseA() 
    {
        int[] lsync = { TOKEN10 };
        int[] rsync = { TOKEN11, TOKEN12 };
        try
        {
            int[] expected = { TOKEN1, TOKEN2, TOKEN3, TOKEN7, TOKEN4, TOKEN5 };
            switch(nextToken.getKind()) 
            {
            case TOKEN1:
            case TOKEN2:
            case TOKEN3:
                parseB();
                parseC();
                parseD();
                break;
            case TOKEN7:
                match(TOKEN7);
                parseE();
                match(TOKEN8);
                parseF();
                break;
            case TOKEN4:
            case TOKEN5:
                parseG();
                match(TOKEN9);
                break;
            default:
                throw new SyntaxException(nextToken,expected);
            }
        }
        catch(Exception ex)
        {
            catchError(ex);
            skipTo(lsync,rsync);
        }
    }    
```

## URIUM Top-Down parser

Considering the URIUM LL(1) grammar expressed in BNF notation and the prediction sets computed for each rule in the grammar, a recursive descent parser can be developed. The implementation of this parser is found in the **Parser** class, whose code is shown below. The class contains five private members: the lexical analyzer (_lexer_), the last recognized token (_prevToken_), the lookahead token (_nextToken_), the error counter (_errorCount_), and the error message aggregator (_errorMsg_). The main method of the class is called _parse()_ and executes the parsing process on the input file, recognizing the initial symbol of the grammar followed by the end of the file. You can verify whether the analysis was correct or not by checking if errors were found using the _getErrorCount()_ method.

The implementation of the top-down parser consists of generating a method for each non-terminal symbol in the grammar. The code for these functions is similar for all symbols, so only the function associated with the _CompilationUnit _symbol is shown as an example. Token recognition is represented by calls to the _match()_ method, which verifies that the look-ahead token matches the expected token and consumes it by requesting the next input token from the lexical analyzer. 

```
/**
 * Urium syntactic analyzer
 */
public class Parser implements TokenConstants {
	
    //----------------------------------------------------------------//
    //                         Private members                        //
    //----------------------------------------------------------------//

    /**
     * Lexical analyzer
     */
    private Lexer lexer;

    /**
     * Previous token
     */
    private Token prevToken;

    /**
     * Next token
     */
    private Token nextToken;

    /**
     * Error counter
     */
    private int errorCount;

    /**
     * Error message
     */
    private String errorMsg;

    //----------------------------------------------------------------//
    //                             Constructor                        //
    //----------------------------------------------------------------//

    /**
     * Constructor
     */
    public Parser(File file) throws IOException
    {
        this.lexer = new Lexer(file);
        this.prevToken = null;
        this.nextToken = lexer.getNextToken();
        this.errorCount = 0;
        this.errorMsg = "";
    }

    //----------------------------------------------------------------//
    //                           Public methods                       //
    //----------------------------------------------------------------//

    /**
     * Gets the error counter
     */
    public int getErrorCount()
    {
        return this.errorCount;
    }

    /**
     * Gets the error message
     */
    public String getErrorMsg()
    {
        return this.errorMsg;
    }
	
    /**
     * Parses the input file
     */
    public void parse()
    {
        int[] lsync = { };
        int[] rsync = { EOF };
        try
        {
            parseCompilationUnit();
            match(EOF);
        }
        catch(Exception ex)
        {
            catchError(ex);
            skipTo(lsync,rsync);
        }
    }
	
    //----------------------------------------------------------------//
    //                          Private methods                       //
    //----------------------------------------------------------------//

    /**
     * Consumes a token from the input stream
     */
    private void match(int kind) throws SintaxException 
    {
        if(nextToken.getKind() == kind) 
        {
            prevToken = nextToken;
            nextToken = lexer.getNextToken();
        }
        else throw new SyntaxException(nextToken,kind);
    }
	
    /**
     * Parses the <CompilationUnit> symbol
     * 
     * <CompilationUnit> ::= <InportClauseList> <UriumDecl>
     */
    private void parseCompilationUnit() 
    {
        int[] lsync = { };
        int[] rsync = { EOF };
        try
        {
            int[] expected = { IMPORT, LIBRARY, NATIVE };
            switch(nextToken.getKind()) 
            {
            case IMPORT:
            case LIBRARY:
            case NATIVE:
                parseImportClauseList();
                parseUriumDecl();
                break;
            default:
                throw new SyntaxException(nextToken,expected);
            }
        }
        catch(Exception ex)
        {
            catchError(ex);
            skipTo(lsync,rsync);
        }
    }	
  ...
}
           
```

Finally, the **UriumCompiler** class has been modified to include syntactic analysis. The new version looks for the "_Main.ur_" file in the working directory and parses it. If the syntactic analysis is successful, a file "_UriumcOutput.txt_" is generated with the message "_Correct_". If errors are detected, the file "_UriumcOutput.txt_" is generated with the message "_Incorrect_", and a file "_UriumCompilationErrors.txt_" is generated with a description of the detected errors.

```
public class UriumCompiler {

    //----------------------------------------------------------------//
    //                         Public methods                         //
    //----------------------------------------------------------------//

    /**
     * Entry point to the compiler
     */
    public static void main(String[] args) 
    {
        String path = (args.length == 0 ? System.getProperty("user.dir") : args[0]);
        File workingdir = new File(path);
		
        try
        {
            File mainfile = new File(workingdir, "Main.ur");
            Parser parser = new Parser(mainfile);
            parser.parse();
            if(parser.getErrorCount() == 0 ) 
            {
                printOutput(workingdir,"Correct");
            }
            else 
            {
                printError(workingdir, parser.getErrorCount(), parser.getErrorMsg());
                printOutput(workingdir,"Incorrect");
            }
        } 
        catch(Error err) 
        {
            printError(workingdir, 1, err.toString());
            printOutput(workingdir,"Incorrect");
        }
        catch(Exception ex) 
        {
            printError(workingdir, 1, ex.toString());
            printOutput(workingdir,"Incorrect");
        }
    }
		
  ...
}
```

## Examples

The source code for this lecture includes a directory called '_examples_' that contains several examples of applications programmed in URIUM. The '_Compilation\_scripts_' subdirectory includes the compiler ('_urimc.jar_') and a script file ('_compile.bat_') with the execution command. To run the compilation, copy these two files to the application directory and run the script.

The included examples are correct, so running the compiler generates the file '_UriumcOutput.txt_' with the message "_Correct._" To test error detection, the directory '_0.1\_3+2\_with\_errors_' has been included with a version of the '3+2' example that includes two errors. The code in the '_Main.ur_' file in this directory is as follows.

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
    int c= a b;           // Operator '+' is removed

    Console.print(a)      // Character ';' is removed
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

The compiler generates the file '_UriumCompilationErrors.txt_' with the following content:

```
[File Main.ur] 2 errors found:
Syntax exception at row 14, column 13.
  Found b
  while expecting one of
    *
    /
    %
    +
    -
    ==
    !=
    >
    >=
    <
    <=
    &&
    ||
    COMMA
    )
    ;
Syntax exception at row 17, column 4.
  Found Console
  while expecting ;.
```