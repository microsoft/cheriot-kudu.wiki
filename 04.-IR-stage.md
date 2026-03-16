# IR FIFO

The IR stage buffers instructions between fetch and issue.

Structure:

Fetch FIFO → alignment → IR FIFO → IR0 / IR1

## Functions

• decouple fetch from execution  
• maintain dual‑issue bandwidth  
• absorb branch bubbles

## IR registers

| Entry | Description |
|---|---|
| IR0 | oldest instruction |
| IR1 | next instruction |

IR0 has priority during issue.
