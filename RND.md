RND | Random
:-- | :--
Description | Replaces the value held in the '**A**' register with a random number.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
rnd | Replaces the value held in the '**A**' register with a random number between '**0**' and the current value. | **55**


Notes
:--
The '**rnd**' instruction requires a positive number larger than or equal to '**1**'. If that condition is not met, then the value in the '**A**' register will remain unchanged.  If the value held in the '**A**' register is a floating-point type, then only the integer portion will be evaluated.


[Return to Instruction Set Overview](Instruction-Set)