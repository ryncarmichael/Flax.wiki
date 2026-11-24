MUL | Multiply
:-- | :--
Description | Used to multiply the value held in the '**A**' register with the passed value.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
mul constant | Multiplies the value held in the '**A**' register with the value of the passed constant. | **62**
mul register | Multiplies the value held in the '**A**' register with the value held in the passed register. | **63**
mul variable | Multiplies the value held in the '**A**' register with the first value held in the passed variable's memory block.<br><br>If you need to perform this action with a value held in a later offset of the variable memory block, you'd first need to load that value with the 'lda variable, offset' instruction and store that value elsewhere before proceeding. | **64**



[Return to Instruction Set Overview](Instruction-Set)