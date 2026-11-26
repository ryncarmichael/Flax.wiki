Included with Beta 1.9 Flax now has an inbuilt reporting module which can be used to enable compile and runtime reports, and soon, a statistics report which can show you where your code spent most of its time and also the instructions used the most.  This will be helpful in optimising your code for best performance.

To use the reporting system is easy: just add the '**@report**' keyword in your code followed by the report module you wish to enable.  Some reports even have an optional '**full**' or '**minimal**' parameter to adjust the style of report.
If the second parameter '**full**' is excluded, the report will default to the minimal version.

Enabling a full compile report:

	@report compile, full


Report&nbsp;Type | Optional&nbsp;Parameters | Description
:-- | :-- | :--
compile | full / minimal | Display a post-compile-only report with the variable symbols table, program counter and interrupt positions, included files, specified file paths, compiled code, and all the data stores, including the constants and variables.
runtime | full / minimal | Display a post-runtime report with any of the information in the compile report that might have changed during the execution process.


