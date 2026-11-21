In most cases when reading key codes from the keyboard using the '**in**' instruction, Flax returns the standard ascii value for the key, so an uppercase '**A**' would be '**65**' and the lowercase equivalent '**97**'.

To trap most keys, all you need is an '**ascii table**' with the decimal codes as a reference.

Where it becomes a problem, however, is with extended key codes from special keys such as the arrow keys, where the system returns a whole sequence of numbers to identify the key.

To manage this, you could capture the entire keyboard buffer into a memory block using '**in keyBoardBuffer**' then decode it yourself, or, because we occasionally try to be nice, you could use the special listed values below which we've defined to help.  Later there is also a table of escape sequences for other keys which we haven't defined special numbers for yet.

| Key | Alternate Value |
| :--- | :---: |
Up Arrow | 1000
Down Arrow | 1001
Right Arrow | 1002
Left Arrow | 1003

If case sensitivity is not a requirement, you can also enable the '**autoUpperCaseEnabled**' flag with the '**sys**' instruction to automatically convert all lowercase character codes to uppercase, which makes trapping key codes even easier.

### Escape Sequences

| Key | Escape Sequence |
| :-- | :-- |
Forward Delete | 27,91,51,126
F1 | 27,79,80
F2 | 27,79,81
F3 | 27,79,82
F4 | 27,79,83
F5 | 27,91,49,53,126
F6 | 27,91,49,55,126
F7 | 27,91,49,56,126
F8 | 27,91,49,57,126
F9 | 27,91,50,48,126
F10 | 27,91,50,49,126
F11 | 27,91,50,51,126
F12 | 27,91,50,52,126
F13 | 27,91,50,53,126
F14 | 27,91,50,54,126
F15 | 27,91,50,56,126
F16 | 27,91,50,57,126
F17 | 27,91,51,49,126
F18 | 27,91,51,50,126
F19 | 27,91,51,51,126

