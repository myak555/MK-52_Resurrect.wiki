## MK-52 implemented functions 31-Dec-2020

### Layer and Mode Keys:

**F** - calls the second keyboard layer

**K** - calls the third keyboard layer

**A** - calls the fourth keyboard layer

**↑↓** - In AUTO mode, changes between degrees, radians and grads. In PROG and FILE mode, selects the the fifth keyboard layer

### Basic Keys:

**←STEP** (**←ШГ**) - Previous program line

**STEP→** (**ШГ→**) - Next program line

**B/O** - Returns to zero program line, resets program stack

**S/P** (**C/П**) - Starts / pauses the program

**M→X** (**П→X**, also **Пx** in some books) [**0** to **F** or **L0** to **L3**] - Puts Memory or Loop Register content in Register X

**X→M** (**X→П**, also **П** in some books) [**0** to **F** or **L0** to **L3**] - Puts content of Register X into Memory or Loop Register

**GOTO** (**БП**) [**0** to **9** or "B↑"] - Goes to line number

**GOSUB** (**ПП**) [**0** to **9** or "B↑"] - In AUTO mode, executes one program line; in PROG mode, executes subroutine at the line indicated

**0** to **9** and **.** - Number entry

**/-/** - Sign change

**-** - Copies X to Bx, subtracts X from Y, pops stack, puts result in X

**+** - Copies X to Bx, adds X to Y, pops stack, puts result in X

**↔** - Copies X to Bx, swaps X and Y

**EE** (**BП**) - Exponent entry

**÷** - Copies X to Bx, divides Y by X, pops stack, puts result in X

**×** - Copies X to Bx, multiplies X and Y, pops stack, puts result in X

**B↑** - Completes any number entry or pushes the stack

**Cx** - Deletes the last number entry or clears X

### F-Keys (yellow labels above the keys):


**FX<0** (IFNOT X<0 GOTO <line number>) - Continues execution past the line if X is negative

**FX=0** (IFNOT X==0 GOTO <line number>) - Continues execution past the line if X is zero

**FX≥0** (IFNOT X>=0 GOTO <line number>) - Continues execution past the line if X is positive

**FX≠0** (IFNOT X!=0 GOTO <line number>) - Continues execution past the line if X non-zero

**FL0** (WHILE L0>0 GOTO <line number>) - Loop by register L0

**FL1** (WHILE L1>0 GOTO <line number>) - Loop by register L1

**FL2** (WHILE L2>0 GOTO <line number>) - Loop by register L2

**FL3** (WHILE L3>0 GOTO <line number>) - Loop by register L3

**Fsin** - Copies X to Bx, computes Sin(X), puts result in X

**Fsin⁻¹** - Copies X to Bx, computes Arcsin(X), puts result in X

**Fe<sup>x</sup>** - Copies X to Bx, computes Exp(X), puts result in X

**F10<sup>x</sup>** - Copies X to Bx, computes 10<sup>x</sup>, puts result in X

**Fcos** - Copies X to Bx, computes Cos(X), puts result in X

**Fcos⁻¹** - Copies X to Bx, computes Arccos(X), puts result in X

**Flg** - Copies X to Bx, computes Log<sub>10</sub>(X), puts result in X

**F◌** - Copies X to Bx, pops stack, copies Bx to T

**Ftg** - Copies X to Bx, computes Tan(X), puts result in X

**tg⁻¹** - Copies X to Bx, computes Arctan(X), puts result in X

**ln** - Copies X to Bx, computes natural logarithm of X, puts result in X

**ABT** - Puts calculator in AUTO mode

**√** - Copies X to Bx, computes square root of X, puts result in X

**π** - Copies X to Bx, pushes stack, puts 3.1415926... in X

**x<sup>y</sup>** - Copies X to Bx, computes X^Y, puts result in X (note Y remains in stack!)

**ПРГ** - Puts calculator in PROG mode

**1/x** - Copies X to Bx, computes 1/X, puts result in X

**x<sup>2</sup>** - Copies X to Bx, computes X*X, puts result in X

**Bx** - Pushes stack, Swaps Bx and X

**CF** - Cancels F-button mode

### K-Keys (blue labels above the keys):

**K-X<0** (IFNOT X<Y GOTO <line number>) - Continues execution past the line if X is less than Y

**K-X=0** (IFNOT X==Y GOTO <line number>) - Continues execution past the line if X is equal to Y

**K-X≥0** (IFNOT X>=Y GOTO <line number>) - Continues execution past the line if X is more or equal to Y

**K-X≠0** (IFNOT X!=Y GOTO <line number>) - Continues execution past the line if X is not equal to Y

**K-M→X** (**KП→X**, also **KПx** in some books) [**0** to **F** or **L0** to **L3**] - Copies X into Bx, pushes stack, puts Extended Memory content to X by address stored in the register; registers 0-3 are auto-decremented, registers 4-6 are auto-incremented

**K-X→M** (**KX→П**, also **KП** in some books) [**0** to **F** or **L0** to **L3**] - Copies X into extended Memory by the address in the register; registers 0-3 are auto-decremented, registers 4-6 are auto-incremented

**K-БП** - Deliberately not implemented

**K-ПП** - Deliberately not implemented

**K-[X]** - Copies X to Bx, puts whole part of X into X

**K-|X|** - Copies X to Bx, puts absolute value of X into X

**K-e<sup>x</sup>** - Copies X to Bx, pushes stack, puts e=2.71828... into X

**K-HOП** (#) - in PROG mode, toggles line comment

**K-{X}** - Copies X to Bx, puts fractional part of X into X

**K-ЗH** (SIGN) - Copies X to Bx, puts into X: 1 if X>0, 0 if X==0, and -1 if X<0

**K-lg** - Copies X to Bx, Log<sub>Y</sub>(X), puts result in X (note Y remains in stack!)

**K˄** - Copies X to Bx, converts X and Y to integers, computes Bitwise AND between X and Y, pops stack, puts result into X 

**K-max** - Copies X to Bx, puts max(X,Y) into X, pops stack

**K-°′→** - Copies X to Bx, converts X in degrees(hours) and minutes representation into decimal degrees(hours)

**K-°′″→** - Copies X to Bx, converts X in degrees(hours), minutes and seconds representation into decimal degrees(hours)

**K˅** - Copies X to Bx, converts X and Y to integers, computes Bitwise OR between X and Y, pops stack, puts result into X 

**K-→°′** - Copies X to Bx, converts X expressed in decimal degrees(hours) into degrees(hours) and minutes representation 

**K-→°′″** - Copies X to Bx, converts X expressed in decimal degrees(hours) into degrees(hours), minutes and seconds representation

**K¤** - Copies X to Bx, converts X and Y to integers, computes Bitwise XOR between X and Y, pops stack, puts result into X 

**K-СЧ** (RAND) - Copies X to Bx, pushes stack, puts a pseudo-random number in the range from 0.0 to 1.0 into X

**K-¤** - Copies X to Bx, converts X into an integer, computes Bitwise NOT of X, puts result into X 

### A-Keys (additional functions, for this Resurrect only):

**A-X<0** (LT> {text}) - sets/resets the T-register label

**A-X=0** (LZ> {text}) - sets/resets the Z-register label

**A-X≥0** (LY> {text}) - sets/resets the Y-register label

**A-X≠0** (LX> {text}) - sets/resets the X-register label

**А-M→X** [address] - Copies X into Bx, pushes stack, puts Extended Memory content to X by the address

**А-X→M** [address] - Copies X into extended Memory by the address

**A-e<sup>x</sup>** - Copies X to Bx, pushes stack, puts 2.748282... in X

**A-ПП** - in PROG mode, inserts an additional line

**A-0** - in PROG mode, deletes current line

**A-°′→** - Copies X to Bx, converts X in degrees into radians

**A-°′″→** - Copies X to Bx, converts X in inches into mm

**A-→°′** - Copies X to Bx, converts X in radians into degrees

**A-→°′″** - Copies X to Bx, converts X in mm into inches

**A-ПРГ** - Puts calculator in LIST mode

**A-СЧ** (SEED) - Copies X to Bx, converts X into an integer, puts result as a seed number, pops stack

**A-Cx** - Puts calculator to sleep

DEG - Set trig mode to Degrees

GRAD Set trig mode to Grads               	

RAD -Set trig mode to Radians
