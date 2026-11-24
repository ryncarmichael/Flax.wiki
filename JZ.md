JZ | Jump on Zero
:-- | :--
Description | Adjusts the value of the program counter to the position of the specified label.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
jz label | Jumps to a position in code by adjusting the value of the program counter to that of the specified label if the value in the '**A**' register equals zero. | **38**


Notes
:--
This is considered an '**unstructured**' jump and should not be used to jump in or out of a subroutine.


[Return to Instruction Set Overview](Instruction-Set)
