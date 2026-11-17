Flax has support for both full-line comments and post-instruction, or inline, comments placed on the same line as the instruction.  There is '**no**' support for larger block-style comments within an opening and closing tag.

Regardless of the style of comment used, all are prefixed with the ';' character, which is somewhat of a tradition in assembly language.

	;This is a line style comment
	_start:
		lda 10

	_start:
		lda 10 ;This is an inline comment
