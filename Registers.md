Flax has six signed 64-bit registers.  Though their purposes are listed in the table below, when not being used for such, there is no limitation placed on user code storing values in any of these registers.  It is recommended, however, that user code should store long-term values in defined variables, but if the need arises, the '**r0**' and '**r1**' registers have been set aside purely for temporary storage and are not affected by the '**pusha**' or '**popa**' instructions.

| Register&nbsp;Name | Purpose |
| :---: | :--- |
a | The '**A**' register is a system register and the one most frequently used, known as the accumulator. It is the resultant location for reading from the keyboard, files, timers, and others.  All mathematical operations, comparisons, and branch instructions use this register as either an operand or as a conditional flag.  The '**A**' register is also the only place where a value can be read to or written from.
b | The '**B**' register is a system register, most often used as a index when iterating through a variable's memory block.
c | The '**C**' register is a system register used as the counter within loop operations.
d | The '**D**' register is a general-purpose system register commonly used by background tasks.
r0 | The '**R0**' register is a general-purpose register with no system purpose.  It is an ideal location for storing temporary values without the need to define a variable or for passing values to or from a subroutine.
r1 | The '**R1**' register is a general-purpose register with no system purpose.  It is an ideal location for storing temporary values without the need to define a variable or for passing values to or from a subroutine.

