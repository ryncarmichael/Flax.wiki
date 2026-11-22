CSP | Details
:-- | :--
Description: | Clears the stack pointer, effectively erasing all values held on the stack.



Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :-:
csp | Clears the stack pointer, effectively erasing all values held on the stack. | **73**


Notes
:--
The '**csp**' instruction is an extremely '**dangerous**' instruction.  By using it, you are effectively erasing all values currently held on the stack. This can be problematic and could result in stack underflow conditions should there be a later instruction expecting a value to be present.  With good program design, there should be no reason this instruction would ever be required.



[Return to Instruction Set Overview](Instruction-Set)