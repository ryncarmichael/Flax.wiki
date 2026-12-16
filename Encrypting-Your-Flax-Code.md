Flax has the ability to encrypt your Flax program if you wish to distribute it without others being able to copy your code.  To do so, you just need to use the '**-e**' switch, which will encrypt your file then create a new file with the '**.eflax**' extension.

	runflax helloworld.flax -e

There is no way to decrypt the file, so make sure you keep a copy of your original Flax code should you wish to make further changes and improvements.

Before encryption, you should also make sure that your code has no errors, as the encryption process does not compile and check your code as part of the process.

**Note**, when encrypting a file, it does not include and encrypt any other files you may have included with the '**@include**' switch.  Include files would need to be encrypted first, if at all, and their names updated in any file before encryption.

If you've encrypted your code and lost the source, we can be contacted through GitHub to assist.  It is important in this case to include your name and copyright information in the file so that we can confirm we are talking to the developer.

### MacOS eflax launcher.

We have made an Automator task available for macOS that will allow encrypted Flax files, '**.eflax**', to be double-clicked on and launched automatically without you needing to enter the terminal and type the '**runflax**' command manually.  This launcher simply does all of this for you, making it easy for you to code tools in Flax for everyday use.

To use the launcher, simply download it from our GitHub repository and place it in the '**Applications**' directory.  Then you'll need to '**right-click**' on an '**.eflax**' file, choose '**Get Info**', then change the '**Open with**' to point to the launcher application.  Selecting '**Change All**' will also allow all later '**.eflax**' files to be launched in the same manner.