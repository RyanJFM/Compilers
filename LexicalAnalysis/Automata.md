## Finite Automaton.

terminology

State
- The current position or condition of the machine.

Start State
- Where the machine begins.

Transition
- A movement from one state to another after reading a character.

Accepting State
- A state where the machine can finish and accept a token.

*In diagrams, accepting states are usually represented using double circles*

Finite Automata

![automata_types](../media/automata_types.drawio.png)

##### DFA (Deterministic Finite Automata)

A DFA has at most ONE possible transition for a given state and input character.

![DFA_ex](../media/dfa_ex.png)

##### NFA  (Nondeterministic Finite Automaton)

An NFA can have multiple possible transitions for the same character.

It can also have somthin called **epsilon transition**
> An epsilon transition (ε-move) allows the machine to move between states WITHOUT reading an input character.

![DFA_ex](../media/nfa_ex.png)

[How does the lexer actually work](./how_a_lexer_works.md)

