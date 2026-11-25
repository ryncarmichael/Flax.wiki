STA | Store Accumulator
:-- | :--
Description | The '**sta**' instruction is used to store or copy the current value held within the '**A**' register into a variety of different locations.  It is one of only two instructions capable of writing data into a variable using an offset.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
sta&nbsp;register | Stores the value in the '**A**' register into a different register. | **11**
sta&nbsp;pointer | Stored the value in the '**A**' register into the first byte of a variable's memory block, whose address is stored in the pointer. | 12
sta&nbsp;variable | Stores the value in the '**A**' register into the first byte of a variable's memory block. | **13**
sta&nbsp;pointer,&nbsp;register | Stored the value in the '**A**' register into a specific byte of a variable's memory block, whose address is stored in the pointer, the second register is used as an offset. | **14**
sta&nbsp;variable,&nbsp;constant | Stores the value in the '**A**' register into a specific byte of a variable's memory block, using a numeric constant as an offset. | **15**
sta&nbsp;variable,&nbsp;register | Stores the value in the '**A**' register into a specific byte of a variable's memory block, using the value held in another register as an offset. | **16**
sta&nbsp;variable,&nbsp;variable | Stores the value in the '**A**' register into a specific byte of a variable's memory block, using the first byte of another variable as an offset. | **17**


Notes
:--
A system error will occur if the offset given is outside the bounds of the variable's memory block.


[Return to Instruction Set Overview](Instruction-Set)
