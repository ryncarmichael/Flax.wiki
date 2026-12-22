Flax has inbuilt file input and output capabilities, though to adhere to system security rules, file access is limited to the current directory or a subdirectory of where your flax files are stored.

If required, a subdirectory, or path, can be set using the '**@fileIOPath**' inline compiler switch.  The directory must exist before execution.  It is **NOT** created automatically by the system, and a compile error will result if not found.

Filenames and directories are not allowed to contain path modifiers or special characters as listed below.

### File Naming Restrictions

To maintain compatibility across operating systems as well as enforcing strict adherence to our security rules, the following characters, including '**spaces**', null characters or path components such as '**..**', '**/**' or '**\\**', are not allowed within file or directory names.

	:  ..  /  ~  \  "  <  > |  ?  *  '  ;  ,  [  ]  {  }  (  )  =  `  !  @  $  %  ^  &

**Standard FileIO**

To read from or write to a file, you first need to create a '**file**' type variable which includes a quoted string with the filename.  The file does not need to exist for the variable to be created, as you may be wishing to create and write to a new file at runtime.

	file variableName, "test.txt" 

When opening a file for reading, however, the existence of the file will be checked at runtime and an error displayed if not found.

**Opening a file for reading:**

	lda #variableName
	in fileIO, openFile

**Opening a file for appending:**

	lda #variableName
	out fileIO, appendFile

When opening a file for reading you use the '**in**' instruction, for output you use the '**out**' instruction.  You cannot have the file opened for read or write at the same time.

| Constant | Value | Type | Purpose |
| :--- | :---: | :---: | :--- |
appendFile | 2 | switch | Opens a file in append mode.  When closed, the memory buffer will be appended to the existing file.
closeFile | 1 | switch | Used when reading from or writing to a file.  It closes the file and clears the memory buffer.  When closing a new file or one opened for append, the contents of the memory buffer are written to the file.
createFile | 3 | switch | Opens a file in create or overwrite mode.  When closed, the memory buffer will be written to the new file or overwrite the old one.
deleteFile | 6 | switch | Used by the fileIO subsystem to control the deletion of a file from the file path.
fileExists | 5 | switch | Used by the fileIO subsystem to return true or false if a file exists. Can be used with '**DB**' and '**FILE**' type variables. (RC1 or later)
fileInUse | 9 | switch | Checks if the given filename is open within the standard fileIO sub-system.  Result is placed in the '**A**' register.  Usable with both '**DB**' and '**FILE**' types.  (RC1 or later)
fileIO | 3 | port | This is the identifier of the 'fileIO' port within the virtual port system used for all 'fileIO' operations.
fileSize | 7 | switch | Gets the size of the specified file in bytes and stores it in the '**A**' register. (RC1 or Later)
isValidName | 8 | switch | Checks the passed name meet filename requirements.  Only valid for use with 'DB' type variables as 'FILE' types are name checked by the compiler. (RC1 or later)
openFile | 0 | switch | Used when reading from a file to open the file and read its contents into the internal memory buffer.  The file must exist on open.
resetPointer | 4 | switch | Resets the file read or write pointer to '**0**'.  When reading from a file, this simply allows the memory buffer to be read again.  When writing, however, if the pointer is moved to an earlier position, then all values after this point will be lost.  If moved forward, then the intervening space will be filled with null '**0**' characters.

All operators require the file variable's memory address to be loaded in the '**A**' register with the '**lda #variableName**' syntax.

Once a file is opened, all file read and write operations are performed with the '**lda**' and '**sta**' instructions exactly like any other variable type.  The only difference is that if an '**offset**' is provided, the file pointer will be moved to that point with the same considerations listed for 'resetPointer'. 

**Reading a file without an offset:**

	lda variableName

**Reading a file with and offset:**

	lda variableName, 10

**Writing to a file without an offset:**

	sta variableName

**Writing to a file with an offset:**

	sta variableName, 10

When reading from a file, a '**-1**' will be returned when you have reached the end of the file buffer.  At this point, you can either close the file or reset the file pointer with '**resetPointer**' or use '**lda**' with an offset of '**0**'.  Doing so will allow the file buffer to be traversed again or as many times as you like.

A point to note is that no change is made to the file on disk until you close the file within your Flax code.

### Using a 'db' type variable with FileIO. (RC1 or later)

In RC1 or later, you may also use a '**db**' type variable for a limited subset of FileIO functions: '**fileExists**', '**isValidName**', '**fileSize**' and '**fileInUse**' for checking purposes.

**Checking a file exists.**

	lda #myFile
	in fileIO, fileExists

	db myFile, "test.txt"


