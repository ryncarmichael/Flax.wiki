Key Sets are special values of an instruction or switch which may override their default behaviour; for example, with '**memBlock**' when loading you might wish to override the default filename with one containing data from a different memory block.

The key name will be evaluated during compilation, and an error will occur if the specified key and value do not match those required by an instruction or parameter on the line of code.

The key name must be terminated with a '**:**' character and be immediately followed by the replacement value.  To make this system even more useful, the replacement value does not need to be a hardcoded value; instead, the replacement value can be set to the name of a variable which will be decoded during compilation and execution.

	lda #sortData
	in memBlock <- "fileName:otherData.csv"

In the above example, the '**sortData**' memory block will still be the destination, though the data will be loaded from a different file.
The key name must be a valid key for any instruction or switch on the line of code.  The left-facing '**<-**' is mandatory as it indicates the line being modified.  Only a single key is allowed, and its value will be stored as a string for later evaluation within the engine.  Key data is deduplicated and stored in the keys data store; the location in the store is added to the bitcode flags so no additional lookup is required.

When overriding a filename, both the filename and extension need to be included, and filenames are subject to all the normal file restriction rules.

In Beta 1.8 and later, ‘**keySets**' now have variable support, which greatly enhances their usability.  You are still required to specify the '**keyName**' but immediately after the '**:**’, just place the variable name instead.  Variables will be evaluated at runtime for correct type and contents.

	lda #sortData
	in memBlock <- "fileName:myFile"
	

	db myFile, "otherData.csv"	

As with everything in Flax, key names and values are case-sensitive.

| Key Name | Instruction | Purpose |
| :--- | :--- | :--- |
fileName | memBlock | Allows overriding the default filename for saving or loading CSV data to/from an alternate name other than the default 'variableName.csv'
fileName | fileIO | Allows overriding the filename for saving or loading a file, rather than using the filename specified in the variable definition. (RC1 or later)
ansi | terminal | Allows the output of custom '**ANSI**' sequences implicitly added to the keySet, defined as  a '**DB**' type variable, either as a quoted string or a list. (RC1 or later)


This functionality is still very much in development.  At present, only the '**memBlock**', '**fileIO**' and the '**terminal**' keywords support '**keySets**'.  With the improvements made in Beta 1.8 however, adding further keys is now a simple process and includes far better error detection, so more keys will soon be added.