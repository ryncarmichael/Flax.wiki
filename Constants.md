There are three styles of constants within the Flax language: numeric constants or numbers, either floating-point or integers; generic constants such as true or false; and worded constants, which are constrained to be used with a specific instruction and cannot be used elsewhere.  Regardless of the style of constant, all will be replaced with their numeric equivalent during compilation. 

### Generic Constants

| Constant | Value | Description |
| :-- | :--: | :-- |
false | 0 | Provides a readable replacement for the numeric representation of false, providing increased clarity to your code.
pi | 3.1415926535 | Provides a readable replacement for the numeric value of '**PI**'.
true | 1 | Provides a readable replacement for the numeric representation of true, providing increased clarity to your code.

### Instruction Specific Constants (words)

Constants listed in this section are what are referred to in the Flax language and compiler as worded constants or words, which can only be used with a specific instruction.  Words are one of the things which make Flax's compiler so capable.  Rules within the compiler strictly enforce the usage of these words to instruction as well as parameter position.  Even if a numeric constant of the same value was used as a replacement, the compiler would still flag it as an error.

Using the constant name rather than the value, or what is referred to as a magic number, makes your code more readable and quickly understandable should you come back to it later.

| Constant | Value | Type | Instruction | Operand | Usage |
| :-- | :--: | :--: | :--: | :--: | :-- |
appendFile | 2 | switch | fileIO | 2 | Switch to control appending to an existing file during write operations.
autoLineFeedEnabled | 4 | flag | sys | 2 | Controls the enabled state of line feeds after numeric print operations. Overrides the '**autoSpaceEnabled**' flag.
autoPauseEnabled | 3 | flag | sys | 2 | Controls the enabled state of the auto pause system during yield phases.
autoPauseTime | 2 | value | sys | 2 | Controls the setting of the '**autoPauseTime**' key value pair.
autoSpaceEnabled | 5 | flag | sys | 2 | Controls the enabled state of space separation during numeric print operations.  This is overridden by the '**autoLineFeedEnabled**' flag.
autoUpperCaseEnabled | 6 | flag | sys | 2 | Controls the enabled state of automatically converting lowercase character key codes to uppercase, which is useful when case sensitivity is not a requirement.
closeFile | 1 | switch | fileIO | 2 | Switch to control closing a file previously opened for reading or writing
columnCount | 5| value | sys | 2 |Controls the number of columns within the terminal, if your terminals supports dynamic changing of size. (RC1 or later)
createFile | 3 | switch | fileIO | 2 | Switch to control creation or overwriting of a file during write operations.
debugEnabled | 1 | flag | sys | 2 | Controls the enabled state of displaying debug information after program execution.
deleteFile | 7 | switch | out | 2 | Used by the fileIO subsystem to control the deletion of a file from the file path.
divideByZeroErrorEnabled | 8 | flag | sys | 2 | Controls the enabled state of detecting and displaying an error on divide or modulus divide by zero.
fileExists | 6 | switch | fileIO | 2 | Used by the fileIO subsystem to return true or false if a file exists. Result is placed in the '**A**' register. (RC1 or later)
fileInUse | 10 | switch | fileIO | 2 | Checks if the given filename is in use within the standard '**fileIO**' sub-system.  Result is placed in the '**A**' register.  Usable with both '**DB**' and '**FILE**' types.  (RC1 or later)
fileIO | 3 | switch | in / out | 1 | Parent switch for all fileIO operations.
fileSize | 8 | switch | fileIO | 2 | Gets the size of the specified file in bytes and stores it in the '**A**' register. (RC1 or later)
flag | 1 | switch | sys | 1 | Places the '**sys**' instruction in '**flag**' setting mode.
floatingPointPrecision | 3 | value | sys | 2 | Controls the setting of the floating-point precision key value pair.  This setting is only used when printing floating-point values to the console.  Internal operations utilise, however, may points of precision are required.
hltPollingTime | 4 | value | sys | 2 | Controls the setting of the '**hlt**' instruction keyboard / sleep polling frequency.
irqEnabled | 2 | flag | sys | 2 | Controls the enabled state of the IRQ system.
irqPerformance | 1 | value | sys | 2 | Controls the setting of the irq performance key value pair.
isValidName | 9 | switch | fileIO | 2 | Checks the passed name meet filename requirements.  Only valid for use with '**DB**' type variables as '**FILE**' types are name checked by the compiler. (RC1 or later)
keyBoardBuffer | 2 | switch | in | 1 | Allows reading of the entire keyboard buffer into a defined memory block.
memBlock | 4 | switch | in / out | 1 | Parent switch for export and import of memory block contents.
number | 0 | switch | out | 1 | Forces the '**out**' instruction to always output the value within the '**A**' register as a number regardless of value.
openFile | 0 | switch | fileIO | 2 | Switch to control opening of a file for reading.
purgeFile | 4 | switch | fileIO | 2 | Switch to control cancelling changes to be written to a file without changing the file.
resetPointer | 5 | switch | fileIO | 2 | Switch to reset the read or write pointer of the file object.
rowCount | 6 | value | sys | 2 |Controls the number of rows within the terminal, if your terminals supports dynamic changing of size. (RC1 or later)
sysPerformance | 0 | value | sys | 2 | Controls the setting of the system performance key value pair.
terminal | 1 | switch | out | 1 | Allows writing of ANSI sequences to the terminal.
timerTimeNow | 0 | switch | gt | 1 | Instructs the '**gt**' instruction to get the current Unix time in milliseconds.
timerTimeSince | 1 | switch | gt | 1 | Instructs the '**gt**' instruction to calculate the difference between the now and since values.
useResourcePathEnabled | 7 | flag | sys | 2 | Controls whether the resource path is returned instead of the fileIO path.  Needed when loading resources related to your program.
utf | 5 | switch | out | 1 | Switch to control the output of UTF characters to the console.
value | 0 | switch | sys | 1 | Places the '**sys**' instruction in '**value**' setting mode.

### Table Index: 
- 'Switch' is a value which controls the internal operation of an instruction.
- 'Flag' denotes that the constant is used for setting a true/false condition.
- 'Value' indicates the constant represents a key value pair.
- 'Instruction' is the sub-system within Flax which uses the specified constant.
- 'Operand' denotes the parameter position on the line of code after the instruction.

Terminal-specific '**words**' or ANSI sequences for controlling terminal operation are listed in the terminal control section.  The terminal key-value-pairs '**columnCount**' and '**rowCount**' are listed here as they are modified with the '**sys**' instruction.