CMP | Compare
:-- | :--
Description | Used to compare the number being passed to the value held in the '**A**' register.



Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
cmp&nbsp;constant | Compares the passed constant with the value in the '**A**' register. | **25**
cmp&nbsp;register | Compares the value held in the passed register with the value in the '**A**' register. | **26**
cmp&nbsp;variable | Compares the first element of a variable's memory block with the value held in the '**A**' register.<br><br>If you need to perform this action with a value held in a later offset of the variable memory block, you'd first need to load that value with the '**lda variable, offset**' instruction and store that value elsewhere before proceeding. | **27**



Notes
:--
A comparison works by subtracting the value in the '**A**' register from the value being passed.  This would result in the difference being loaded back into the '**A**' register, and the original value being lost.<br><br>You need to back up the value in the '**A**' register first if you require it to perform repeated comparisons, such as checking key codes.<br><br>Pushing the value onto the stack, a variable, or using the '**R0**' or '**R1**' registers are all acceptable solutions.<br><br>If the resulting value in the '**A**' register is '**0**', it indicates that both values were the same, equal.<br><br>The '**jz**' or '**jnz**' instructions could be considered as '**Jump when Equal**' or '**Jump when not Equal**'.



[Return to Instruction Set Overview](Instruction-Set)