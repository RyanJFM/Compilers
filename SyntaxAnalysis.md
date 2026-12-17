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

**Q. Why does structure matter?** <br>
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

#### Components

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

**D. Start Symbol**

The start symbol is where the grammar begins.<br>

For our arithmetic grammar:
```
expr
```

We start with expr and apply production rules to construct valid expressions.

### Let's put everything together

Consider this simple grammar:<br>
```
expr → expr + expr
expr → NUM
```
Let's understand it.<br>

We have two rules:<br>

Rule 1:
```
expr → expr + expr
```
An expression can contain two expressions joined by +.<br>

Rule 2:
```
expr → NUM
```
An expression can simply be a number.<br>

This grammar can generate:
```
5
5 + 3
1 + 2 + 3
```

Notice that a rule can refer to itself!

This is called a **recursive grammar rule**

> [!IMPORTANT]
You might see grammar written like this:<br>
```
expr → expr + expr | NUM
```
The | means OR.<br>

So this is equivalent to:
```
expr → expr + expr
expr → NUM
```

### summary

| Component | Meaning | Example |
|---|---|---|
| Terminal | Actual token | `NUM`, `+` |
| Non-terminal | Language structure | `expr`, `term` |
| Production | Rule defining structure | `expr → expr + expr` |
| Start symbol | Where parsing begins | `expr` |

G = ( V, Σ, P, S)

- V = Non-terminals
- Σ = Terminals
- P = Production rules
- S = Start symbol

# Topic 3 - Derivation and Parse Trees

### What is Derivation?
Derivation is the process of starting with the grammar's start symbol and repeatedly applying production rules until we generate the desired expression.

ex:-
```
expr → expr + expr
expr → expr * expr
expr → NUM
expr → (expr)
```

Here:
- expr is a non-terminal.
- NUM, +, *, ( and ) are terminals.
We want to generate:

```
1 + 2 * 3
```

Step-by-step derivation
We start with the start symbol:
```
expr
```

Step 1: Apply:
```
expr → expr + expr
```
Result:
```
expr + expr
```
Step 2: Replace the leftmost expr with NUM.
```
NUM + expr
```
Step 3: Replace the remaining expr with:
```
expr * expr
```
Result:
```
NUM + expr * expr
```
Step 4: Replace the remaining expressions with numbers.
```
1 + 2 * 3
```
We've successfully generated our expression!

### What is a Parse Tree?
A parse tree is a tree representation of how an expression was generated using grammar rules.<br>

Let's use the same expression:
```
1 + 2 * 3
```
Its parse tree could look like this:

![automata_types](./media/wings.png)

Let's understand it.
- The top node is called the root.
- The bottom nodes are called leaves.
- The intermediate nodes represent grammatical structures.

If we read the leaves from left to right, we get:
```
1 + 2 * 3
```
That's our original expression!

> [!IMPORTANT]
> A **derivation** describes the steps used to generate an expression.<br>
> A **parse tree** visually represents those steps.

## Ambiguous Grammars

By using our 'grammar'
```
expr → expr + expr
expr → expr * expr
expr → NUM
```
Consider:
```
1 + 2 * 3
```

We can construct TWO different parse trees using the same grammar.

![automata_types](./media/ambg.png)

The same expression produces two different interpretations!<br>
This happens because our grammar doesn't specify which operator has higher precedence.<br>

**Ambiguous Grammar** : A grammar is ambiguous if at least one input string can produce more than one distinct parse tree.

## How do we solve Ambiguous Grammars

1. Operator Precedence
2. Operator Associativity

**Operator Precedence**<br>
Determines which operator binds more tightly.<br>

For example:
```
1 + 2 * 3
```
Multiplication has higher precedence than addition.<br>

Therefore:
```
1 + (2 * 3)
```

## precedence order
| Priority | Operators | Description |
|---|---|---|
| Higher | `!`, unary `-` | Unary |
| | `*`, `/`, `%` | Multiplication |
| | `+`, `-` | Addition |
| | `<`, `<=`, `>`, `>=` | Relational |
| | `==`, `!=` | Equality |
| | `&&` | Logical AND |
| | `||` | Logical OR |
| Lower | `=` | Assignment |


**Operator Associativity**<br>

Determines how operators of the **SAME precedence** are grouped.<br>

For example:
```
10 - 4 - 3
```

Subtraction is left-associative.<br>

Therefore:
```
(10 - 4) - 3
```
Not:
```
10 - (4 - 3)
```

### pipeline

![automata_types](./media/ew.drawio.pngpng)

## Operator Precedence & Associativity

lets look at operator Precedence first it determines which operator gets evaluated first. <br>
```c
2 + 3 * 4
```

### Left Associativity vs Right Associativity

**Left Associativity** <br>
Evaluate from LEFT to RIGHT.
```
10 - 4 - 2
```
Becomes:<br>
```
(10 - 4) - 2
```
Then:<br>
```
6 - 2 = 4
```

**Right Associativity**<br>
Evaluate from RIGHT to LEFT.
```
10 - 4 - 2
```
Becomes:
```
10 - (4 - 2)
```
Then:
```
10 - 2 = 8
```
| Operator | Associativity |
|---|---|
| `+`, `-` | Left to right |
| `*`, `/`, `%` | Left to right |
| `<`, `>`, `<=`, `>=` | Left to right |
| `==`, `!=` | Left to right |
| `&&`, `||` | Left to right |
| `=` | Right to left |
| Unary `!`, `-` | Right to left |

## implementing precedence

Instead of putting every operator into one grammar rule, we create different levels.<br>

Consider:
```
expr
term
factor
```

Each represents a different level of precedence.

## we introduce
```
expr   → expr + term | expr - term | term

term   → term * factor | term / factor | factor

factor → NUM | ( expr )
```
Let's understand it. <br>

**A. Expression (expr)**
```
expr → expr + term
     | expr - term
     | term
```
This handles:
- Addition
- Subtraction

**B. Term (term)**
```
term → term * factor
     | term / factor
     | factor
```
This handles:
- Multiplication
- Division

**C. Factor (factor)**
```
factor → NUM
       | ( expr )
```
This handles:
- Numbers
- Parenthesized expressions

**expr contains term, and term contains factor.**

![automata_types](./media/hierarchu.png)

since *multipication* is at term level it binds more than *addition* in term level

![automata_types](./media/graph1.png)

The important thing is that multiplication stays inside the term.<br>

Therefore, the expression is interpreted as:
```
2 + (3 * 4)
```
## Recursive Descent Parsing

**Recursive Descent Parsing** is a parsing technique where we use functions to implement grammar rules.

we can translate out grammar into functions

```
expr   → expr + term | expr - term | term

term   → term * factor | term / factor | factor

factor → NUM | ( expr )
```

| Grammar rule | Function |
|---|---|
| `expr` | `expr()` |
| `term` | `term()` |
| `factor` | `factor()` |

## How do the functions work together?

Imagine the parser receives these tokens:<br>
```
NUM(2) PLUS NUM(3) MULTIPLY NUM(4)
```

The parsing process starts by calling:<br>
```c
expr()
```
But expr() needs to recognize terms.<br>

So it calls:
```c
term()
```
And term() needs to recognize factors.

So it calls:
```c
factor()
```
The relationship looks like this:

![automata_types](./media/function_calling.png)

After recognizing the first factor, the functions return and continue processing the remaining operators and operands.

**Q. Why is it called Recursive Descent?**<br>
Recursive: Functions can call themselves, directly or indirectly.<br>
Descent: Parsing starts from the grammar's highest-level rule and moves down towards smaller structures.<br>

**Q. How does the parser read tokens?**

Before implementing the functions, we need two important helper functions.<br>

**A.** peek()<br>
peek() looks at the next token WITHOUT consuming it.<br>

Imagine our tokens are:<br>
```
NUM(2) PLUS NUM(3)
```
Initially:
```
Position = 0
```
Calling:
```python
peek()
```
Returns:
```
NUM(2)
```
But the position remains 0.<br>

Think of peek() as looking through a window without moving forward.<br>

**B.** expect()
expect() checks whether the next token is what we expect.<br>

For example:
```python
expect("NUM")
```
> [!IMPORTANT]
>If the next token is NUM, it consumes that token and advances the position.<br>
>If the next token isn't NUM, it reports a syntax error.<br>

### Difference

| Function | Purpose | Consumes token? |
|---|---|---|
| `peek()` | Inspect next token | No |
| `expect()` | Check and consume token | Yes |

## Understanding the token position & how the parser moves through the input

Consider:
```
NUM(2) PLUS NUM(3)
```
Initially:
```
Tokens:   NUM(2) PLUS NUM(3)
Position:  0
```
After:
```
expect("NUM")
```
We get:
```
Tokens:   NUM(2) PLUS NUM(3)
Position:       1
```
- The token at position 0 has been consumed.

Now peek() returns:
```
PLUS
```
**This is how the parser moves through the input.**

## How do we implement factor()?

```
factor → NUM | ( expr )
```

for this..<br>

**Case 1: Number**<br>

If the next token is NUM, consume it and return a number node.<br>

**Case 2: Parenthesized expression**<br>

If the next token is (:
1. Consume (.
2. Parse the expression inside.
3. Expect ).
4. Return the resulting expression.

### Here's the Python implementation:

```python
def factor():
    if peek().kind == "NUM":
        return Number(expect("NUM").value)

    elif peek().kind == "LPAREN":
        expect("LPAREN")
        node = expr()
        expect("RPAREN")
        return node

    else:
        raise SyntaxError("Expected a number or '('")
```

Let's understand the important part:
```python
node = expr()
```
Notice that **factor()** calls **expr()**<br>

This is necessary because parentheses can contain complete expressions.<br>

For example:<br>
```
(2 + 3) * 4
```
The parser needs to parse 2 + 3 before continuing with multiplication.<br>

### Our parser will eventually look like this

![automata_types](./media/updated_parser.png)