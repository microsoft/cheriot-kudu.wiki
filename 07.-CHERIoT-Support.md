# CHERIoT Support

Kudu implements CHERIoT capability instructions.

## Capability representation

Register file: compressed capability

Execution units: expanded capability

expand → operate → compress

## Capability checks

• tag validity  
• bounds checking  
• permission checking

## Special operations

Some capability instructions require serialized handling such as CJALR.
