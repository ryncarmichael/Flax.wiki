Virtual ports are really only ports in name more than function.  The parameters provided on the '**in word**' or '**out word**' instructions are in reality just switches which enable the functionality to read or write to the correct '**OS**' _(operating system)_ areas.

The use of virtual ports allows for the addition of advanced functionality without the requirement of additional instructions.

As indicated, only the '**in**' and '**out**' instructions are allowed to read or write to ports.

| Port Name | Value | Type | Instruction | Usage |
| :--- | :---: | :---: | :---: | :--- |
number | 0 | switch | out | Forces the '**out**' instruction to output the value within the '**A**' register as a number regardless of value.
terminal | 1 | switch | out | Instructs the '**out**' instruction to output a terminal control sequence ID, either generated programmatically and stored in the '**A**' register with '**out terminal**', or a known word as the second parameter, e.g. '**out terminal, brightBlue**'.  If an invalid terminal control sequence is provided, then a system error will occur.
keyBoardBuffer | 2 | switch | in | Reads the entire '**keyBoardBuffer**' into a user-defined 64-byte '**db**' type byte array.  The '**A**' register needs to be loaded with the variable address, using the '**lda #variableName**' syntax before calling '**in keyBoardBuffer**'.  If an invalid variable type or size is provided then a system error will occur.
fileIO | 3 | switch | in / out | Port used for controlling all fileIO operations within the system.  Consult the '**FileIO**' section in this manual for in-depth information regarding its use.
memBlock | 4 | switch | in / out | Virtual port used for reading or writing the contents of a memory block variable to or from a '**CSV**' formatted file.
utf | 5 | switch | out | This port is used for writing UTF '**Unicode Transformation Format**' characters to the console.  It takes an integer value from the '**A**' register and prints the UTF glyph or nothing if it is not a valid UTF character.  It's up to the programmer to determine UTF character ranges and codes within the font they are using within their terminal configuration.  We recommend using the '**Menlo**' font as it has a huge range of UTF graphic glyphs and with the correct line spacing in the terminal seamless graphical images can be created.
