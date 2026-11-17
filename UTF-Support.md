Flax has the ability to print UTF _(Unicode Transformation Format)_ characters or glyphs along with normal ASCII character codes.

Some font sets, such as '**Menlo**', provide a huge variety of UTF glyphs which can be used to draw graphical scenes in the terminal.  The UTF system available in Flax Beta 1.7 or later works hand in hand with the terminal system to provide colours and styles, allowing the creation of richly detailed graphical scenes.

If your terminal also supports the adjustment of line spacing, then it's possible to create seamless images which at first might not seem possible.  The '**Mandelbrot**' example included with Beta 1.7 is a simple example.

Flax's UTF system is extremely simple to use.  All that is required is to load the integer equivalent of the UTF code into the '**A**' register, then use the '**out utf**' instruction to print it to the console.  If the value relates to a valid UTF code, then the corresponding glyph will be displayed in the console.  An invalid code will be ignored.  If the code is valid but your configured font does not include an appropriate glyph or your system is not capable of displaying it, then an empty square or one with a question mark may be displayed.

Unicode U+2370, known as the '**quad question**' symbol.  It may appear as an empty box or, if completely unsupported, the text fallback is '[?]'.

As you can imagine, given the number of fonts and user configurations, it's not possible for us to determine all the possible UTF combinations.  It's up to you as the programmer to make those determinations, though applications like 'Font Book' on macOS or online services such as 'UnicodeNow' help immensely.

The following example is all that is required to output the Unicode character for the copyright symbol to the screen.  The copyright symbol **©** has the Unicode code point of U+00A9, which is 169 as a decimal integer.

	lda 169
	out utf