Along with standard fileIO Flax has the ability to save and load the contents of a memory block to a CSV file.  This can be particularly useful as a method for saving program state information for gaming or for always having the same data to process while testing incremental changes to programs.

Memory Block FileIO is extremely simple.  All that is required is to pass the memory block variable address to the virtual '**memBlock**' port, and a file with the variable name suffixed with '**.csv**' will be created in the fileIO path.

	lda #variableName
	out memBlock

Loading a memory block is equally simple, as shown below.

	lda #variableName
	in memBlock

The only restriction in this process is that the variable must be defined as a memory block with more than one element.  Any of the numeric variable types are compatible with the system.

Errors will be thrown if the variable memory block file has not been found or the '**fileIO**' path has not been set correctly.  Additionally, a runtime error will occur when loading if the memory block variable is not of adequate size to accommodate all the values saved within the file.

If you wish to override the default filename when loading or saving a memory block, then loading the address of a '**db**' quoted string variable into the '**B**' register containing an alternate file name is the recommended approach.  The contents of the '**B**' register will be rendered useless on completion to prevent accidental repeat overriding of filenames.

	lda #altname
	xch b

	lda #variableName
	in memBlock

	db altName, "test.csv"