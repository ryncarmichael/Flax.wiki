POPA | Restore System Registers from Stack
:-- | :--
Description | Restores the values of all system registers previously placed on the stack with the '**pusha**' or with multiple '**push**' instructions, though in best practice it is wise not to mix the two.


Allowed&nbsp;Patterns | Details | BitCode:
:-- | :-- | :--:
popa | Restore the values of all system register previously stored on the stack. | **74**


Notes 
:--
Before proceeding, a check for a size mismatch of the stack will be performed.  If there are insufficient values on the stack, then a runtime error will occur.


[Return to Instruction Set Overview](Instruction-Set)
