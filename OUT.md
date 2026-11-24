OUT | Writes a value to console or the specified virtual port.
:-- | :--
Description | Writes the value currently held in the 'A' register to the console or a '**virtual port**'.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
out | Writes the value in the '**A**' register to the console as an ASCII glyph if the value is an integer no greater than '**127**'.  If greater than '**127**', the operation is handed to the '**out word**' instruction to print the value inline with configure numeric print options. | **29**
out variable | Writes the quoted string variable's byte memory block to the console as ASCII glyphs in a single instruction, providing functionality for quickly printing textual values.<br><br>If the specified variable is a '**file**' type and it has been opened in read mode.  You can also quickly write the file contents to the screen. | **30**
out word | Writes the value to the '**virtual port**' provided as the parameter.  Virtual ports are used for communicating with the '**OS**' or 'hardware'. | **31**
out word, word | Writes the value to the '**virtual port**' with a specific worded parameter. | **32**


Notes
:--
The words are is in essence a switch to indicate the functionality required.  When writing '**floating-point**' numbers to the console, the number of decimal places can be controlled with the '**floatingPointPrecision**' value pair, which can be adjusted with the '**sys**' instruction.


[Return to Instruction Set Overview](Instruction-Set)

