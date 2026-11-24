JSRZ | Jump to Subroutine on Zero
:-- | :--
Description | Adjusts the value of the program counter to the position of the specified label.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
jsrz label | Jumps to a position in code by adjusting the value of the program counter to that of the specified label if the value in the '**A**' register equals zero. At the same time, the current program counter position is appended to the execution stack. | **45**


Notes
:--
This is considered a '**structured**' jump and is used for jumping to a subroutine terminated with the '**rts**' instruction.


[Return to Instruction Set Overview](Instruction-Set)