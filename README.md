# mini-c-compiler

A complete, single-file educational compiler for a subset of the C language written in Python. It supports three selectable parsing strategies, semantic analysis with scoped symbol tables, three-address code (3AC) generation, and basic block optimizations.

## Project Structure

```text
.
├── compiler.py      # Main compiler script (Lexer, Parsers, Semantic Analyzer, Optimizer)
├── test1.c          # Sample test file 1
├── test2.c          # Sample test file 2
└── tests/           # Auto-generated directory when running the built-in --test suite
```

## Features

1. **Lexical Analysis (Scanner)**
   - Tokenizes keywords (`int`, `float`, `for`), identifiers, integer/float literals, relational operators (`<=`, `>=`, `==`, `!=`, `<`, `>`), and symbols.
   - Ignores whitespace, single-line comments (`//`), multi-line comments (`/* ... */`), and preprocessor directives (`#...`).
   - Reports malformed numbers, illegal characters, and unterminated comments.

2. **Syntax Analysis (3 Selectable Parsers)**
   - **LL(1) Table-Driven (`ll1`)**: Builds `FIRST`, `FOLLOW`, and parsing tables directly from the CFG text, with panic-mode error recovery.
   - **Recursive Descent (`rd`)**: Predictive top-down parser showing the call stack and left-most derivation.
   - **SLR(1) Bottom-Up (`slr`)**: Constructs LR(0) item sets, `ACTION`/`GOTO` tables, and displays shift/reduce steps and right-most derivation.

3. **Semantic Analysis & 3AC Generation**
   - Supports nested block scoping and variable shadowing.
   - Checks for undeclared variables, duplicate declarations, type mismatches (assigning `float` to `int`), invalid `%` operands, division/modulo by constant zero, and invalid `for` loop conditions.
   - Emits Three-Address Code (3AC) with automatic `int`-to-`float` conversions (`i2f`).

4. **Optimization**
   - Constant propagation and constant folding within basic blocks.
   - Dead-code elimination for unused temporary variables (`$t*`).

## Supported Grammar

```text
Program  -> StmtList
StmtList -> Stmt StmtList | eps
Stmt     -> Decl | Assign ; | For | { StmtList }
Decl     -> Type id Init DeclTail ;
Type     -> int | float
Init     -> = Expr | eps
DeclTail -> , id Init DeclTail | eps
Assign   -> id = Expr
For      -> for ( Assign ; Cond ; Assign ) Stmt
Cond     -> Expr RelTail
RelTail  -> relop Expr | eps
Expr     -> Term ExprTail
ExprTail -> + Term ExprTail | - Term ExprTail | eps
Term     -> Factor TermTail
TermTail -> * Factor TermTail | / Factor TermTail | % Factor TermTail | eps
Factor   -> ( Expr ) | - Factor | id | intnum | floatnum
```

## Usage

Make sure you have Python 3 installed.

### Running on Your Test Files

Run the compiler on `test1.c` or `test2.c` using a specific parser:

```bash
# Interactive parser selection menu
python compiler.py test1.c

# Specify a parser directly (ll1 | rd | slr)
python compiler.py test1.c --parser ll1
python compiler.py test2.c --parser slr

# Run without printing the derivation trace and parse tree
python compiler.py test1.c --parser rd --no-trace
```

### Running the Built-in Test Suite

The compiler includes 10 built-in test cases (valid programs plus lexical, syntax, and semantic error cases) tested across all 3 parsers (30 checks total):

```bash
python compiler.py --test
```

Running this command will also generate a `tests/` directory containing the individual `.c` test files.

## Compiler Output

For a valid input file, the compiler prints:
- Numbered source code
- Token stream and scanner-collected identifier line numbers
- Parser derivation steps and parse tree (unless `--no-trace` is passed)
- Symbol table (`name`, `type`, `scope`, `line`, `col`)
- Raw Three-Address Code (3AC)
- Optimized Three-Address Code (3AC)
