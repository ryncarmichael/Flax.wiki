This section lists any general system messages which relate to the entire system and are not limited to just the compiler or runtime.

**Source file not found.**

> Reasonably obvious that the given Flax file has not been found.


**Source file is empty or failed loading.**

> Along with the general system message for the same.  The Flax file is either empty and contains no code, or there was an error loading the file, in which case you should check that you have the required permissions to the file.


**Invalid file extension for this operation.**

> Indicates that you are trying to encrypt a file which doesn't have the correct extension.  Only '.**flax**' files are allowed during this process.


**Incorrectly formatted value pair.**

> Indicates that value range within the values library is not formatted correctly with the min, max and name structure.


**Library file empty or failed loading.**

> Loading the '**flax.elib**' library file returned no information, which could indicate the file was empty or failed to load. This may suggest that the Flax compiler and runtime has not been installed correctly with the '**libs**' directory in the same path as the '**flax**' executable and '**runflax**' script.


**Library file not found.**

> The '**flax.elib**' library file was not found in the libraries directory.  This may suggest that the Flax compiler and runtime has not been installed correctly with the '**libs**' directory in the same path as the '**flax**' executable and '**runflax**' script.


**Incompatible file type.**

> Indicates that the file passed to '**runflax**' or the '**flax**' executable does not have a '.**flax**' or '.**eflax**' extension and cannot be safely verified as a Flax program.


**Invalid or missing switch, flag or ID.**

> Indicates that the specific instruction type is missing or has been given an incorrect switch, flag or ID.


**Unexpected keySet/or Type.**

> Indicates that although a valid key type it was not expected for use on the given instruction.  This is exactly the case when using a '**db**' variable type with fileIO.  A '**keySet**' is not allowed in this case. (RC1 or later)


**Keyset not quoted or correctly structured.**

> Indicates that the keyset on the line is either not correctly quoted or does not meet formatting requirements.


**Unknown keyset key type.**

> Indicates that the given key name is not of a known type.


**Invalid characters found in keyset.**

> Indicates that invalid character such as spaces, tabs or newline were found in the keyset.


**Invalid filename, or a link to this file already exists.**

> Indicates that the filename either doesn't meet the naming rules or is already linked within another variable definition.




