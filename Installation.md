The entire Flax system is less than 500kb in size fully installed, not megabytes, kilobytes, which is not the normal case in this day and age.  In fact the system's manual, which you can download separately, is far larger than the whole of the Flax System combined, and there are no additional libraries or runtime files required except what is already included within the installation package.

The package itself only includes three files: the '**runflax**' shell script wrapper for the main executable, the '**flax**' executable itself, and lastly a single library file '**flax.elib**'.

Given such a small footprint, installation only takes seconds. 

### Downloading

Flax is available from our '[GitHub repository](https://github.com/ryncarmichael/Flax/releases)' though a direct link to the latest version will always be listed on the front page.  Historical versions will always be available within the releases history.

### Copying to Preferred Directory

Flax is a console application, it is best installed somewhere in the console's search path. We recommend placing the Flax executable and support files in:

	'usr/local/bin/flax'

### Updating Path

Wherever you place the Flax Package, you will need to update your terminal environment with the path to your chosen installation directory.  For the recommended directory listed above, add the following to your terminal login file.

On macOS using '**zsh**' as the shell, the following would be required in the '**.zshrc**' file in your home directory.

	export PATH="/usr/local/bin/flax:$PATH"

Or use the following to make the update even easier.

	echo 'export PATH="/path/to/Flax/folder:$PATH"' >> ~/.zshrc

On Linux, replace the .zshrc with your preferred shell equivalent, for example bash.

	echo 'export PATH="/path/to/Flax/folder:$PATH"' >> ~/.bashrc

### Testing Installation

After the above is done to test the installation, restart the terminal, then just type '**runflax**' to test the installation.  If a '**file not found**' message is displayed, the most probable cause is that you have either not restarted the terminal completely or the path to your installation directory is incorrect.

As version 1.x of Flax is a terminal application and in essence a proof of concept which needs to constantly evolve to meet system and user requirements, it will not be code-signed, which is a process best suited to GUI releases such as the proposed Flax-GUI version.

### macOS Configuration

On macOS, you may need to approve the application by first selecting '**Open Anyway**' when running Flax for the first time then follow the steps below.

- Open '**System Preferences**' / '**Privacy and Security**' / '**Security**' (at the very bottom). 
- Click on the '**Allow Anyway**' button to allow the Flax executable to run.

You may have to repeat the above steps for both the '**runflax**' process and the '**flax**' process, which is the native executable.

Another possible solution to the above notification on macOS is to run the following command in the terminal, which does everything above but all in one go, though it is not always guaranteed to work.  The '**System Preferences**' approach is preferred as it's more granular and shows exactly what processes you're approving.

	xattr -d com.apple.quarantine <path_to_flax_executable>