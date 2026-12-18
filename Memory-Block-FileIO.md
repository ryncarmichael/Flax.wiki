Along with standard fileIO Flax has the ability to save and load the contents of a memory block to a CSV file.  This can be particularly useful as a method for saving program state information for gaming or for always having the same data to process while testing incremental changes to programs.

Memory Block FileIO is extremely simple.  All that is required is to pass the memory block variable address to the virtual '**memBlock**' port, and a file with the variable name suffixed with '**.csv**' will be created in the fileIO path.

	lda #variableName
	out memBlock

Loading a memory block is equally simple, as shown below.

	lda #variableName
	in memBlock

The only restriction in this process is that the variable must be defined as a memory block with more than one element.  Any of the numeric variable types are compatible with the system.

Errors will be thrown if the variable memory block file has not been found or the '**fileIO**' path has not been set correctly.  A runtime error will also occur when loading if the destination memory block is not of adequate size to accommodate all the values saved within the file.

### Overriding the default filename.

You can override the default filename when loading or saving a memory block by loading the '**B**' register with the address of a '**db**' quoted filename.  You are also required to add the '**true**' flag to the '**in memBlock**' or '**out memBlock**' calls to inform the system that you genuinely wish to override the filename and haven't simply made a mistake.

	lda #altName
	xch b

	lda #variableName
	in memBlock, true

	db altName, "test.csv"

An error will be thrown if the value in the '**B**' register does not point to a variable address containing a valid filename which conforms to all file naming rules.

As the override switch implies an intent to override the default filename, even if the loaded variable address points to that of the memory block being saved, an error will still be displayed.