GT | Get Time
:-- | :--
Description | Retrieves the current Unix time stamp in milliseconds, and calculates the difference between the start and end times.  The main purpose is for the creation of inline timers.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--: 
gt&nbsp;word | Based on the word provided, either the current time or difference will be returned to the '**A**' register. | **49**


Notes
:--
The '**gt**' instruction is constrained to only accept specific worded constants, even if a numeric constant is provided with the correct value; a compile error will be displayed.


[Return to Instruction Set Overview](Instruction-Set)