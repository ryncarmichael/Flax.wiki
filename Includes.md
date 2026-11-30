Using the '**@include**' compiler switch, it is possible to include another file into the existing file being compiled.  The includes system can also handle nested includes, as in the included files having inclusions of their own.

Both the compiler and the runtime also have the capability to report on errors and to display the line number in the included file where the error occurred.

Files being included must be located in the same directory, or a subdirectory defined with '**@includePath**', of the parent file's location and must adhere to all the standard file-naming rules.

If the included Flax file is encrypted, then a compile error will not display the code related to the error, but it will still display the line.  This has been done to protect the intellectual property of libraries which others may have distributed.

The file inclusion list is included in the full compiler report for ease of debugging.

An include file, if found more than once, will not be included a second time to prevent circular inclusion conditions.  Additional inclusions will be ignored.  This is no longer considered an error or even a warning as you may use your include libraries in many different projects and configurations.  (RC1 or later)

The source of the included file is inserted into the parent code at the location of the include statement.

Even though you may include as many files as you wish, this does not remove the assembly-language limitation of singular labels and variables.

	@include "fileToInclude.flax"

Along with the addition of pointers and keySets, the includes system further enhances the usability of Flax, allowing it to be accepted for generalised use outside the education sector.

The '**@includePath**' compiler switch is used to set a subdirectory within the parent file directory where all includes are located. (Beta 1.9 or later)

	@includePath "includes"