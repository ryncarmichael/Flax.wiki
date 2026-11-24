MOD | Modulus Division
:-- | :--
Description | Used to perform a modulus division on the value in the '**A**' register.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
mod&nbsp;constant | Provides the remainder after dividing the passed constant into the value held in the '**A**' register. | **78**
mod&nbsp;register | Provides the remainder after dividing the value held in the named register into the value held in the '**A**' register. | **79**
mod&nbsp;variable | Provides the remainder after dividing the value held in the first byte of the named variable into the value held in the '**A**' register.  If you need to perform this action with a value held in a later offset of the variable memory block, you'd first need to load that value with the '**lda variable, offset**' instruction and store that value elsewhere before proceeding. | **80**


Notes 
:--
If a modulus divide by zero condition occurs, then a '**Modulus divide-by-zero error.**' error may be displayed.  The '**flag**' '**divideByZeroErrorEnabled**' controls this behaviour.  If set to '**false**', a zero value will be returned instead.


[Return to Instruction Set Overview](Instruction-Set)