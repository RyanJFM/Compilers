## Lexical Analysis
process of converting a sequence of characters into a sequence of tokens.
the Lexical Analyer is also called the **scanner**

ex:-
```
    int count = 10;
```
1. Lexeme
equence of characters found in the source code.

```
    int
    count
    =
    10
    ;
```

2. Token

A token is the output produced by the lexer.

it contains
- Token kind
- Lexeme
- Line number

ex:- 
```
    (INT, "int", 1)
    (ID, "count", 1)
    (ASSIGN, "=", 1)
    (NUM, "10", 1)
    (SEMI, ";", 1)
```

3. Token Kind

Token kind describes the *CATEGORY* of a lexeme.

| Lexeme | Token kind |
|---|---|
| `int` | INT |
| `float` | FLOAT |
| `count` | ID |
| `total` | ID |
| `10` | NUM |
| `25` | NUM |
| `=` | ASSIGN |

*count* and *total* are different lexemes but they have the same token kind **ID** it is because both are variables

[Regex](./Regex.md)

