Flax has been designed with a RISC-based architecture in mind (Reduced Instruction Set Computer.) Its instruction set includes only forty-seven parent instructions (listed below), which, with variations of parameters, equates to a total of eighty-five functional opcodes or patterns. Their purpose, parameters, and syntax are detailed in the following pages. 
### Instruction Set

> [abs](ABS), [add](ADD), [bell](BELL), [brk](BRK), [csp](CSP), [cmp](CMP), [dec](DEC), [div](DIV), [gt](GT), [hlt](HLT), [idiv](IDIV), [in](IN), [inc](INC), [irq](IRQ), [jg](JG), [jgz](JGZ), [jl](JL), [jlz](JLZ), [jnz](JNZ), [jp](JP), [jsr](JSR), [jsznz](JSRNZ), [jsrz](JSRZ), [jz](JZ), [lda](LDA), [len](LEN), [lp](LP), [mod](MOD), [mul](MUL), [neg](NEG), [nop](NOP), [out](OUT), [pop](POP), [popa](POPA), [push](PUSH), [pusha](PUSHA), [rnd](RND), [rti](RTI), [rts](RTS), [sqrt](SQRT), [sta](STA), [stb](STB), [stc](STC), [sub](SUB), [sys](SYS), [xch](XCH), [yld](YLD)

Such a reduced instruction set may at first appear limiting, but one of the goals of Flax is to teach functional programming concepts, which often require inventive solutions.  A reduced instruction set is not a limitation, though a lack of imagination and critical thinking is.

This list of instructions may appear short, but it was chosen with care.  There is nothing that can't be done with creative use and careful consideration.  RISC processors, by design, often require more instructions to be run to complete a similar task than their bigger brother, the CISC processor (Complex Instruction Set Computer), but generally, they perform quicker.

Each instruction, or pattern to clarify further, is a completely separate opcode on the CPU, which is just a fancy way of saying what part of the chip gets turned on when a particular instruction is run.

Each of them does one thing and one thing only, and they do that one thing extremely fast.

### Parameter Types

Instructions within Flax are often capable of accepting a number of different parameter types.  Detailed below is the list of parameter types, and in the following pages, a detailed reference of their allowed usage within Flax's instruction set.

| Parameter&nbsp;Type | Description |
| :-- | :-- |
address | The address of a variable loaded in the '**A**' register using the '**lda #variableName**' syntax.
constant | A positive or negative numeric value, either a byte, integer, floating point, or a generic constant such as '**true**', '**false**', or '**pi**'.
label | A label name without the '**:**' suffix defined within the code and used by structured or unstructured jump instructions.
pointer | When enclosed in '**[ ]**' brackets, the enclosed '**register**' can be used as a pointer to a variable, allowing for passing a variable address to a generic subroutine which allows addressing it without requiring its name to be specified.  This is only compatible with variable addresses and the first register on the line.
register | One of the named system or general-purpose registers.
variable | A named variable of any type defined in code using the correct variable declaration syntax.
word | A worded constant defined in the constants library, which will be replaced with its numeric equivalent during compilation.  Words are constrained to only function with specific instructions and can't be replaced with their numeric equivalent in code.

### Syntax, Patterns and Variations

The following pages in this section of the knowledge base document all instructions and their valid patterns.  Each instruction is listed individually for ease of navigation and readability.
