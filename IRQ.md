IRQ | Trigger Interrupt
:-- | :--
Description | Forces the interrupt system to fire.



Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
irq | Forces the interrupt system to activate by triggering a yield phase and setting the interrupt trigger value to true. | **84**



Notes 
:--
Triggering a software interrupt with '**irq**' will also trigger a '**yield phase**', as interrupts only occur after a set number of yield phases.  You need to allow for other events which may also occur during the yield phase, such as a '**System Thread Yield**' or an '**autoPause**' if configured.<br><br>The software '**irq**' will only occur if the interrupt system is not already active, in which case it will be ignored.<br><br>The '**irq**' instruction cannot be entered in your code if no interrupt has been configured, in which case a compile error will occur.



[Return to Instruction Set Overview](Instruction-Set)