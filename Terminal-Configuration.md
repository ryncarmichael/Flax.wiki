Most terminals have a configuration option for the amount of memory or number of scroll-back lines being stored, both when the terminal is running and what is restored after exiting and reloading.

Many terminals set this value to '**available memory**' or a very high number, which, when the terminal is running, may appear as a memory leak as the amount of memory consumed by the terminal process will continue to grow as the amount of scroll-back history is retained.

We recommend adjusting this value to a more conservative setting.  A value of **100** or less is appropriate as it is unlikely most users would ever need to scroll back further than that.
  
Our recommended configuration on macOS for running Flax is shown below; you can also create profiles for other situations if you don't want to make this change global.

<img width="779" height="740" alt="Screenshot 2026-11-15 at 1 38 05 pm" src="https://github.com/user-attachments/assets/4bc05853-c221-4956-b2f2-69ef70851677" />

One positive side effect of making this change is a noticeable performance increase in both the terminal and Flax.

### Font Choice

When configuring your terminal, you should also take into consideration the font being used.  It's best to use a mono-spaced, fixed-width font, but also one with regular, bold, italic, and bold italic styles.  We highly recommend '**Menlo**', as it has all the styles along with a huge number of specialised UTF characters.