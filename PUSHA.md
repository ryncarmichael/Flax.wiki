PUSHA | Stack Pusha operation
:-- | :--
Description | Places the values of all system registers onto the stack.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
pusha | Places the current values of all system registers onto the stack. | **73**


Notes
:--
Before proceeding, a check of the free space on the stack will be performed.  If there is insufficient stack space available to store all system registers, then a runtime error will occur.


[Return to Instruction Set Overview](Instruction-Set)
