## Introduction to Finite Automata

just beacause a regex like this exist does not mean it will repeatatly evaluate regex
```regex
[a-z][a-z0-9]*
```
>[!IMPORTAT]
the pattern is converted into **Finite Automation**

Consider this input:
```
hello
```

The machine reads:

![automata_types](../media/hello.drawio.png)

It processes one character at a time.

What happens?
1. Initially, we're at START.
2. We read h.
3. We move to ID.
4. We read e, and remain at ID.
5. We continue until the input ends.
Since ID is an accepting state, the string is accepted.

![fsm](../media/fsm1.png)

## DFA
The key rule: For a given state and input character, there can be at most ONE possible transition.

![fsm](../media/dfa.png)

If the machine is at START:
- Reads a letter → Goes to ID.
- Reads a digit → Goes to NUM.

## NFA

Unlike a DFA, an NFA can have:
- Multiple transitions for the same input character.
- Epsilon transitions (ε) : epsilon transition means the machine can move to another state WITHOUT reading an input character.

> [! NOTE]
Every NFA has an equivalent DFA.
Both can recognize exactly the same set of strings.
The conversion technique is called **Subset Construction**

### DFA Transition Table

we can represent a DFA using a **transition table**

| State | Letter, `_` | Digit | Other | Stop? |
|---|---|---|---|---|
| S | ID | NUM | - | No |
| ID | ID | - | - | ID |
| NUM | - | NUM | - | NUM |

we have three states:
- S: Start state.
- ID: Identifier state.
- NUM: Number state.

1.ex:- for the input
```
hello
```
| Character | Current State | Next State |
|---|---|---|
| h | S | ID |
| e | ID | ID |
| l | ID | ID |
| l | ID | ID |
| o | ID | ID |

2.ex:- for the input
```
123
```
| Character | Current State | Next State |
|---|---|---|
| 1 | S | NUM |
| 2 | NUM | NUM |
| 3 | NUM | NUM |

### What does Stop mean?

Look at the last column: **State Stop?**
| State | Stop? |
|---|---|
| S | No |
| ID | ID |
| NUM | NUM |
This tells us whether the current state represents an accepted token.

For example, if we finish reading hello and we're in ID, we can output:

```
(ID, "hello")
```

### maximal munch in action

![fsm](../media/mm.png)

for 
```
x <= y
```

1. It moves from S to LT.
2. LT is an accepting state.
3. But another transition is possible when it reads =.
4. It moves to LE.
5. LE is also an accepting state.
6. after this there is no valid one LE is accepted

for 
```
x < y
```
1. It reads <.
2. Moves to LT.
3. The next character is a space.
4. There is no valid transition for a space.
5. Therefore, it stops at LT

### One machine, four tokens

![fsm](../media/1m4t.png)

| Operator | Token |
|---|---|
| `=` | ASSIGN |
| `==` | EQ |
| `!` | NOT |
| `!=` | NE |

