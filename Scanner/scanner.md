## From pattern to scanner

![tokens](../media/fixed.drawio.png)

| Stage | Purpose |
|---|---|
| Regex | Describes what tokens look like |
| NFA | Represents the patterns as a machine |
| DFA | Creates deterministic transitions |
| Scanner | Uses the DFA to recognize tokens |

