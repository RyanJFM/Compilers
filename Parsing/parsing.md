## Syntax Analysis

![automata_types](../media/compiler_pipeline.drawio.png)

We've already learned how the lexer converts source code into tokens.<br>
lexer does not care about the arrangement of the tokens its the parsers responsiblity

What is Syntax Analysis?
Syntax analysis is the process of checking whether a sequence of tokens follows the grammatical rules of a programming language.

The component responsible is called the:
- Parser
- Syntax Analyzer

**What is a Parse Tree?**

A parser doesn't just check whether an expression is valid. <br>
It can also construct a tree representing its structure.<br>

Consider:
```c
5 + 3
```
A simplified parse tree could look like this:

![automata_types](../media/parse_tree.png)

This tree represents how the expression is constructed. <br>

Why is this useful? <br>

Because the compiler needs to understand the relationships between different parts of the program.

### Lexer vs Parser

| Lexer | Parser |
|---|---|
| Reads characters | Reads tokens |
| Produces tokens | Checks token structure |
| Uses regular expressions | Uses grammar rules |
| Uses finite automata | Uses parsing algorithms |
| Detects lexical errors | Detects syntax errors |

### Understanding the terminology

##### A. Terminals

Terminals are the actual symbols that appear in the final input.

For example:
```
+  -  *  /  (  )  10
```
These are terminals.<br>
They cannot be replaced by other grammar rules.

##### B. Non-terminals

Non-terminals are symbols that represent grammatical structures.
```
Examples:
Expression
Number
Statement
Term
Factor
```

They can be expanded using grammar rules.

##### C. Production Rules
Production rules describe how non-terminals can be replaced.

Example:
```
Expression → Expression + Number
Expression → Number
```
The arrow means "can be replaced by".

##### D. Start Symbol
The start symbol is where the parsing process begins.

For example: <br>
```
Expression
```
We start with Expression and repeatedly apply grammar rules until we generate the input.<br>
Summary<br>
| Symbol | Meaning |
|---|---|
| V | Set of non-terminals |
| Σ | Set of terminals |
| P | Production rules |
| S | Start symbol |

##### E. Let's generate an expression using grammar

This is called **Derivation**

Consider this grammar:

- E = Expression
- N = Number

```
E → E + N
E → N
N → 0
N → 1
N → 2
```

Where:
- E = Expression
- N = Number

Let's generate:
```
1 + 2
```
We start with:
```
E
```
Apply the first rule:
```
E → E + N
```
Now we have:
```
E + N
```
Replace the first E using:
```
E → N
```
Now:
```
N + N
```
Replace the first N with 1:
```
1 + N
```
Replace the remaining N with 2:
```
1 + 2
```
DONE!

We've generated a valid expression using our grammar.

##### Parse Tree

![automata_types](../media/1+2.png)

Let's understand the tree.
- The root is E, our starting symbol.
- The internal nodes represent grammar structures.
- The leaf nodes represent terminals.
Reading the leaf nodes from left to right gives:
```
1 + 2
```

#### Why is it called Context-Free?
This is an interesting part.<br>

A context-free grammar allows a non-terminal to be replaced using its production rule regardless of the surrounding symbols.<br>

For example:
```
E → E + N
```
Whenever we encounter E, we can apply this rule. <br>

We don't need to check what comes before or after it. <br>

That's why it's called context-free.

##### Ambiguous Grammar
Now let's look at something interesting.<br>

Consider:
```c
a + b * c
```
We know multiplication should happen before addition.<br>

Therefore, the correct interpretation is:<br>
```c
a + (b * c)
```
But imagine our grammar doesn't define operator precedence.<br>

It might allow two different interpretations:<br>

Interpretation 1:
```
       +
      / \
     a   *
        / \
       b   c
```

Meaning:<br>
```c
a + (b * c)
```
Interpretation 2:
```
       *
      / \
     +   c
    / \
   a   b
```
Meaning:
```
(a + b) * c
```
Both trees represent different interpretations of the same input.<br>
If a grammar allows multiple parse trees for the same string, it is called an **Ambiguous Grammar**<br>

Why is this a problem?<br>
Because the compiler needs to know exactly how an expression should be interpreted.<br>
We solve this using grammar design and rules such as operator **precedence and associativity**