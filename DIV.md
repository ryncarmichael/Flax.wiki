DIV | Floating Point Division
:-- | :--
Description: | Used to divide the value held in the '**A**' register with the passed value.



Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
div&nbsp;constant | Divides the value held in the '**A**' register with the value of the passed constant. | **65**
div&nbsp;register | Divides the value held in the '**A**' register with the value held in the passed register. | **66**
div&nbsp;variable | Divides the value held in the '**A**' register with the first value held in the passed variable's memory block.<br><br>If you need to perform this action with a value held in a later offset of the variable memory block, you'd first need to load that value with the 'lda variable, offset' instruction and store that value elsewhere before proceeding. | **67**



Notes
:--
If a divide by zero condition occurs, then a '**Divide by Zero**' error may be displayed.<br><br>The '**flag**' '**divideByZeroErrorEnabled**' controls this behaviour.  If set to '**false**', a zero value will be returned instead.







[Return to Instruction Set Overview](Instruction-Set)