LEN | Get Variable length
:-- | :--
Description | Returns the number of elements stored within a variable's memory block.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
len&nbsp;variable | Returns the zero-based variable length by returning the '**maxOffset**' of the variable from the symbols table.  The '**A**' register is populated with the result. | **50**
len&nbsp;pointer | Returns the zero-based variable length by returning the '**maxOffset**' of the variable the address of which is stored in the pointer, | **51**


Notes
:--
This is useful for setting the length of a loop should there be a need to individually examine each value within the variable's memory block.


[Return to Instruction Set Overview](Instruction-Set)
