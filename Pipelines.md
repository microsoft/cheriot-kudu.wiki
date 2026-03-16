# Kudu Pipeline

## Conceptual pipeline

IF → IR → ISSUE → EX1 → EX2 → COMMIT

## IF stage
Responsible for:

• PC generation  
• branch prediction  
• fetch requests  
• prefetch buffering

## IR stage

Two visible entries:

IR0 (older)  
IR1 (younger)

These feed the issue stage.

## ISSUE stage

Performs:

• register hazard detection  
• pipeline selection  
• forwarding selection  
• scoreboard insertion

## Execution stages

### EX1
• ALU operations  
• branch resolution  
• address generation

### EX2
• load/store checks  
• later ALU operations  
• writeback preparation

## Commit

All instructions commit in order to preserve precise exceptions.
