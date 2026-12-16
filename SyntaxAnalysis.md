# Syntax analysis

Syntax Analysis is the process of checking whether a sequence of tokens follows the grammatical rules of a programming language <br>

The component responsible is called the **Parser**.

Example
Consider:
```
int x = 10 + 20;
```

The lexer produces:
```
INT ID ASSIGN NUM PLUS NUM SEMI
```
The parser checks whether this sequence follows the language grammar.<br>

If it does, the parser constructs a tree representing the structure called a **Parse Tree**

**Q. Why does structure matter?**
Consider:
```c
1 + 2 * 3
```

What should the answer be?<br>
There are two possibilities:<br>

Possibility A:
```
1 + (2 * 3)
```
Result = 7.<br>

Possibility B:
```
(1 + 2) * 3
```
Result = 9.

The tokens are exactly the same! <br>
But their structures are different. <br>
This why we need syntax analysis.<br>

# Context-Free Grammar (CFG)

**A Context-Free Grammar (CFG) defines the rules for constructing valid statements in a language.**

###### Components

**A. Terminals**
Terminals are the actual tokens that appear in the source code.<br>

```
NUM
+
-
*
/
(
)
```
**B. Non-terminals**
represent structures within the language.<br>
```
expr
term
factor
statement
```
**C. Production Rules**
define how non-terminals can be expanded.<br>

Example:
```
expr → expr + term
expr → term
```

The arrow → means "can be replaced by".<br>

For example:
```
expr → expr + term
```

Means an expression can consist of another expression, followed by +, followed by a term.