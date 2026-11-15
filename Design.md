Flax is not just an update to an earlier version with reworked legacy code and a fancy new front end.  It has been completely rewritten from scratch, utilising the latest in high-speed languages and compilers.

To say that Flax is fast would be an understatement.  Prior versions saw instructions per second counts of about one hundred million instructions at best.  The latest version regularly breaks the six hundred million barrier, making it suitable for more than just learning or as a novel toy to play with.

To achieve these results, we tested many modern, performant languages and compilers by running the same performance testing code we've run ever since the very first version, before finally settling on the one language, **[Odin](https://odin-lang.org)**, which provided both the best performance and just clicked with the development team, allowing us to get up to speed very quickly.

Flax in itself is not multi-threaded, which might seem odd in this day and age; it has a unique flags-less designed microkernel with a RISC-style instruction set specifically chosen to aid in education but without limiting anything.

From the very first version, we've tried to emulate the design philosophy of early microprocessors, but that doesn't mean you can't appear to do more than one thing at a time.  With an interrupt system, unlimited timers, and a full suite of branching instructions, you can easily create as many sudo threads as you'd like, without the dangers and complexity of making everything thread-safe.

The biggest problem we've had during development was discovering how to slow it down, something that the upcoming changes in Beta 1.8 are only making more difficult.  Not that we're complaining.

Although Flax appears assembly-like in nature, its default instruction set excludes such things as binary operators or carry flags you'd encounter in true assembly coding.  Flax was originally designed to fill a niche role, one in education, where its reduced instruction set would promote creative thinking and problem-solving skills while still teaching low-level programming concepts.

Even though education usage is still high on our agenda, there is no reason that Flax couldn't be used beyond the confines of the classroom as a high-speed scripting language, entertainment, or for cluster computing tasks.  Personal education or even just for the fun of trying something different are also driving factors.