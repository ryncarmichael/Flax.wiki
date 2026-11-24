JSRNZ | Jump to Subroutine when not Zero
:-- | :--
Description | Adjusts the value of the program counter to the position of the specified label.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
jsrnz label | Jumps to a position in code by adjusting the value of the program counter to that of the specified label if the value in the '**A**' register is not equal to zero. At the same time, the current program counter position is appended to the execution stack. | **46**


Notes 
:--
This is considered a '**structured**' jump and is used for jumping to a subroutine terminated with the '**rts**' instruction.


[Return to Instruction Set Overview](Instruction-Set)