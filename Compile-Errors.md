Flax's compiler is extremely thorough in catching most errors during compilation, chiefly thanks to its custom-designed pattern-matching system, strict instruction-to-constant rules, and code profiling.  This in-depth approach results in an extensive list of error messages and warnings, which, after a little practice, you'll learn to catch yourself and easily avoid.


**_start: label not found.**

> Every Flax program requires a '**_start:**' label to indicate when in the code the program should start executing and the program counter set accordingly.  In most cases, the start label is normally placed at the start of the program, though this is not necessary.  The '**_start:**' label can be placed anywhere in your code, and the program counter will be set accordingly.


**Not a valid printable variable.**

> Indicates that the passed variable is not directly printable.



**Invalid Pattern/State.**

> This is the normal output by the compiler when the pattern constructed for the line of code being compiled has not been found in the patterns library, or the current system state does not allow the instruction to be configured in such a manner.


**Jumping to the _irq: label is disallowed.**

> This error might seem odd at first, to have a label in your code which you can't navigate to.  The '**_irq:**' label though is unique.  You certainly define it and place whatever code you wish within the IRQ block, but after that, the IRQ code is handled entirely by the system.  During a yield phase and within the appropriate IRQ frequency settings, the system pauses execution of your main code to execute what is contained in the IRQ block.  When finished and terminated with an '**rti**' instruction, your primary code will continue from where it was previously.  It's easier to think of the IRQ like a background thread where you occasionally run specific code not easily handled elsewhere in your program.


**Invalid or duplicate label name.**

> Not much to say here.  The specified label does not meet label standards or a label of the same name already exists.  A normal label must be a single word suffixed with a colon and cannot start with a number, underscore, or special character.


**Only the '_start:' and '_irq:' system labels may begin with an underscore.**

> The error is self-explanatory; only the two system labels '**_start:**' and '**_irq:**' are allowed to begin with an underscore.  This restriction has been placed on non-system labels so that system labels are more easily identified.


**Invalid compiler switch.**

> As the error suggests, the '**@**' prefixed switch name does not match a known switch.  Everything in Flax coding is case-sensitive, so if it is a valid switch, it may be spelt or cased incorrectly.  You could easily tell though; if you're using an editor with Flax highlighting capabilities, then the spelling or case issue would be easily identifiable.


**Include statement incorrectly structured.**

> Advises that the '**@include**' switch has not been correctly structured with a single quoted string as a parameter.


**Invalid compiler switch usage.**

> Indicates that a known single word compiler switch is incorrectly formatted.


**FileIO path not found or invalid.**

> Indicates that the specified fileIO directory cannot be found within the source code directory or it does not meet file naming rules.


**Incorrect usage of @fileIOPath.**

> Indicates that the path or structure of the '**@fileIOPath**' compiler switch does not meet requirements.


**Invalid variable definition.**

> The variable definition does match the correct variable definition syntax.  This will usually occur if you've neglected to give the variable a default value.


**Invalid or duplicate variable name.**

> Just like label names, variables have the same naming standards.  Additionally, a label or variable name cannot match a reserved word, constant, register name, contain invalid characters, or match an existing variable name.


**Invalid byte data.**

> The byte variable type can only contain unsigned byte values between 0 and 255 (inclusive). A single byte value, a list of numbers, and even a quoted string must meet this requirement.  If you need signed values which allow for negative numbers, then you should use the '**dw**' declaration for a signed integer type.


**Invalid integer data.**

> The same as above.  The integer data provided is not valid.  This usually occurs when accidentally using '**dw**' to define a float value rather than '**dd**' to define a double, or attempting to assign a quoted string to the integer type.


**Invalid float data.**

> Exactly the same as the above except for an float/double type variable '**dd**'.


**Memory block size must be a positive integer > 1.**

> When defining a memory block of any type, the value specified must be an integer greater than one.


**Invalid Quoted String.**

> This error usually occurs when the string value is not properly quoted.  It must start and end with a quote character and when evaluated must contain exactly two quotes.  If you want to have quotes in the string when printed to the screen, you need to escape any quotes within the string with a backslash character, e.g.: **\\"**  You can also do the same for line feeds **\n**.


**No Instruction with matching key found.**

> Indicates that no instruction or parameter on the line of code is compatible with the specified keyset.


**Instruction BitCode incompatible with keySet.**

> Indicates that the instruction bitCode is not compatible with the keySet operation.


**Invalid filename for use as an include.**

> Indicated that the filename specified after the '**@inculde**' switch does not meet the required naming standard.


**The specified file has already been included.**

> Indicated that the file being included already exists within the existing inclusions.  A file can only be included a single time to prevent circular inclusion conditions.


**The specified file cannot be found.**

> As the error suggests the file specified cannot be found in the source directory.  Files being included must exist in the same directory as the parent file, to adhere to file / path security rules and restrictions.


**No variables has been defined for use with pointers.**

> Indicates that a pointer cannot be assigned if no variables have been defined.


**Invalid usage of the optional @fn flag.**

> Advises that the optional '**@fn**' flag has not been placed before a subroutine or function label.  '**@fn**' is only provided if your editor supports subroutine detection. It has no language use otherwise.


**Duplicate or incorrectly structured include path.**

> Indicates that a duplicate or incorrectly formatted '**@includePath**' switch has been detected.  The include path can only be set once and within the parent source file.  Flax has no support for nested include paths. 

**Invalid include path.**

> The specified include path can either not be found as a subdirectory of the parent source file directory or does not meet file naming requirements.