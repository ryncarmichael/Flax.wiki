Flax has a reasonably mature variable system for an assembly-like language.  There are a number of different types, including unsigned bytes, signed integers, floating-points, as well as memory blocks.  Excluding the byte (**db**), all are 64-bit signed values, allowing for positive or negative numbers.

There is '**no**' implicit string variable type.  Even if a quoted string is provided as the default to a byte (**db**) type, it will be converted into a byte-list containing the ASCII values of the characters within the string terminated in memory with a '**0**' or null value.

Casting or changing a value from one type to another is a simple process in which you assign the value to an alternate variable of the required type.  There is no implicit cast operator, and everything is handled automatically by the system.

Note, however, that assigning a value too large for a smaller unsigned type causes wraparound, also called integer overflow.  The value wraps around when it reaches the type's limit.  In other words, the result is the remainder after the original value is divided by the number of values the type can hold.

Another consideration is when assigning a double (**dd**) value to an integer (**dw**) or byte (**db**).  Any floating-point values of the original value will be lost, and the result will be the whole number portion.

Although both types use 64 bits, integers (**dw**) and floating-point numbers (**dd**) use those bits differently.  Integers are better for storing exact whole numbers, while floating-point numbers can represent a much wider range of values but may lose accuracy when storing very large whole numbers.

How each type is defined is similar, but there are differences to be aware of.  Variables are defined with the variable type first, followed by the name and then the default value(s).  All are mandatory and cannot be excluded.  There is no way to define a variable and have the system provide a default value.

Other considerations are that variable memory is assigned during compilation, and it is not possible during runtime to alter the size of a variable's assigned memory block.  It is also not possible to use a constant such as '**pi**' as the default.  Variable definition(s) have to be performed well before the constant replacement process, so you are required to enter the value directly.  In this case, however, such a restraint is not a drawback as you're able to view your code and know at a glance what value the variable contains, which is not immediately clear with a constant.

The symbols table contains a lookup list with a '**maxOffset**' key for every variable defined.  This key can be later used to return the number of elements within a variable's memory block.  The 'len' instruction is used for this purpose.  You can learn more about its operation in the instructions reference section of this manual.

### Byte (db)

The byte variable type is an unsigned positive non-floating-point value in the range '**0  - 255**' inclusive.  If you have a requirement for negative numbers in this range, it is not possible with this type; you have no option other than using the (**dw**) or signed integer type instead.

Although declarations of all types are similar, the byte is the only type capable of accepting a quoted string as its default value.

	;A single byte value
	db variableName, 0
	
	;A byte list
	db variableName, 0, 1, 2, 3, 4 ,5
	
	;A quoted string
	db variableName, "Hello, Flax World!"

	;A byte type memory block
	db variableName, #10

If you wish to have quotes contained within your string, they are required to be '**escaped**' with a '**\\**' character.  The same is true when including control characters such as line feeds.

	;A quoted string with control characters
	db variableName, "Hello, \"Flax\" World!\n"

### Word / Integer (dw)

The word or integer variable type is a signed 64-bit non-floating-point value, allowing for positive and negative values within the range a 64-bit value can contain.

	;A single word value
	dw variableName, 0

	;A word list
	dw variableName, 0, 1, 2, -3, 4 ,5

	;A word memory block
	dw variableName, #10

### Double (dd)

The double variable type is a signed 64-bit floating-point value, allowing for positive and negative values within the range a 64-bit floating-point value can contain.

	;A single double value
	dd variableName, 3.14159

	;A double list
	dd variableName, 0, 1.5, 2, -3, 4 ,57.6

	;A double memory block
	dd variableName, #10

### Files

Within Flax, files are treated like any other variable type.  Their declaration is almost identical to that of a '**db**' quoted string.

**Note:** only files which are in the current directory or a subdirectory of the same will be accepted.
This limitation has been added to enforce strict file system security rules.

	;A file definition
	file variableName, "test.txt"