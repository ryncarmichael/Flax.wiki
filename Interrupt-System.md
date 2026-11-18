The Flax engine includes an implementation of a retro-style IRQ or Interrupt system.  Using IRQs, you can run multiple code streams simultaneously or use it as a background process to handle cleanup tasks not easily added to your main code stream.

The system is extremely simple to use.  All that is required is an '**_irq:**' label/subroutine block terminated with an '**rti**' or return from interrupt instruction.  Unless you wish to change any of the defaults using the '**sys**' instructions, little else is required.  The compiler sets everything else up for you.  For more information, consult the '**sys**' instruction reference or the constants table for flags and key-value pairs which control the IRQ's operation. 

A point to note is that only one '**_irq:**' label and '**rti**' instruction are allowed, and it's good practice to back up and restore all the system registers when first entering or leaving the subroutine.  The instructions '**pusha**' and '**popa**' have been implemented specifically with the IRQ system in mind.

The example code below is all that is required to set up an IRQ:

	;Simple IRQ Template
	_start:
	
	mainLoop:
	
		jp mainLoop
	
	;Catch line	
		brk

	_irq:
		pusha
	
		;IRQ CODE
		
		popa
		rti

During runtime, the IRQ is run within and after a configured number of '**Yield Phases.**'  Yield Phasing is discussed more in that section, but in simple terms, it's when, after a set number of instructions have been executed, the runtime yields processor time back to the operating system, allowing other applications to update as well as communicating Flax's application status so that the runtime doesn't appear unresponsive in the Activity Monitor.

By default, the IRQ is set to trigger after twenty yield phases, and when not altered, a yield phase occurs after every thousand instructions.

These parameters are fully customisable using the '**sys**' instruction, allowing you to set either runtime flags or key-value pairs.  You can even turn the IRQ system on or off at will by adjusting the '**irqEnabled**' flag as shown below.

Note, however, that IRQ-related flags or values cannot be modified during runtime if an IRQ subroutine has not been configured.  Attempting to do so will generate a runtime error.

	lda false
	sys flag, irqEnabled

The interrupt system is also profiled during the compile process and any issues will be flagged.

### Software Interrupt

The '**irq**' instruction can be used to trigger an immediate interrupt without the requirement of waiting for the set number of yield phases to have occurred.

Note, however, that triggering an interrupt in this fashion also triggers a '**yield phase**' in which a '**system yield**' or '**autoPause**' may also occur.

You also need to consider that if you have configured your interrupts to trigger at known set intervals, then triggering an interrupt with the '**irq**' instruction will affect that timing.

Likewise, the '**yld**' instruction, used for triggering an immediate '**yield phase**', may also affect interrupt timings as interrupts are set to trigger after a set number of yield phases.