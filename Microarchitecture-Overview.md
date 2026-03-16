# 01 - Kudu Microarchitecture

## Overview
Kudu is a dual‑issue microarchitecture implementing **RV32 with CHERIoT capability extensions**.  
The core targets secure embedded systems while improving performance relative to simple scalar pipelines.

Execution model:

| Property | Description |
|---|---|
| Issue | In‑order |
| Execution | Parallel pipelines |
| Commit | In‑order |
| Issue width | 2 |
| Outstanding instructions | ~7 |

## Pipeline overview

IF → IR → ISSUE → EX1 → EX2 → COMMIT

| Stage | Description |
|---|---|
| IF | instruction fetch + prediction |
| IR | instruction buffering |
| ISSUE | hazard detection / dispatch |
| EX1 | early execution stage |
| EX2 | later execution stage |
| COMMIT | architectural state update |

## Execution resources

| Pipeline | Function |
|---|---|
| EX_A | integer + CHERIoT ops |
| EX_B | integer + CHERIoT ops |
| LSU | load/store |
| MULT | multiply/divide |

## Capability execution model

Capabilities are stored compressed in the register file.

Execution uses:

expand → operate → compress

## Design goals

• maintain simple pipeline semantics  
• support capability safety efficiently  
• keep hardware small and verifiable
