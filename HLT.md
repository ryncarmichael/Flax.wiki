HLT | Details
:-- | :--
Description | Halts the entire program and awaits a key press to resume.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
hlt | Halts the program and intermittently polls the keyboard to check for a key press.  Once a key press is detected, the program resumes as normal.<br><br> The '**hltPollingTime**' Key-Value pair controls the polling frequency. | **48**



Notes
:--
When the '**hlt**' instruction is first called, it erases any value stored in the '**A**' register.  If this value is important, you, as the programmer, need to store it elsewhere.<br><br>As with the '**in**' instruction, any bytes waiting in the keyboard buffer are consumed and stored in the '**A**' register.<br><br>If the awakening key code is required, it will already be in the keyboard buffer on resume; no additional '**in**' instruction is required.<br><br>The '**hlt**' instruction can be thought of as a replacement for the '**in**' instruction but one with the added functionality of halting the program and reducing CPU load at the same time.<br><br>It is also important to note that while the system is halted, so is any other code, including '**timers**', the '**IRQ**' system, and '**yield phasing**'.



[Return to Instruction Set Overview](Instruction-Set)