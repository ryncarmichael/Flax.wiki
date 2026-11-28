Any errors generated while running will commonly result in the program being terminated and with the graceful exit flag set to false.  To help with such occurrences, Flax's compiler builds a symbols table that allows even the compiled runtime code to indicate the line number in the source which resulted in the error.  This makes tracking down bugs in your code simpler and with fewer headaches.

**Divide by zero error.**

> Indicates that a divide by zero condition has been detected during a divide operation. This error can be disabled by setting the flag '**divideByZeroErrorEnabled**' to '**false**' with the '**sys**' instruction.  See the '**Key Value Pairs and Flags**' section of this manual.


**Modulus divide-by-zero error.**

> Indicates that a divide by zero condition has been detected during a modulus operation. This error can be disabled by setting the flag '**divideByZeroErrorEnabled**' to '**false**' with the '**sys**' instruction.  See the '**Key Value Pairs and Flags**' section of this manual.


**Execution stack overflow.**

> Indicates that the execution stack is full.  This stack holds return addresses for when returning from subroutines.  If this error appears, it is likely you have circular jump logic in your code.


**Execution stack empty.**

> This error will appear if the execution stack is empty when either of the two above instructions is executed.  Possible causes are unstructured jumps into a subroutine or accidental program counter overruns by not placing an exit catch before all the subroutines, or a called subroutine is missing a return statement.


**Stack overflow.**

> This error occurs when the stack is full and is most frequently caused by neglecting to remove values after pushing them onto the stack.


**Stack empty.**

> Indicates there were no values on the stack. Most often caused by neglecting to back up and restore modified registers in a subroutine or simply forgetting to '**push**' a value onto the stack expected in a later call to a subroutine.


**Invalid value for key-value pair.**

> Occurs when attempting to set a key-value pair with the '**sys**' instruction, and the value is not within the allowed range.


**Invalid 'flag' setting. IRQ state cannot be altered when no '_irq:' subroutine exists.**

> This is displayed when trying to adjust the IRQ enabled state when no IRQ subroutine has been defined.


**Invalid 'flag' setting for true/false condition.**

> The value given does not match the numeric equivalents for true or false: '**0**' or '**1**'.


**Invalid 'value' setting. IRQ state cannot be altered when no '_irq:' subroutine exists.**

> This is displayed when trying to adjust the IRQ performance when no IRQ subroutine has been defined.


**Invalid offset or outside bounds of variable.**

> Occurs when using 'lda' or 'sta' to read or write to a variable and the given offset is outside the bounds of the variable's memory block or not a valid integer index.


**Insufficient Stack Space.**

> Advises that there is insufficient stack space available for the current operation.


**Stack size mismatch.**

> This indicates that there is insufficient entries on the stack for the current operation.


**Not a valid terminal control sequence ID.**

> Indicates that the value loaded into the '**A**' register is not a valid terminal control escape sequence ID.


**Not a valid variable address.**

> Indicates that the address loaded into the '**A**' register is not a valid variable address.


**Not a valid variable type and or size.**

> Indicates the the variable address loaded into the '**A**' register is not of the required type or size for the current operation.


**Not a valid integer value.**

> Indicates that value loaded into the '**A**' register is not a valid integer (whole number) required by the current operation.


**File already open.**

> Advises that the file has already been opened by another process within your code.


**File not found.**

> Advises that the specified filename has not been found in local directory or subdirectory.


**File cannot be set to the specified length.**

> Indicates that the file cannot be resized during a write operation to the given length.


**File has not been opened for read.**

> Occurs when you attempt to print the contents of a file to the screen but the file has not been opened in read mode.


**File is empty and cannot be opened for read.**

> The file on the disk contains no information so a memory buffer for the file could not be created.


**File has not been opened for write.**

> Indicates that the file you are attempting to write to has not been opened in write mode.


**Error reading from file.**

> Displayed when there is a system error reading from the specified file.  In such cases, you should check you have the necessary permissions to read from that location.


**Error creating file.**

> Occurs if there was an error creating a file. File system permissions are the normal reason for this error to occur.


**Error appending to file.**

> The same as the above error. Check that you have permissions to the area you are attempting to write to.


**Error deleting file, file is open.**

> Indicates that the file attempting to be deleted is currently in an open state.  Only a closed file can be deleted.


**OS Error deleting file. Check permissions.**

> Indicates that there was a system error deleting the file.  The most likely cause is a permissions issue.


**Invalid switch for use with FileIO 'DB' Type operations.**

> Advises that the switch passed to the FileIO subsystem is not valid for use with 'DB' type variable memory blocks. (RC1 or Later)


