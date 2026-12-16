There are a few warnings generated during compilation.  Assembly is hard, and any mistakes found in code are usually considered serious, so warnings are rare.  Most warnings are based on code profiling to identify issues that can't be detected with pattern matching or syntactical checks.

The display of warnings can be suppressed with the '**@suppressWarnings**' compiler switch.


**Difference in subroutine calls to 'rts' instructions. Suggests unbalanced calls to 'rts' usage.**

> This warning is pretty self-explanatory.  During code profiling, a significant difference has been found in the number of jump instructions to corresponding return statements. This may be perfectly valid within the scope of your program.  The compiler is not capable of reading your mind.  It's just a warning that a difference has been found.  The default variance allowed before this warning is displayed is five.


**Multiple 'rts' instructions found without intervening labels..**

> This warning indicates that multiple '**rts**' instructions have been found without intervening labels, which is not considered good practise.  If the program counter was to overrun the first then execute another a possible execution stack underflow could occur resulting in a system error.


**Variable contains non-printable characters.**

> The variable or memory block being printed contains non-printable characters within or outside the ASCII range.


**No code has been detected within the IRQ subroutine.**

> Indicates that no code has been found within the IRQ subroutine, which seems illogical and would have a negative impact on performance.


**'rts' instruction found with no subroutine jump detected.**

> Return from subroutine instruction(s) have been found with out any detected subroutine jumps.  This may indicate a logic error or simply that you have commented out the jump for debugging purposes.