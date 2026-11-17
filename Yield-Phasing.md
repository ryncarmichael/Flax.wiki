Yield Phasing is the process employed by the Flax runtime to offload CPU time back to the operating system and other applications.  It also allows the system to update the status of the Flax process so that it doesn't appear to be unresponsive within the Activity Monitor.
The time and frequency of yield phases are controlled with the '**Key-Value Pair**' '**sysPerformance**' which controls how many assembly language instructions are executed before a yield occurs.

The default of '**1000**' instructions should provide ample performance for most situations, though you have the freedom to adjust this value between '**5 and 50,000**' inclusive; however, higher settings may increase performance but they also incur the penalty of increased CPU load.

During a yield phase, there are three other things which may also occur: the release of CPU time with a system-level '**thread.yield**', an '**autoPause**' may run if the appropriate '**flag**' has been set, and lastly, an IRQ may trigger if the IRQ system has been enabled and the configured number of yield phases has been reached since the last IRQ operation.

### System Yield

A system yield is the simplest and default action that will occur in a yield phase if no other options have been set.  This is an OS-level system call to release CPU time from the Flax process to any other waiting processes.

This has very little impact on lowering CPU usage, but it does allow the Flax process status to be updated by the system so that it doesn't appear as though it isn't responding.

### Auto Pause

If Auto Pause is configured by setting the '**autoPause**' flag to true, it replaces the above system yield operation in favour of sleeping the runtime thread for a configured number of milliseconds.
 
The auto-pause time, if you wish to change it from default, can be set with the '**Key-Value Pair**' '**autoPauseTime**'.

Setting an '**auto-pause**' in favour of a standard system yield has a huge impact on CPU usage, often dropping it to almost zero.  As with system yield, the status of the Flax process is communicated to the operating system.

Enabling an '**auto-pause**' is the recommended option in most cases, especially if your program is mostly idle waiting for user interaction, so you might be wondering why it isn't set as default.

Learning the system and understanding its quirks and intricacies is again our core focus.  If we were to enable auto-pause by default, you would probably never know or go looking for a solution to lower your program's CPU usage.

### IRQ activation

The last thing which might occur during a yield phase is the triggering of an IRQ.  IRQs, if configured, are triggered after a set number of yield phases and function much like a background thread to run tasks not easily implemented into your main code stream.

Consult the IRQ section for more detail on their setup, but to get started, their frequency of triggering can be easily adjusted with the '**irqPerformance**' '**Key-Value Pair**'.

### Software Yield.

The '**yld**' instruction is used to trigger an immediate '**yield phase**' without the requirement to wait for the set number of instructions to be executed.

Note, however, that triggering a yield in this fashion may also cause a '**system yield**', an '**autoPause**' or even an interrupt to trigger if the interrupt trigger threshold has been reached.

Although there is no real negative impact in forcing a yield, the frequency of interrupts, timers, and the '**autoPause**' system will be affected if you've set them to run at known intervals.

There should be little reason to ever manually force a yield in this manner, though the '**yld**' instruction is provided just in case.