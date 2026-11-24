LDA | Load Accumulator
:-- | :--
Description | The '**lda**' instruction is used to load a value into the '**A**' register from a numeric constant, another register, a variable, or the memory address of a variable if the variable name is prefixed with the '**#**' character. '**lda**' is one of only two instructions capable of accepting an offset from the start of the variable's memory block.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
lda&nbsp;constant | Load data from a numeric constant. | **2**
lda&nbsp;register | Load data from another register. | **3**
lda&nbsp;address | Load the memory address of a variable using the '**#variableName**' syntax. | **4**
lda&nbsp;pointer | Load the first value of a variable's memory block, using the memory address stored in the pointer as the variables reference. | **5**
lda&nbsp;variable | Load the first value of a variable's memory block. | **6**
lda&nbsp;pointer,&nbsp;register | Load a value from a variable's memory block, using the memory address stored in the pointer as the variable's reference, and the second register's value as an offset. | 7
lda&nbsp;variable,&nbsp;constant | Load a value from a variable's memory block using a numeric constant as an offset. | **8**
lda&nbsp;variable,&nbsp;register | Load a value from a variable's memory block using the value stored in another register as an offset. | **9**
lda&nbsp;variable,&nbsp;variable | Load a value from a variable's memory block using the first entry in another variable's memory block as an offset. | **10**


Notes
:--
A system error will occur if the offset given is outside the bounds of the variable's memory block.


[Return to Instruction Set Overview](Instruction-Set)

