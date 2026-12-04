From within Flax, the terminal is controlled using standard ANSI escape sequences.  Those sequence IDs, names, purpose, and index are listed in the table below.

To use any of the predefined sequences or constants, you use the '**out terminal, constant**' syntax.  For those sequences which require additional information such as '**cursorColumn**' and '**cursorRow**' you must load the required value into the '**A**' register, using '**lda**' before use.

Flax provides a basic subset of escape sequences, but there is nothing stopping you from creating your own sequences with a '**db**' byte, or quoted string, type variable, and just outputting it with the '**out variableName**' syntax.

**Using a terminal control sequence:**

	out terminal, brightBlue
	
	lda 10
	out terminal, cursorColumn

**Builtin control sequences:**

| Constant | Value | Type | Usage |
| :-- | :--: | :--: | :-- |
clearScreen | 0 | control | Clears the screen but does not home the cursor to the top left of screen.
clearLine | 1 | control | Clears the line the cursor is on.
clearHistory | 2 | control | Clears the scroll back history but not the screen.
resize | 3 | Control |	Alters the column and row count within the terminal, if supported by your terminal.  Values are loaded into the '**KeyValue**' pairs '**columnCount**' and '**rowCount**'. (RC1 or later)
cursorScreenHome | 4 | control | Moves the cursor to the top left of the screen.
cursorLineHome | 5 | control | Moves the cursor to the start of the current line.
cursorUp | 6 | control | Moves the cursor up one row.
cursorDown | 7 | control | Moves the cursor down one row.
cursorRight | 8 | control | Moves the cursor right one column.
cursorLeft | 9 | control | Moves the cursor left one column.
cursorColumn | 10 | control | Moves the cursor to the specified column loaded into the '**A**' register.
cursorRow | 11 | control | Moves the cursor to the specified row loaded into the '**A**' register.
cursorHide | 12 | control | Hides the cursor.
cursorShow | 13 | control | Shows the cursor.
styleReset | 14 | style | Resets all text styles and colours for all subsequent characters.
styleBold | 15 | style | Sets the text style to bold for all subsequent characters.
styleItalic | 16 | style | Sets the text style to italic for all subsequent characters.
styleUnderLined | 17 | style | Sets the text style to underlined for all subsequent characters.
styleBlinkOn | 18 | style | Enables the text blinking style for all subsequent characters.
styleBlinkOff | 19 | style | Disables the text blinking style for all subsequent characters.
colorReset | 20 | colour | Resets both the foreground and background colour to terminal default.
colorResetFC | 21 | colour | Resets the foreground colour to terminal default.
colorResetBC | 22 | colour | Resets the background colour to terminal default.
dimBlack | 23 | colour | Sets then foreground colour for all subsequent characters to dim black.
dimRed | 24 | colour | Sets the foreground colour for all subsequent characters to dim red.
dimGreen | 25 | colour | Sets the foreground colour for all subsequent characters to dim green.
dimYellow | 26 | colour | Sets the foreground colour for all subsequent characters to dim yellow.
dimBlue | 27 | colour | Sets the foreground colour for all subsequent characters to dim blue.
dimMagenta | 28 | colour | Sets the foreground colour for all subsequent characters to dim magenta.
dimCyan | 29 | colour | Sets the foreground colour for all subsequent characters to dim cyan.
dimWhite | 30 | colour | Sets the foreground colour for all subsequent characters to dim white.
black | 31 | colour | Sets the foreground colour for all subsequent characters to black.
red | 32 | colour | Sets the foreground colour for all subsequent characters to red.
green | 33 | colour | Sets the foreground colour for all subsequent characters to green.
yellow | 34 | colour | Sets the foreground colour for all subsequent characters to yellow.
blue | 35 | colour | Sets the foreground colour for all subsequent characters to blue.
magenta | 36 | colour | Sets the foreground colour for all subsequent characters to magenta.
cyan | 37 | colour | Sets the foreground colour for all subsequent characters to cyan.
white | 38 | colour | Sets the foreground colour for all subsequent characters to white.
brightBlack | 39 | colour | Sets the foreground colour for all subsequent characters to bright black.
brightRed | 40 | colour | Sets the foreground colour for all subsequent characters to bright red.
brightGreen | 41 | colour | Sets the foreground colour for all subsequent characters to bright green.
brightYellow | 42 | colour | Sets the foreground colour for all subsequent characters to bright yellow.
brightBlue | 43 | colour | Sets the foreground colour for all subsequent characters to bright blue.
brightMagenta | 44 | colour | Sets the foreground colour for all subsequent characters to bright magenta.
brightCyan | 45 | colour | Sets the foreground colour for all subsequent characters to bright cyan.
brightWhite | 46 | colour | Sets the foreground colour for all subsequent characters to bright white.
bgBlack | 47 | colour | Sets the background colour for all subsequent characters to black.
bgRed | 48 | colour | Sets the background colour for all subsequent characters to red.
bgGreen | 49 | colour | Sets the background colour for all subsequent characters to green.
bgYellow | 50 | colour | Sets the background colour for all subsequent characters to yellow.
bgBlue | 51 | colour | Sets the background colour for all subsequent characters to blue.
bgMagenta | 52 | colour | Sets the background colour for all subsequent characters to magenta.
bgCyan | 53 | colour | Sets the background colour for all subsequent characters to cyan.
bgWhite | 54 | colour | Sets the background colour for all subsequent characters to white.
bgBrightBlack | 55 | colour | Sets the background colour for all subsequent characters to white.
bgBrightRed | 56 | colour | Sets the background colour for all subsequent characters to bright black.
bgBrightGreen | 57 | colour | Sets the background colour for all subsequent characters to bright red.
bgBrightYellow | 58 | colour | Sets the background colour for all subsequent characters to bright yellow.
bgBrightBlue | 59 | colour | Sets the background colour for all subsequent characters to bright blue.
bgBrightMagenta | 60 | colour | Sets the background colour for all subsequent characters to bright magenta.
bgBrightCyan | 61 | colour | Sets the background colour for all subsequent characters to bright cyan.
bgBrightWhite | 62 | colour | Sets the background colour for all subsequent characters to bright white.

Constants in this table can only be used with the '**out terminal, word**' instruction syntax.

The operation of these control sequences depends entirely on the configuration or capabilities of your terminal; none, some, or all may function as expected or not at all.  On '**macOS**' you may need to disable '**Dynamic Foreground Colours**' for the colour codes to be displayed with the correct Hue and Saturation.


### Creating Custom ANSI Sequences (RC1 or later)

If you don't wish to use any of the supplied ANSI sequences, it is easy enough to create your own.  All that is required is an implicit escape sequence on a keySet or the creation of a '**db**' type variable, either as a quoted string with the escape sequence or a '**db**' value list of the required values.  The quoted string method is by far the easiest way.

**Creating a custom ANSI sequence.**

	out terminal <- "ansi:ESC[22;91m"

	db ansiSequence, "ESC[22;91m"

	db ansiSequence, 27, 91, 50, 50, 59, 57, 49, 109

The above sequences do exactly the same thing: when output to the console, they set the foreground colour to bright red.

The quoted sequence is by far the easiest to understand, and during the compile process, the '**ESC**' characters are replaced with the numeric equivalent for escape '**27**'  Using this method and with the addition of an '**;**' between each section, you can chain sequences together into one compound sequence to perform numerous actions.

The compiler also does not append a '**0**' or null terminator to any escape sequences it detects during compile.

### Using a Custom ANSI Sequence

Using custom ANSI sequences is far easier than you might first think.  You can either print them direct to the console with the '**out variableName**' syntax, attached directly to a keySet or as a variable within a keySet on the '**out terminal**' instruction.

When used on a keySet you can either enter the sequence implicitly or use a variable, and an error will occur if you attempt to add a keySet when a system sequence is also present.

**Using a custom ANSI sequence.**

	out ansiSequence

	out terminal <- "ansi:ESC[22;91m"

	out terminal <- "ansi:ansiSequence"

	;This would produce an error
	out terminal, brightRed <- "ansi:ansiSequence"

	db ansiSequence, "ESC[22;91m"




