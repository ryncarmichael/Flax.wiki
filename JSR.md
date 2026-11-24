JSR | Jump to Subroutine
:-- | :--
Description | Adjusts the value of the program counter to the position of the specified label.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
jsr label | Jumps to a position in code by adjusting the value of the program counter to that of the specified label, at the same time the current program counter position is appended to the execution stack. | **44**


Notes
:--
This is considered a '**structured**' jump and is used for jumping to a subroutine terminated with the '**rts**' instruction.


[Return to Instruction Set Overview](Instruction-Set)
