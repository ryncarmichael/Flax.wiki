The table below lists all the compiler flags and switches, their usage, and function.  Command-line switches are those which are placed on the command line with the 'runflax' command, filename, and optional switch.  Inline switches and flags are those that are placed directly within the program's code to further refine the compiler and runtime configuration.

| Switch | Type | Description |
| :--- | :--- | :--- |
-c | Command&nbsp;Line | Restricts Flax to only compile the code and display any errors or warnings.  The '**-c**' switch overrides all other command-line switches.
-e | Command&nbsp;Line | Encrypts the passed flax file, saving it with the '**.eflax**' extension.  There is no way to decrypt the file, so make sure you keep a copy of your original flax source if you want to make later changes.
@compileSnapShot | inline | This switch is used to tell the compiler to display a minimal snapshot of your program's compiled data.  The minimal report only includes the '**variable symbol table**' and '**system label(s)**' positions.
@compileSnapShotFull | inline | This switch is used to tell the compiler to display a complete snapshot of your program's compiled data, including code, variables, constants, and all data stores.
@fileIOPath | inline | Used to set the path that files are allowed to be written to during runtime.  Files are no longer allowed to contain a subdirectory.  All fileIO is now constrained to the path added on this switch '**@fileIOPath "files"**'.
@fn | inline | This an optional switch which can be placed in front of labels used as entry points for subroutines.  If your editor has subroutine detection this is provided to help.
@include | inline | The switch allows you to specify another '**flax**' file to be included in the current file during compilation.  The specified filename '**@include "test.flax"**' must adhere to all file naming rules.
@includePath | inline | Used to set a project-wide setting for the location of include files.  This should be placed in the parent source file and is only evaluated once during the compile process.
@runtimeSnapShot | inline | This switch is used to tell the runtime to provide a minimal runtime snapshot after execution.  This snapshot allows viewing of the final state of the '**registers**' and '**program counter**' position.
@runtimeSnapShotFull | inline | This switch is used to tell the runtime to provide a detailed runtime snapshot after execution.  This snapshot allows viewing of the final state of '**variables**', '**registers**' and the contents of both the '**general stack**' and '**execution stack**' as well as all data stores.
@suppressWarnings | inline | As the name suggests, this switch forces the compiler to hide any warnings in its output.  Warnings are generally not considered serious enough to stop execution of your program, though in best practice they should still be addressed.
