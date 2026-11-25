SYS | System Call
:-- | :--
Description | Used for setting either system-level flags or key-value pairs.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
sys word, word | Sets the specified system flag or key value pair to true or false or with the value held within the '**A**' register.  The new value needs to be loaded into the '**A**' register before the '**sys**' instruction is called. | **52**


Notes
:--
The '**sys**' instruction is constrained to only accept specific worded constants.  If a numeric constant is provided, even if of the correct value, a compile error will occur.


[Return to Instruction Set Overview](Instruction-Set)