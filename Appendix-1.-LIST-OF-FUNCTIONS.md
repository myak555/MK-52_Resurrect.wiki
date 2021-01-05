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

**F-X<0** (IFNOT X<0 GOTO <line number>) - Continues execution past the line if X is negative

**F-X=0** (IFNOT X==0 GOTO <line number>) - Continues execution past the line if X is zero

**F-X≥0** (IFNOT X>=0 GOTO <line number>) - Continues execution past the line if X is positive

**F-X≠0** (IFNOT X!=0 GOTO <line number>) - Continues execution past the line if X non-zero

**F-L0** (WHILE L0>0 GOTO <line number>) - Loop by register L0

**F-L1** (WHILE L1>0 GOTO <line number>) - Loop by register L1

**F-L2** (WHILE L2>0 GOTO <line number>) - Loop by register L2

**F-L3** (WHILE L3>0 GOTO <line number>) - Loop by register L3

**F-sin** - Copies X to Bx, computes Sin(X), puts result in X

**F-sin⁻¹** - Copies X to Bx, computes Arcsin(X), puts result in X

**F-e<sup>x</sup>** - Copies X to Bx, computes Exp(X), puts result in X

**F-10<sup>x</sup>** - Copies X to Bx, computes 10<sup>x</sup>, puts result in X

**F-cos** - Copies X to Bx, computes Cos(X), puts result in X

**F-cos⁻¹** - Copies X to Bx, computes Arccos(X), puts result in X

**F-lg** - Copies X to Bx, computes Log<sub>10</sub>(X), puts result in X

**F-◌** - Copies X to Bx, pops stack, copies Bx to T

**F-tg** - Copies X to Bx, computes Tan(X), puts result in X

**F-tg⁻¹** - Copies X to Bx, computes Arctan(X), puts result in X

**F-ln** - Copies X to Bx, computes natural logarithm of X, puts result in X

**F-ABT** - Puts calculator in AUTO mode

**F-√** - Copies X to Bx, computes square root of X, puts result in X

**F-π** - Copies X to Bx, pushes stack, puts 3.1415926... in X

**F-x<sup>y</sup>** - Copies X to Bx, computes X^Y, puts result in X (note Y remains in stack!)

**F-ПРГ** - Puts calculator in PROG mode

**F-1/x** - Copies X to Bx, computes 1/X, puts result in X

**F-x<sup>2</sup>** - Copies X to Bx, computes X*X, puts result in X

**F-Bx** - Pushes stack, Swaps Bx and X

**F-CF** - Cancels F-button mode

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

**sin⁻¹** - Copies X to Bx, computes Arcsin(X), puts result in X

**e<sup>x</sup>** - Copies X to Bx, computes Exp(X), puts result in X

**10<sup>x</sup>** - Copies X to Bx, computes 10<sup>x</sup>, puts result in X

**K-{X}** - Copies X to Bx, puts fractional part of X into X

**K-ЗH** (SIGN) - Copies X to Bx, puts into X: 1 if X>0, 0 if X==0, and -1 if X<0
**cos⁻¹** - Copies X to Bx, computes Arccos(X), puts result in X

**K-lg** - Copies X to Bx, Log<sub>Y</sub>(X), puts result in X (note Y remains in stack!)

**◌** - Copies X to Bx, pops stack, copies Bx to T

**K-max** - Copies X to Bx, puts max(X,Y) into X, pops stack

**tg⁻¹** - Copies X to Bx, computes Arctan(X), puts result in X

**ln** - Copies X to Bx, computes natural logarithm of X, puts result in X

**ABT** - Puts calculator in AUTO mode

**√** - Copies X to Bx, computes square root of X, puts result in X

**π** - Copies X to Bx, pushes stack, puts 3.1415926... in X

**X<sup>y</sup>** - Copies X to Bx, computes X^Y, puts result in X (note Y remains in stack!)

**ПРГ** - Puts calculator in PROG mode

**1/x** - Copies X to Bx, computes 1/X, puts result in X

**x<sup>2</sup>** - Copies X to Bx, computes X*X, puts result in X

**Bx** - Pushes stack, Swaps Bx and X

**CF** - Cancels F-button mode

### A-Keys (additional functions, for this resurrect only):

**A-X<0** (LT> {text}) - sets/resets the T-register label

**A-X=0** (LZ> {text}) - sets/resets the Z-register label

**A-X≥0** (LY> {text}) - sets/resets the Y-register label

**A-X≠0** (LX> {text}) - sets/resets the X-register label

**А-M→X** [address] - Copies X into Bx, pushes stack, puts Extended Memory content to X by the address

**А-X→M** [address] - Copies X into extended Memory by the address

**A-e<sup>x</sup>** - Copies X to Bx, pushes stack, puts 2.748282... in X

**A-HOП** - in PROG mode, deletes current line

**cos** - Copies X to Bx, computes Cos(X), puts result in X

**cos⁻¹** - Copies X to Bx, computes Arccos(X), puts result in X

**lg** - Copies X to Bx, computes Log<sup>10</sup>(X), puts result in X

**◌** - Copies X to Bx, pops stack, copies Bx to T

**tg** - Copies X to Bx, computes Tan(X), puts result in X

**tg⁻¹** - Copies X to Bx, computes Arctan(X), puts result in X

**ln** - Copies X to Bx, computes natural logarithm of X, puts result in X

**ABT** - Puts calculator in AUTO mode

**√** - Copies X to Bx, computes square root of X, puts result in X

**π** - Copies X to Bx, pushes stack, puts 3.1415926... in X

**X<sup>y</sup>** - Copies X to Bx, computes X^Y, puts result in X (note Y remains in stack!)

**ПРГ** - Puts calculator in PROG mode

**1/x** - Copies X to Bx, computes 1/X, puts result in X

**x<sup>2</sup>** - Copies X to Bx, computes X*X, puts result in X

**Bx** - Pushes stack, Swaps Bx and X

**CF** - Cancels F-button mode

Empty               	Ignores an empty line
Comment             	Ignores the program line
Number              	Sends a number into stack X
|X|                 	Computes modulus X
AND                 	Computes logical AND between X and Y (as integers)
DEG                 	Set trig mode to Degrees
e                   	Puts E in stack
Enter               	Enters value into the stack
{X}                 	Computes fractional part
<-DM                	Converts DD.MMmmm into DD.dddd
<-DMS               	Converts DD.MMSSss into DD.dddd
IN->                	Converts mm into inches
<-RAD               	Converts radian into degrees
GRAD                	Set trig mode to Grads
IFNOT X<0 GOTO      	Jumps to program line with conditon
IFNOT X<Y GOTO      	Jumps to program line with conditon
IFNOT X==0 GOTO     	Jumps to program line with conditon
IFNOT X==Y GOTO     	Jumps to program line with conditon
IFNOT X>=0 GOTO     	Jumps to program line with conditon
IFNOT X>=Y GOTO     	Jumps to program line with conditon
IFNOT X!=0 GOTO     	Jumps to program line with conditon
IFNOT X!=Y GOTO     	Jumps to program line with conditon
[X]                 	Computes whole part
KM->X               	Indirect value from memory via a register
KX->M               	Puts value into memory by an address in register
LT>                 	Puts value into T Label
LX>                 	Puts value into X Label
LY>                 	Puts value into Y Label
LZ>                 	Puts value into Z Label
LOG                 	Computes logarithm X base Y (leaves Y in stack)
MAX                 	Leaves maximum between X and Y
M->X                	Gets value from memory
/-/                 	Negates value
NOP                 	Does nothing
NOT                 	Computes logical AND between X and Y (as integers)
OR                  	Computes logical OR between X and Y (as integers)
pi                  	Puts PI in stack
Bx                  	Recovers the previous value
RAD                 	Set trig mode to Radians
RAND                	Computes pseudo-random value
RETURN              	Returns from a subroutine
SEED                	Sets seed for the pseudo-random generator
SIGN                	Computes sign (-1 for negative, 1 for positive)
SQRT                	Computes square root of X
DM->                	Converts DD.dddd into DD.MMmmm
DMS->               	Converts DD.dddd into DD.MMSS
<-IN                	Converts inches into mm
RAD->               	Converts degrees into radian
X^2                 	Computes X squared
XOR                 	Computes logical XOR between X and Y (as integers)
X^Y                 	Computes X power Y (leaves Y in stack)
X->M                	Puts value into memory
