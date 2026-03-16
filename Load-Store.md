Memory System

The load/store unit performs:

• address generation  
• bounds checks  
• permission checks  
• memory requests

## LSU pipeline

EX1 → address generation  
EX2 → bounds / permission checks  
MEM → request/response  
COMMIT → architectural visibility

## Load buffering

Load responses may arrive before commit.

A holding buffer stores the data until the instruction reaches commit.
