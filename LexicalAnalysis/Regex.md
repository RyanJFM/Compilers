### Regular Expressions (Regex)

we use regex to identify patterns 

There are 3 fundamental operations in regex

- Concatenation

ex:-
```
ab
```
especially looks for the pattern *ab* and noting else

- Alternation

ex:-
```
    a|b
```
it searches for either *a* or *b*

- Repetition

ex:-
```
    a*
```

zero or more occurances of a such as *[ ε, a, aa, aaaa, aaaaa..]*

| Symbol | Meaning |
|---|---|
| `a*` | Zero or more a's |
| `a+` | One or more a's |
| `a?` | Zero or one a |
| `a|b` | a OR b |
| `()` | Grouping |

##### examples of regex matches
-------------------------------

1. **[0-9]+** 

matches
```
    0
    1
    42
    12345
```
does not match
```
    abc
    12a
```

2. **[A-Za-z_][A-Za-z0-9_]\***

[A-Za-z_] means
The first character must be:
- A lowercase letter.
- An uppercase letter.
- An underscore.

[A-Za-z0-9_]* means 
After the first character, we can have zero or more:
- Letters.
- Digits.
- Underscores.

3. **a(b|c)\*d**

- Must start with a.
- Can contain zero or more b or c characters.
- Must end with d

| String | Matches? | Reason |
|---|---|---|
| `ad` | YES | Starts with a, no middle characters, ends with d |
| `abd` | YES | Contains b in the middle |
| `acd` | YES | Contains c in the middle |
| `abccd` | YES | Contains b, c, c |
| `bd` | NO | Doesn't start with a |
| `abc` | NO | Doesn't end with d |

[Automata](./Automata.md)

