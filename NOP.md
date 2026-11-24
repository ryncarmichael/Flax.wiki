NOP | No Operation
:-- | :--
Description | As the title suggests, a '**nop**' is essentially an empty CPU cycle where nothing occurs, though that might at first seem like a useless instruction. A '**nop**' can be inserted to add additional CPU cycles should more accurate timing be required.  The execution of a '**nop**' only takes a fraction of a millisecond, so they can be useful in this regard.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
nop | Performs an empty CPU cycle. | **0**


[Return to Instruction Set Overview](Instruction-Set)