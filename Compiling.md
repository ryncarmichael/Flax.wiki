Assuming that you've set up Flax in its recommended default configuration, compiling your code is a simple matter of entering the '**runflax**' command in the terminal, followed by the name of the file to be compiled, and finally the '**-c**' switch to indicate that you only wish to compile your code to check for errors.

Within the terminal, you must be in the same directory as the Flax source code when executing the '**runflax**' command.  To adhere to OS security restrictions, you cannot run Flax from an alternate directory with a remote path to the source file.  This restriction is enforced for both compiling and executing your program.

### Command Line Switches

For test compiling your code only the '**-c**' switch is required.

	runflax helloworld.flax -c

### Inline Switches

Within your code, however, there are a number of compiler switches you can add to provide additional detail or to control the output of the compile process.  None of these inline switches are mandatory and can be added or removed at will.

<p style="margin: 0.0px 0.0px 16.0px 0.0px; font: 16.0px 'Iowan Old Style'; color: #000000">switches are mandatory and can be added or removed at will.</p>

| Inline switch | Description |
| :--- | :--- |
@fileIOPath | Used to set the path that files are allowed to be written to during runtime.  Files are no longer allowed to contain a subdirectory.  All fileIO is now constrained to the path added on this switch '**@fileIOPath "files"**'.
@fn | This an optional switch which can be placed in front of labels used as entry points for subroutines.  If your editor has subroutine detection this is provided to help.
@include | The switch allows you to specify another '**flax**' file to be included in the current file during compilation.  The specified filename '**@include "test.flax"**' must adhere to all file naming rules.
@includePath | Used to set a project-wide setting for the location of include files.  This should be placed in the parent source file and is only evaluated once during the compile process.
@report | This switch activates the reporting system.  It accepts the parameters of 'compile' and 'runtime' and the optional second parameter of 'full' or 'minimal' for the report style.  If the second parameter is omitted, the report style will be set to 'minimal' by default.
@suppressWarnings | As the name suggests, this switch forces the compiler to hide any warnings in its output.  Warnings are generally not considered serious enough to stop execution of your program, though in best practice they should still be addressed.

