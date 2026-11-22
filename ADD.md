ADD | Details
:-- | :--
Description: | Used to add the passed value to the value held in the '**A**' register.



Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--
add&nbsp;constant | Adds the value of the passed constant to the value held in the '**A**' register. | Bitcode:&nbsp;**56**
add&nbsp;register | Adds the value held in the passed register to the value held in the '**A**' register. | Bitcode:&nbsp;**57**
add&nbsp;variable | Adds the first value in a variable's memory block to the value held in the '**A**' register. If you need to perform this action with a value held in a later offset of the variable memory block, you'd first need to load that value with the '**lda variable, offset**' instruction and store that value elsewhere before proceeding. | Bitcode:&nbsp;**58**


[Return to Instruction Set Overview](Instruction-Set)