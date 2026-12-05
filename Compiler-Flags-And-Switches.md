The table below lists all the compiler flags and switches, their usage, and function.  Command-line switches are those which are placed on the command line with the 'runflax' command, filename, and optional switch.  Inline switches and flags are those that are placed directly within the program's code to further refine the compiler and runtime configuration.

| Switch | Type | Description |
| :--- | :--- | :--- |
-c | Command&nbsp;Line | Restricts Flax to only compile the code and display any errors or warnings.  The '**-c**' switch overrides all other command-line switches.
-e | Command&nbsp;Line | Encrypts the passed flax file, saving it with the '**.eflax**' extension.  There is no way to decrypt the file, so make sure you keep a copy of your original flax source if you want to make later changes.
@fileIOPath | inline | Used to set the path that files are allowed to be written to during runtime.  Files are no longer allowed to contain a subdirectory.  All fileIO is now constrained to the path added on this switch '**@fileIOPath "files"**'.
@fn | inline | This an optional switch which can be placed in front of labels used as entry points for subroutines.  If your editor has subroutine detection this is provided to help.
@include | inline | The switch allows you to specify another '**flax**' file to be included in the current file during compilation.  The specified filename '**@include "test.flax"**' must adhere to all file naming rules.
@report | inline | This switch activates the reporting system.  It accepts the parameters of '**compile**' and '**runtime**' and the optional second parameter of '**full**' or '**minimal**' for the report style.  If the second parameter is omitted, the report style will be set to '**minimal**' by default.
@resourcePath | inline | Used to set a project-wide setting for the location of resource files.  This should be placed in the parent source file and is only evaluated once during the compile process.
@suppressWarnings | inline | As the name suggests, this switch forces the compiler to hide any warnings in its output.  Warnings are generally not considered serious enough to stop execution of your program, though in best practice they should still be addressed.
