Using the '**@include**' compiler switch, it is possible to include another file into the existing file being compiled.  The includes system can also handle nested includes, as in the included files having inclusions of their own.

Both the compiler and the runtime also have the capability to report on errors and to display the line number in the included file where the error occurred.

Files being included must exist in the same directory as the parent file and must adhere to all the standard file naming rules.

If the included Flax file is encrypted, then a compile error will not display the code related to the error, but it will still display the line. This has been done to protect the intellectual property of libraries which others may have distributed.

The inclusion list has also been added to the full compiler snapshot for ease of debugging.

Included files can only be included once to prevent circular inclusion conditions, and the source of the included file is inserted into the parent code at the location of the include statement.

Even though you may include as many files as you wish, this does not remove the assembly-language limitation of singular labels and variables.

	@include "fileToInclude.flax"

Along with the addition of pointers and keySets, the includes system further enhances the usability of Flax, allowing it to be accepted outside the education sector.