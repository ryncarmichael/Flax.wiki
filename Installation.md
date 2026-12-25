The entire Flax system is less than 500kb in size fully installed, not megabytes, kilobytes, which is not the normal case in this day and age.  In fact, the system's manual, which you can download separately, is far larger than the whole of the Flax System combined, and there are no additional libraries or runtime files required except what is already included within the installation package.

The package itself only includes three files: the '**runflax**' shell script wrapper for the main executable, the '**flax**' executable itself, and lastly a single library file '**flax.elib**'.

Given such a small footprint, installation only takes seconds. 

### Downloading

Flax is available from our [GitHub](https://github.com/ryncarmichael/Flax) repository.  The latest version will be listed on the front page, but historical versions will always be available within the releases history.

Flax will be made available in a compressed '**ZIP**' file or other compressed formats should the need require.

	GitHub Address: https://github.com/ryncarmichael/Flax

### Copying to Preferred Directory

As Flax is a console, or terminal, application, it is best installed somewhere in the console's search path.

We recommend placing the Flax executable and support files in:

	usr/local/bin/flax

### Updating Path

Wherever you place the Flax Package, you will need to update your terminal's search path to your chosen installation directory.  For the recommended directory listed above, add the following to your terminal login file.

On macOS using '**zsh**' as the shell, the following would be required in the '**.zshrc**' file in your home directory.

	export PATH="/usr/local/bin/flax:$PATH"

Or just type the following in the terminal to make the update even easier.

	echo 'export PATH="/path/to/Flax/folder:$PATH"' >> ~/.zshrc

On Linux, replace the .zshrc with your preferred shell equivalent, for example bash.

	echo 'export PATH="/path/to/Flax/folder:$PATH"' >> ~/.bashrc

### Testing Installation

After the above is done to test the installation, restart the terminal, then just type '**runflax**' to test the installation.  If a '**file not found**' message is displayed, the most probable cause is that you have either not restarted the terminal completely or the path to your installation directory is incorrect.

As Flax is essentially a terminal-based development tool, it is not code signed like an App Store GUI application or game.  As such, on macOS you may need to approve the application by first selecting '**Open Anyway**' when running Flax for the first time.

- In '**System Preferences / Privacy and Security**' / '**Security**' (at the very bottom), click on the '**Allow Anyway**' button to allow the Flax executable to run when first executed.
- If prompted repeat the above steps for both the '**runflax**' process and the '**flax**' process, which is the native executable.

Another solution is to run the following command in the terminal, which does everything above but all in one go, though it is not always guaranteed to work.

	xattr -d com.apple.quarantine <path_to_flax_executable>

### macOS 27.3 Golden Gate

The easiest solution of all if you are running macOS 27.3 '**Golden Gate**' is that you can add Terminal to the '**Developer Tools**' list in '**System Settings**' / '**Privacy and Security**'.  Doing this avoids any of the pain above and allows Terminal to run Flax locally while still maintaining local security rules.