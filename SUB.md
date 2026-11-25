SUB | Subtract
:-- | :--
Description | Used to subtract the passed value from the value held in the '**A**' register.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
sub constant | Subtracts the value of the passed constant from the value held in the '**A**' register. | **59**
sub register | Subtracts the value held in the passed register from the value held in the '**A**' register. | **60**
sub variable | Subtracts the first value in a variable's memory block from the value held in the '**A**' register.  If you need to perform this action with a value held in a later offset of the memory block, you'd first need to load that value with the '**lda variable,&nbsp;offset**' instruction and store that value elsewhere before proceeding. | **61**


[Return to Instruction Set Overview](Instruction-Set)