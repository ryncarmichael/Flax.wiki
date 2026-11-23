IDIV | Integer Division
:-- | :--
Description | Integer Division.  Used to divide the value held in the '**A**' register by the passed value but only return the whole number portion.



Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
idiv&nbsp;constant | Divides the value held in the '**A**' register with the value of the passed constant. | **68**
idiv&nbsp;register | Divides the value held in the '**A**' register with the value held in the passed register. | **69**
idiv&nbsp;variable | Divides the value held in the '**A**' register with the first value held in the passed variable's memory block.<br><br>If you need to perform this action with a value held in a later offset of the variable memory block, you'd first need to load that value with the '**lda variable, offset**' instruction and store that value elsewhere before proceeding. | **70**


Notes 
| :--
An integer division '**truncates**' the result of the division, returning only the whole number portions of the number.  This is a better approach than using '**Floor**' or '**Round**' to provide the integer portion.<br><br>If a divide by zero condition occurs, then a '**Divide by Zero**' error may be displayed.<br><br>The '**flag**' '**divideByZeroErrorEnabled**' controls this behaviour.  If set to '**false**', a zero value will be returned instead.


[Return to Instruction Set Overview](Instruction-Set)