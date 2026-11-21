This section lists any general system messages which relate to the entire system and are not limited to just the compiler or runtime.

**Source file not found.**

> Reasonably obvious that the given Flax file has not been found.


**Source file is empty or failed loading.**

> Along with the general system message for the same.  The Flax file is either empty and contains no code, or there was an error loading the file, in which case you should check that you have the required permissions to the file.


**File appears encrypted but has the '.flax' extension.**

> On examination, the source code does not contain any of the search phrases used to determine encryption.  If your file is empty or you haven't coded anything yet this might occur.  It is important that you do not encrypt your file until complete and you intend to distribute it.


**File is not encrypted but has the '.eflax' extension.**

> The '.**eflax**' source file provided contains unencrypted elements yet has the '.**eflax**' extension. Please rename it to '.**flax**' to correct this. If this was done in an attempt to decrypt the code, it is not possible.


**Invalid file extension for this operation.**

> Indicates that you are trying to encrypt a file which doesn't have the correct extension.  Only '.**flax**' files are allowed during this process.


**File appears to be encrypted already.**

> On examination of the file it appears to already be encrypted.  Encrypting it again would cause irreparable damage.


**Incorrectly formatted value pair.**

> Indicates that value range within the values library is not formatted correctly with the min, max and name structure.


**Library file empty or failed loading.**

> Loading the specified library file returned no information, which may indicate the file was empty or failed to load.


**Library file not found.**

> The specified library file was not found in the libraries directory.


**Incompatible file type.**

> Indicates that the file passed to '**runflax**' or the '**flax**' executable does not have a '.**flax**' or '.**eflax**' extension and cannot be safely verified as a Flax program.


**Invalid or missing switch, flag or ID.**

> Indicates that the specific instruction type is missing or has been given an incorrect switch, flag or ID.


**Unexpected keySet key type.**

> Indicates that although a valid key type it was not expected for use on the given instruction.


**Keyset not quoted or correctly structured.**

> Indicates that the keyset on the line is either not correctly quoted or does not meet formatting requirements.


**Unknown keyset key type.**

> Indicates that the given key name is not of a known type.


**Invalid characters found in keyset.**

> Indicates that invalid character such as spaces, tabs or newline were found in the keyset.


**Invalid filename, or a link to this file already exists.**

> Indicates that the filename either doesn't meet the naming rules or is already linked within another variable definition.




