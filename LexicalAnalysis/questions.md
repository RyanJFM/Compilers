### Question 1

Consider:
```c
int count1 = 25;
```
Identify the token kind of each lexeme.

| Lexeme | Token Kind |
|---|---|
| `int` | INT |
| `count1` | ID |
| `=` | ASSIGN |
| `25` | NUM |
| `;` | SEMI |

### Question 2

Which of these are valid identifiers according to the regex?

```regex
[A-Za-z_][A-Za-z0-9_]*
```
(A). count <br>
B. 2count <br>
(C). _value <br>
(D). my_var123 <br>
E. 123 <br>

### Question 3

What does this regex match?
```regex
a(b|c)*
```

A. Only a <br>
(B). a, ab, ac, abb, acc, etc. <br>
C. Only b and c <br>
D. Any string <br>

### Question 4

What is the output of the lexer for:

```c
iffy >= 10
```
by the rules of : 
- Maximal munch
- Priority

```
iffy : maximal munch
iffy : maximal munch
>= : maximal munch
10
```

### Question 5

Which component detects each error?
(1). An unknown character @.
2. A valid token sequence arranged incorrectly. 
> [!IMPORTANT]
> 2. is caught by the praser
