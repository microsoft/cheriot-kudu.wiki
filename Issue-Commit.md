Issue and Commit

Kudu uses:

• in‑order issue  
• parallel execution  
• in‑order commit

## Issue checks

An instruction may issue if:

• operands ready  
• pipeline available  
• no WAW hazard  
• scoreboard entry available

## Scoreboard

Tracks in‑flight instructions until commit.

Information stored:

• destination register  
• pipeline  
• completion status

## Commit

Ensures:

• precise exceptions  
• architectural ordering  
• correct state updates

ssuer State Machine

The issuer handles both normal instruction dispatch and special cases.

## Main states

| State | Purpose |
|---|---|
| DECODE | normal issue |
| WAIT_CMT | wait for earlier instructions |
| ISSUE_SPECIAL | perform serialized operation |
| WAIT_CMPLX | wait for complex instruction completion |

## Why FSM is required

Special operations include:

• interrupts  
• debug entry  
• CSR instructions  
• capability control flow

