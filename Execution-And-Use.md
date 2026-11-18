Flax, when configured as default, is extremely simple to use.  The Flax executable contains both the compiler and runtime, so there is no need to remember complex build processes or a myriad of compile-build applications or cryptic configuration switches.

Flax utilises a custom-designed pattern matching compiler with a specialised constants mapping system to enforce strict instruction-to-constant syntax.  During the compile process, the Flax code is also profiled to identify generalised issues that are not easily detected with simple pattern matching.

The compiler also checks for the existence of a '**_start:**' label for setting the program counter's position on execution. There are IRQ system checks as well as a differential examination of subroutine jumps to return statements, which might indicate missing or unbalanced subroutine jumps to return instructions.

Finally, there is also the check for a valid end point in the program, which, if missing, would cause the program to exceed the bounds of memory with the potential of causing a system error.

If you are unsure about the exact use of Flax, you can enter the '**runflax**' command in the terminal with the '**-h**' switch to display the inbuilt help and a list of all other switches available.

**Note**: command line switches are not case-sensitive, though the Flax executable and source file names are.

	Flax Command Line Help:
	
	Usage: runflax <source file> <optional switch>
	
	Switches:
		-A, -About
		-E, -Encrypt
		-I, -Interactive
		-V, -Version
		-L, -License
		-H, -Help
		-C, -Compile

	Enter 'runflax' <switch> for further information on that switch.