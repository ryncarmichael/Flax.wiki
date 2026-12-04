It is something of a tradition when learning a new programming language that the first program you write is a '**Hello World**' application, or in Flax's case a '**Hello, Flax World!**' program.

In this section, we provide three methods of achieving this result as well as a novel method of printing the string backward.  The first example uses a traditional assembly approach using a value as an offset to read each byte in the variable's memory block.  The second approach uses a loop after reading the length of the message variable, and the third an even simpler method by simply passing the contents of the variable's memory block to '**stdout**'.

So the next step is to open up your favourite editor and get typing.  _(Please don't copy and paste!  That would be cheating.)_

The first version is a traditional version where we use the value stored in the '**b**' register to iterate through the individual characters of the string until we encounter a null character or a '**0**', at which point we use the '**jz**' _(Jump on Zero)_ instruction to jump to the end label.

Quoted strings in Flax are automatically terminated with a null character.

	;Hello, Flax World! - Traditional Example
	_start:
		lda 0
		sta b

	mainLoop:
		lda myMsg, b
		jz end
		out
		lda b
		inc
		sta b
		jp mainLoop
	
	end:
		brk
	
	db myMsg, "Hello, Flax World!\n"

The second version uses a loop after we first get the length of the variable with the '**len**' instruction. '**stc**' stores this value in the '**c**' register, which is used as the loop counter.  As loops in Flax always count down from the value given to zero, we need to invert the value of '**c**' by subtracting it from the total length.  If we didn't, the message would print in reverse order, so if that were your desire, you could remove any reference to '**b**', the '**sub**' instruction, and simply use the value of '**c**' as the index.  In this case though, and for ease of use, we've stored the length in the '**b**' register so that we don't have to continually use the '**len**' instruction to get the length.

With this version, we also don't require an '**end:**' label, though we should still add a '**brk**' instruction as it's good practice.

	;Hello, Flax World! - Loop Example
	_start:
		len myMsg
		sta c
		sta b
	
	mainLoop:
		lda b
		sub c
		lda myMsg, a
		out
		lp mainLoop
	
		brk

	db myMsg, "Hello, Flax World!\n"

Printing in reverse example.

	;Hello, Flax World! - Reverse Loop Example
	_start:
		len myMsg
		sta c
	
	mainLoop:
		lda myMsg, c
		out
		lp mainLoop
	
		brk
	
	db myMsg, "Hello, Flax World!\n"

The last example is the simplest of them all.  It doesn't require any of the complexity of the others, as we simply pass the entire string buffer to '**stdout**', the standard output stream.

	;Hello Flax World! - Using STDOUT
	_start:
		out msg
		brk
	
	db msg, "Hello, Flax World!\n"

A point to note with this version, though: using the 'out' method will prompt the compiler to check the string for valid printable characters, and a warning or error may occur if any value is found outside the printable ASCII range.