RTS | Return From Subroutine
:-- | :--
Description | Adjusts the value of the program counter to that of the subroutine call position.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
rts | Returns to a position in code by adjusting the value of the program counter, restoring the program counter's prior position stored on the '**execution stack**' by the last subroutine call instruction. | **47**


Notes
:--
The '**rts**' instruction is considered a vital part of '**structured**' programming and is used as the termination line of all subroutines, excluding an '**IRQ**' which is discussed in the '**rti**' reference.


[Return to Instruction Set Overview](Instruction-Set)