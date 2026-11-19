**No 'rti' instruction found with '_irq:' label set.**

> Unlike a normal subroutine, the '**_irq**' subroutine must be terminated with an '**rti**' (return from interrupt) instruction. There is a significant difference in the clean-up process when the interrupt code terminates, hence the requirement for an instruction other than '**rts**'. 

**'rti' instruction found without '_irq:' label set.**

> During compilation, no '**rti**' instruction was found with the '**_irq:**' label set.  This could indicate that it's been forgotten or an '**rts**' instruction has been used instead. 

**'rti' instruction found before '_irq:' label.**

> Indicates that the '**rti**' instruction was found earlier in the code than the '**_irq:**' label, so the IRQ subroutine has not been properly terminated. 

**Multiple 'rti' instructions found. Only one allowed when '_irq:' label is set.**

> As there is only one IRQ subroutine allowed, it's reasonable to surmise that only one '**rti**' instruction is allowed as well.  If multiple '**rti**' instructions have been found, then clearly there are some logic or syntax issues present. 

**No 'rts' instructions found though subroutine jumps detected.**

> This is the inverse of the error below.  If there have been subroutine jumps detected, then there should be corresponding '**rts**' instructions. 

**'rts' instruction found with no subroutine jumps detected.**

> As with the '**rti**' instruction, if there have been no subroutine jump instructions found, then there should be no '**rts**' instructions either.


**Label name specified on 'lp' instruction not found before loop.**

> The label name specified on the '**lp**' instruction has not been found before the loop statement.  Flax only supports back facing loops so the loop label must be declared before the '**lp**' instruction. 

**'rts' Instruction found within the '_irq:' subroutine.**

> An '**rts**' instruction has been found within the IRQ subroutine, as Flax does not supported nested subroutines this logic is not allowed. 

**'irq' instruction found with no '_irq' label set.**

> Indicates that the '**irq**' instruction was found in code without an '**_irq:**' label having been configured.


