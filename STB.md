STB | Set True Byte
-- | --
Description | Sets the specified destination, as true, ie '**1**'.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
stb register | Loads the specified register with the value of '**1**'. | **81**
stb variable | Loads the first byte of a variable's memory block with the value of '**1**'. | **82**
stb word | Set the specified system flag to true, with the exclusion of '**irqEnabled**' as this flag is dependant on the interrupt system being configured and additional checks being performed. | **83**

Notes
:--
This instruction is provided as a quick way of setting a flag in your Flax code as true, ie '**1**'. For example, in a game, you might set an item type flag to '**1**' to indicate it is in your inventory or has been destroyed.<br><br> If you attempt to set the enabled state of the '**irqEnabled**' flag a compile error will be displayed.  '**irqEnabled**' can only be modified with the '**sys**' instruction.


[Return to Instruction Set Overview](Instruction-Set)
