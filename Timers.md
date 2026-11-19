Flax supports an unlimited number of software or inline timers, with each being able to control its own independent code stream, giving Flax the appearance of running multiple tasks at the same time.  Though not technically true, the speed of Flax's engine is such that running separate code streams in this manner is a viable option.

As with most things in Flax, configuration and implementing a timer is a simple process.  The '**gt**' _(get time)_ instruction, along with its parameters of '**timerTimeNow**' or '**timerTimeSince**', paired with '**cmp**' the comparison operator, covers most of what's required.

	_start:
		gt timerTimeNow
		sta timer
	
	mainLoop:
		lda timer
		gt timerTimeSince
		cmp 1000 ;one second
		jg notExpired
		jsr timerExpired
	notExpired:
	
		jp mainLoop
	
	catch:
		brk

	timerExpired:
		pusha

		;Timer Code

		;Reset Timer
		gt timerTimeNow
		sta timer
	
		popa
		rts
	
	dd timer, 0

The parameters passed to the '**gt**' instruction are used to first get the start time, then secondly calculate the difference between them.  Paired with the comparison operator '**cmp**', it's easy to configure as many repeating or single-shot timers as you require.

**Note:** For granularity, timer times are returned in milliseconds, so 1000 would be one second, and 500 half a second.

All timers need to be checked within a frequently running code stream, and for repeating timers, the timer needs to be reset whenever it expires.