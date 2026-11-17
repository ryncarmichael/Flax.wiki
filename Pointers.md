Pointers are used in many programming languages to store memory addresses, and dereferencing a pointer accesses the value at the address it references.  Pointers aren’t essential to structured programming; some languages hide them or manage them automatically.

Flax uses pointers a little differently.  It doesn’t allow direct reads from or writes to memory addresses; instead, all access goes through the variable or register subsystems. This design improves memory safety and prevents access to addresses outside the application’s allocated memory.  Pointers are essential in being able to create generic reusable code without any hard-coded variable names.

In Flax, pointers have one purpose: to dereference a value held in a register and verify that it refers to a valid variable address.

Using a pointer is simple – though as with everything – there are rules.  To create a pointer, you just need to enclose the register name in square brackets, as in '[a]'.  When done correctly, the compiler will identify it as a pointer and assign the correct parameter type to the pattern; note, however, that if no variables have been defined, then attempting to create a pointer will generate a compile error.

Pointers can only be used with the first register on the line of code and further can only be used with the '**lda**', '**sta**', and '**len**' instructions. This might seem a limitation, but in Flax all reading and writing to variables is done with the '**lda**' and '**sta**' instructions. The '**len**' instruction's singular purpose is to return the length of a variable's memory block.  Given these rules, this limitation is not a limitation at all.

	eraseMemoryBlock:
		pusha
		len [r0]
		stc
		lda 0
	eraseLoop:
		sta [r0], c
		lp eraseLoop
		popa
		rts	

In the above example the variable's memory address has been loaded with the '**lda #variableName**' syntax before storing it in '**r0**' and calling the '**eraseMemoryBlock**' subroutine.