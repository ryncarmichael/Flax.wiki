PUSH | Stack Push operation
:-- | :--
Description | Place the value of the specified constant, register or variable onto the stack.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
push constant | Places a numeric constant on the stack. | **20**
push register | Places the value held in the specified register on the stack. | **21**
push variable | Places the first byte of a variable's memory block onto the stack. | **22**


Notes
:--
If you wished to place a later byte offset from the start of the variable's memory block, then you would need to first load that value into the '**A**' register using the required offset, then '**push**' the content of the '**A**' register onto the stack.


[Return to Instruction Set Overview](Instruction-Set)
