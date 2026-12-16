## How a Lexer works

![tokens](../media/flowOfLexer.drawio.png)

**Steps**
1. define Regex patterns for tokens
2. the Regex is converted into NFA
3. the NFA is converted into DFA
4. The scanner uses the DFA to run over the source code and identify the *tokens* 

The scanning takes Linear time **O(n)**

---------------------------------------------------------------------------

![tokens](../media/2rules.png)

### Maximal Munch

``` C
iffy>=10
```
the lexer produces 
```
iffy
>=
10
```
it does not split **iffy** and **=>** because they are the **longest prefix match**

### Priority

what if **if** gets matched?

it has 2 matches
1. keyword 'if'
2. regex extraction '[A-Za-z_][A-Za-z0-9_]*'

keywords are more prioritized than regex matches

## Comments, Spaces and Lexical Errors

1. Spaces and Newlines
```C
int count = 10;
```
The spaces are ignored by the lexer and it produces
```
INT
ID
ASSIGN
NUM
SEMI
```
> [!NOTE]
> lexer still keep track of line numbers for error reporting.

2. Comments
```C
// This is a comment

int count = 10;
```
The comment is ignored.

> However, the lexer still needs to process the comment to find where it ends and maintain correct line numbers.

3. Lexical Errors

A lexical error occurs when the lexer encounters characters that cannot begin any valid token.

For example:
```C
    @ count = 10;
```
If @ is not allowed by the language, the lexer reports an error.

consider

```C
while x = ;
```

even tho everything is a valid token this is not a **lexical error** 
it is a syntax error detetcted by the **parser**

##### Lexical analyzer overall example

```C
// add up 1 to 10
int total = 0;
int count = 1;

while (count <= 10) {
    total = total + count;
    count = count + 1;
}
```

After going through the lexer it produces:

| Lexeme | Token Kind |
|---|---|
| `int` | INT |
| `total` | ID |
| `=` | ASSIGN |
| `0` | NUM |
| `;` | SEMI |
| `int` | INT |
| `count` | ID |
| `=` | ASSIGN |
| `1` | NUM |
| `;` | SEMI |
| `while` | WHILE |
| `(` | LPAREN |
| `count` | ID |
| `<=` | LE |
| `10` | NUM |
| `)` | RPAREN |
| `{` | LBRACE |
| `total` | ID |
| `=` | ASSIGN |
| `total` | ID |
| `+` | PLUS |
| `count` | ID |
| `;` | SEMI |
| `count` | ID |
| `=` | ASSIGN |
| `count` | ID |
| `+` | PLUS |
| `1` | NUM |
| `;` | SEMI |
| `}` | RBRACE |

> [!NOTE]
- The comment disappeared.
- Spaces disappeared.
- Newlines disappeared.
- The remaining lexemes became token

[Questions](./questions.md)