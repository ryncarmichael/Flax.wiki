YLD | Yield
:-- | :--
Description | Forces an immediate yield.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
yld | Forces an immediate '**yield phase**' by setting the yield phase trigger to true. | **84**


Notes
:--
When triggering a '**yield phase**', you need to allow for other events which may also occur during a yield phase, such as a '**System Thread Yield**' or an '**autoPause**' if configured.  The interrupt system trigger count will also be incremented, and it's possible an '**irq**' will only occur if the interrupt trigger threshold is reached and the interrupt system is enabled.<br><br>Manually triggering a yield has the effect of reducing the time between interrupts as they only occur after a set number of yield phases.  If you've configured your code to trigger an interrupt at set intervals, then triggering a yield in this fashion will affect that timing.


[Return to Instruction Set Overview](Instruction-Set)

