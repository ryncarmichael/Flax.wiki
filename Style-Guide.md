The nice thing about assembly is there is very little in the way of formatting requirements.  There are no indenting rules or start and end blocks, with the exception of terminating a subroutine with an '**rts**' instruction.

Normal practice is to always have comments, variables, and labels left-justified and operational instructions indented with a single tab.  Even when you have nested loops, unless you feel it necessary for readability, nested loops are not indented any differently.

There is nothing stopping you, however, from laying out the code in whatever manner you wish.  The only strictly enforced rule is that only a single instruction per line is allowed, and the compiler will complain if you try.

	;Example FileIO File Copy Program.
	@fileIOPath "files"
	_start:
		lda #inFile 
		in fileIO, openFile
	
		lda #outFile
		out fileIO, createFile
	
	fileCopyLoop:
		lda inFile
		jl endCopy ;Checking for EOF -1
		sta outFile
		jp fileCopyLoop

	endCopy:
	
		lda #inFile
		in fileIO, closeFile
	
		lda #outFile
		out fileIO, closeFile

		brk

	file inFile, "test.txt"
	file outFile, "out.txt"

The above code is a good example of well-formatted code.  All the labels are left-justified, the instructions indented, and the variables defined at the end of the program.

If the program also included subroutines, these would normally be placed after the main loop and after a '**brk**' instruction to prevent a program counter overrun, which is where the program counter overruns a subroutine without the subroutine being called.