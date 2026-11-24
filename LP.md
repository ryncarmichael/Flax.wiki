LP | Loop
:-- | :--
Description | Adjusts the value of the program counter to the location of a label earlier in the code than the '**lp**' instruction if the value in the '**C**' register is greater than zero.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
lp label | Jumps to a label in code by adjusting the value of the program counter if the value held in the '**C**' register is greater than '**0**'. The value in the 'C' register is also decremented by one at the same time. | **36**


Notes
:--
The label being jumped to must be defined earlier in the code than the '**lp**' instruction; otherwise, a compile error will be generated.<br><br>As the loop counter '**C**' is evaluated at the end of the loop, the '**0**' value will also be counted within the loop range.  So for a loop of '**3**' you would place '**2**' in the '**C**' register. The upper and lower bounds of the range '**0–2**' would all be considered valid.<br><br>As all variables and data blocks are zero-based, this means you can use '**C**' as the index for examining the memory block.


[Return to Instruction Set Overview](Instruction-Set)
