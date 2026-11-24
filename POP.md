POP | POP Value off Stack
:-- | :--
Description | Retrieves the last value placed onto the stack and stores it in the specified destination.  At the same time, the last value on the stack is removed, and the stack length is decreased by one.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
pop register | Retrieves the last value on the stack and stores it in the specified register. | **23**
pop variable | Retrieves the last value on the stack and stores it in the first memory address of a variable's memory block. | **24**


Note 
:--
If you wished to place the value into another location within the variable's memory block, then you would first need to '**pop**' the value into the '**A**' register, then use the '**sta**' instruction with an offset to store the value at the exact position in the memory block of the destination variable.<br><br>With all '**push**' and '**pop**' operations, be aware that the stack works with a last-on, first-off configuration.  You need to take this into consideration when using '**pop**' to restore multiple values.  They need to be restored in the reverse order to that which was used to place the values on the stack.


[Return to Instruction Set Overview](Instruction-Set)