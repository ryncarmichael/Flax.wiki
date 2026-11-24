RTI | Return From Interrupt
:-- | :--
Description | Adjusts the value of the program counter to its prior position when the '**IRQ**' was triggered.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
rti | Returns to a position in code by adjusting the value of the program counter, restoring the program counter's prior position stored on the '**execution stack**' when the '**IRQ**' was triggered.  At the same time, the internal '**irqActive**' register is set to false. | **76**


Notes
:--
Unlike other '**structured**' or '**unstructured**' jump instructions or even the '**rts**' instruction, '**rti**' restores the program counter to the exact position it was at the time the '**IRQ**' was triggered, not the line after as in all other cases.


[Return to Instruction Set Overview](Instruction-Set)