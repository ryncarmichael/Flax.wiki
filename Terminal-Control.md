From within Flax, the terminal is controlled using standard ANSI escape sequences.  Those sequence IDs, names, purpose, and index are listed in the table below.

To use any of the predefined sequences or constants, you use the '**out terminal, constant**' syntax.  For those sequences which require additional information such as '**cursorColumn**' and '**cursorRow**' you must load the required value into the '**A**' register, using '**lda**' before use.

Flax provides a basic subset of escape sequences, but there is nothing stopping you from creating your own sequences with a '**db**' byte, or quoted string, type variable, and just outputting it with the '**out variableName**' syntax.

Using a terminal control sequence:

	out terminal, brightBlue
	
	lda 10
	out terminal, cursorColumn

**Builtin control sequences:**

| Constant | Value | Type | Usage |
| :-- | :--: | :--: | :-- |
clearScreen | 0 | control | Clears the screen but does not home the cursor to the top left of screen.
clearLine | 1 | control | Clears the line the cursor is on.
clearHistory | 2 | control | Clears the scroll back history but not the screen.
setSize | 3 | Control |	Sets the column and row count of the terminal, if supported by your terminal.  Values are loaded into the '**KeyValue**' pairs '**columnCount**' and '**rowCount**'. (RC1 or later)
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