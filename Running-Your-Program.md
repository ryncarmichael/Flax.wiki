Running your Flax program is as simple as compiling.  If you run your program with just the '**runflax**' command followed by your filename, your code will be automatically compiled and run within the terminal in '**interactive mode**', where your program can respond in real time to keyboard events.

If your program doesn't require user input and is just outputting the result of calculations, the '**-i**' switch can be used to disable 'interactive mode', though even in this case there is little requirement to do so.

	runflax helloworld.flax

### Command Line Switches

The only command-line switch available when running your program is the '**-i**' switch, used to disable '**interactive mode**', resulting in the terminal being run with normal input-blocking behaviour, where a '**return**' is required after each keypress.

	runflax helloworld.flax -i

Programs run in '**interactive mode**' perform considerably better than when the terminal is run normally.  If peak performance is your requirement, then excluding the '**-i**' switch is the better option.

The '**sys**' instruction, discussed later in this manual, is used to adjust runtime performance as well as enabling or disabling additional features.  The '**sys**' instruction also differs from compiler in-line switches in that it can be repeatedly called within your running application to provide intimate control over the runtime experience.

### Interactive Mode

As mentioned above, '**interactive mode**' is when the terminal is placed in non-blocking mode so that it can respond to events in real time without the normal terminal blocking behaviour.

When your program exits, the terminal will be restored to its normal state.