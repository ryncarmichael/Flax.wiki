Flags and Key Value Pairs are values or settings within the Flax runtime which can be changed at any time within your active program to give far greater control over active features and system performance.

Regardless of which, flags or keys, are all modified with the '**sys**' instruction with the appropriate worded constant.

A point to note: attempting to set either a Flag or Key Value Pair to an incorrect value will result in a system error.  We could just assume the default instead, but hiding mistakes does not promote learning.

### Flags

Flags are settings which are controlled with a simple true/false condition.  Auto pausing or enabling or disabling the IRQ system are two such examples.

| Constant | Default | Purpose |
| :--- | :---: | :--- |
autoLineFeedEnabled | false | Controls the enabled state of line feeds after numeric print operations.
autoPauseEnabled | false | Controls the enabled state of the auto pause system during yield phases.
autoSpaceEnabled | true | Controls the enabled state of space separation during numeric print operations.
autoUpperCaseEnabled | false | Controls the enabled state of the auto upper case setting for when reading from the keyboard.  When enabled, lower case character codes are converted to their upper case equivalents, which helps in programming when case sensitivity is not a requirement.
debugEnabled | false | Controls the enabled state of displaying debug information after program execution.
divideByZeroErrorEnabled | true | Controls the enabled state of detecting and displaying an error on a divide or modulus divide by zero.
irqEnabled | false | Controls the enabled state of the IRQ system.
useResourcePathEnabled | false | Controls whether the resource path is returned instead of the fileIO path.  Needed when loading resources related to your program.

**Setting a runtime flag:**

	lda true
	sys flag, debugEnabled


### Key Value Pairs

Key Value Pairs are settings which require a value within a specific range and, as such, provide granular control over settings, including system performance or floating-point precision.  All have a minimum and maximum setting as well as a recommended default which falls within the allowable range.

| Constant | Minimum | Maximum | Default | Usage |
| :--- | :---: | :---: | :---: | :--- |
autoPauseTime | 5 | 500 | 20 | Controls the time the runtime thread sleeps during a yield phase if the flag '**autoPauseEnabled**' is set to true.
columnCount | 10 | 200 | 80 | Controls the number of columns within the terminal, if your terminals supports dynamic changing of size. (RC1 or later)
floatingPointPrecision | 1 | 10 | 2 | Controls the number of decimal places that are printed with a floating-point number when output to the console.
hltPollingTime | 10 | 100 | 20 | Controls the time the '**hlt**' instruction sleeps the main runtime thread before checking the keyboard for a keypress to resume program execution.
irqPerformance | 20 | 100 | 20 | Control the number of yield phases which have to occur before the IRQ system will trigger.  This setting is also reliant on the IRQ system having been properly configured.
rowCount | 10 |	100 | 25 | Controls the number of rows within the terminal, if your terminal support dynamic changing of size. (RC1 or later)
sysPerformance | 5 | 50000 | 1000 | Controls the number of assembly instructions executed before a yield phase occurs.  Higher numbers offer greater performance, though at the cost of higher CPU loads.

**Setting a Key Value Pair**

	lda 40
	sys value, autoPauseTime

