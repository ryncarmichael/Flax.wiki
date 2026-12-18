STB | Set True Byte
-- | --
Description | Sets the specified destination, as true, ie '**1**'.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
stb register | Loads the specified register with the value of '**1**'. | **80**
stb variable | Loads the first byte of a variable's memory block with the value of '**1**'. | **81**
stb word | Allows for easy setting of system flags such as '**debugEnabled**' | **82**

Notes
:--
This instruction is provided as a quick way of setting a flag in your Flax code as true, ie '**1**'. For example, in a game, you might set an item type flag to '**1**' to indicate it is in your inventory or has been destroyed.


[Return to Instruction Set Overview](Instruction-Set)
