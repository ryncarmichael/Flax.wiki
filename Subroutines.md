As with everything else in Flax, the setup of a subroutine is quite simple.  All that is required is a label terminated with an '**rts**' instruction.  In truth, even the IRQ is a subroutine, though one which you can't directly jump to and which must be terminated with an '**rti**' instruction required by an IRQ.

	mySubroutine:
		pusha
	
		//subroutine code	
	
		popa
		rts

Subroutines are considered a part of '**structured programming**' and good program design.  In Flax, they are called with the '**jsr**', '**jsrnz**', and '**jsrz**' instructions.  You '**should never**' jump into or out of a subroutine using an '**unstructured jump**'.  Doing so could result in stack overflow or underflow conditions, resulting in a system error.

It is also considered good practice to back up and restore any system registers you might be changing in that subroutine so that they are returned to their prior state on exit.  The '**pusha**' and '**popa**' instructions make this simple.  If you're only modifying one register, then you can singularly back up and restore that single register using the '**push**' and '**pop**' instructions, which require you to provide the register name as a parameter.

There is no restriction on subroutines calling other subroutines, as creating small subroutines of re-useable code is good practice and reduces code duplication.  Be careful though that you don't unknowingly call any previously called subroutine from a later subroutine, as this will result in a circular call state and an execution stack overflow condition.

If you wish to pass parameters to another subroutine without using a predefined variable, you have two options.  The simplest is to place the value you wish to pass into either register '**r0**' or '**r1**', and in fact, these registers were provided for exactly this purpose and are not backed up or restored with the '**pusha**' or '**popa**' instructions.

The second and more tricky option is to place the value(s) you wish to pass onto the stack with the '**push**' instruction after you've restored any changes made to the system registers.  If you've used the above example and have used '**pusha**' and '**popa**' to preserve the system registers, using '**r0**' or '**r1**' becomes a viable option and does not require the use of any permanent storage.

Note that when retrieving items from the stack, they must be restored in the reverse order to that in which they were placed.  Also, you should never assume that the contents of '**r0**' and '**r1**' remain unchanged.  They were provided explicitly for use as temporary storage when passing values to and from subroutines or other general tasks when permanent storage is not required.   They are not backed up automatically in any way unless by yourself.

The only way to be one hundred percent certain that there has been no change to your parameter or return value is to define a variable as an implicit storage location.

If you wish to return a value from a subroutine when complete and don't wish to use any permanent storage registers, '**r0**' and '**r1**' are your best options.

If you don't wish to use registers, you can push the return value(s) onto the stack after restoring the system registers. In such a case, though, your return value(s) would need to be stored in '**r0**' or '**r1**' to avoid being overwritten, so such an approach would seem counterintuitive.

The best approach when choosing this path is to only back up and restore those registers you are changing singularly rather than using '**pusha**'.  Use the '**push**' and '**pop**' instructions to do this, though remember to restore them in the reverse order in which they were placed.  On the final line before the '**rts**' instruction, you would then place your return value on the stack.

This can be tricky to get right the first time, as the process of restoring the registers at the end may result in your return value being overwritten.  As stated previously though, registers '**r0**' and '**r1**' are not affected by the '**pusha**' or '**popa**' instructions, so they are still your best solution; however, one of The Flax Project's core goals is to promote creative thinking and inventive solutions.

	mySubroutine:
		pop r0	;Get the passed value off the stack
		pusha		;Backup the system registers
	
		//subroutine code	

		popa		;Restore the system registers
		push r0	;Place your return value on the stack
		rts

Optionally, if your editor supports subroutine detection, you can place the optional '**@fn**' flag before your subroutine to aid your editor in finding those labels used as subroutine entry points.  It is stripped during compilation and provides no additional language functionality. _(Requires Beta 1.9 or later.)_