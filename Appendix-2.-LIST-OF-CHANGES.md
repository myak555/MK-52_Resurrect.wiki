## This list describes differences between the "Classic MK-52" and this "MK-52 Resurrect"

### Layer and Mode Keys:

**A** - calls the fourth keyboard layer (In MK-52, this key was used for external memory operations)

**↑↓** - In AUTO mode, changes between degrees, radians and grads. In PROG and FILE mode, selects the the fifth keyboard layer (In MK-52, this key was used for external memory operations)

### Basic Keys:

**M→X** [**F**, **L0** to **L3**] - Additional registers F, L0, L1, L2, L3 are implemented

**X→M** [**F**, **L0** to **L3**] - Additional registers F, L0, L1, L2, L3 are implemented

**GOTO** [**0** to **9** or "B↑"] - The line number is added to the command

**GOSUB** [**0** to **9** or "B↑"] - The line number is added to the command

**0** to **9** and **.** - The number is now takes a single command line

**Cx** - Wakes the calculator from sleep; in number edit mode - erases the last digit entered instead of erasing the entire entry

### F-Keys (yellow labels above the keys):

**↑↓** (DEG) - Set trig mode to Degrees (In MK-52, this mode was set by a thumb switch)

**X<0** (IFNOT X<0 GOTO <line number>) - The line number is added to the command

**X=0** (IFNOT X==0 GOTO <line number>) - The line number is added to the command

**X≥0** (IFNOT X>=0 GOTO <line number>) - The line number is added to the command

**X≠0** (IFNOT X!=0 GOTO <line number>) - The line number is added to the command

**L0** (WHILE L0>0 GOTO <line number>) - The line number is added to the command

**L1** (WHILE L1>0 GOTO <line number>) - The line number is added to the command

**L2** (WHILE L2>0 GOTO <line number>) - The line number is added to the command

**L3** (WHILE L3>0 GOTO <line number>) - The line number is added to the command

### K-Keys (blue labels above the keys):

**↑↓** (RAD) - Set trig mode to Radian (In MK-52, this mode was set by a thumb switch)

**KX<0** (IFNOT X<Y GOTO <line number>) - The line number is added to the command

**KX=0** (IFNOT X==Y GOTO <line number>) - The line number is added to the command

**KX≥0** (IFNOT X>=Y GOTO <line number>) - The line number is added to the command

**KX≠0** (IFNOT X!=Y GOTO <line number>) - The line number is added to the command

**KБП** - Deliberately not implemented

**KПП** - Deliberately not implemented

**K-e<sup>x</sup>** - Copies X to Bx, pushes stack, puts e=2.71828... into X

**HOП** (#) - in PROG mode, toggles line comment

**K-lg** (LOG) - Copies X to Bx, pops stack, computes Log<sub>Y</sub>(X), puts result in X

### A-Keys (additional functions, for this Resurrect only):

**↑↓** (GRAD) - Set trig mode to Grads (In MK-52, this mode was set by a thumb switch)

**AX<0** (LT> {text}) - sets/resets the T-register label

**AX=0** (LZ> {text}) - sets/resets the Z-register label

**AX≥0** (LY> {text}) - sets/resets the Y-register label

**AX≠0** (LX> {text}) - sets/resets the X-register label

**АM→X** [address] - Copies X into Bx, pushes stack, puts Extended Memory content to X by the address

**АX→M** [address] - Copies X into extended Memory by the address

**A-e<sup>x</sup>** - Copies X to Bx, pushes stack, puts 2.748282... in X

**A-ПП** - in PROG mode, inserts an additional line

**A-0** - in PROG mode, deletes current line

**A←°′** (<-RAD)- Copies X to Bx, converts X in degrees into radians

**A-ABT** - Puts calculator in FILE mode

**A←°′″** (<-IN)- Copies X to Bx, converts X in inches into mm

**A°′→** - (RAD->)Copies X to Bx, converts X in radians into degrees

**A°′″→** - (IN->) Copies X to Bx, converts X in mm into inches

**A-ПРГ** - Puts calculator in LIST mode

**A-СЧ** (SEED) - Copies X to Bx, converts X into an integer, puts result as a seed number, pops stack

**A-Cx** - Puts calculator to sleep
