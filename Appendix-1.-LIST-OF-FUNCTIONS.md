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

**M→X** (**П→X**) [**0** to **F** or **L0** to **L3**] - Puts Memory or Loop Register content in Register X

**X→M** (**X→П**) [**0** to **F** or **L0** to **L3**] - Puts content of Register X into Memory or Loop Register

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

### F-Keys (yellow letters above the keys):

**X<0** (IFNOT X<0 GOTO <line number>) - Continues execution past the line if X is negative

**X=0** (IFNOT X==0 GOTO <line number>) - Continues execution past the line if X is zero

**X≥0** (IFNOT X>=0 GOTO <line number>) - Continues execution past the line if X is positive

**X≠0** (IFNOT X!=0 GOTO <line number>) - Continues execution past the line if X non-zero

**L0** (WHILE L0>0 GOTO <line number>) - Loop by register L0

**L1** (WHILE L1>0 GOTO <line number>) - Loop by register L1

**L2** (WHILE L2>0 GOTO <line number>) - Loop by register L2

**L3** (WHILE L3>0 GOTO <line number>) - Loop by register L3

**sin** - Copies X to Bx, computes Sin(X), puts result in X

**sin⁻¹** - Copies X to Bx, computes Arcsin(X), puts result in X

**e<sup>x</sup>** - Copies X to Bx, computes Exp(X), puts result in X

**10<sup>x</sup>** - Copies X to Bx, computes 10<sup>x</sup>, puts result in X

**cos** - Copies X to Bx, computes Cos(X), puts result in X

**cos⁻¹** - Copies X to Bx, computes Arccos(X), puts result in X

**lg** - Copies X to Bx, computes Log<sup>10</sup>(X), puts result in X

**◌** - Copies X to Bx, pops stack, copies Bx to T

**tg** - Copies X to Bx, computes Tan(X), puts result in X

**tg⁻¹** - Copies X to Bx, computes Arctan(X), puts result in X

**ln** - Copies X to Bx, computes natural logarithm of X, puts result in X

**◌** - Copies X to Bx, pops stack, copies Bx to T

**-** - Copies X to Bx, subtracts X from Y, pops stack, puts result in X

**+** - Copies X to Bx, adds X to Y, pops stack, puts result in X

**↔** - Copies X to Bx, swaps X and Y

**EE** (**BП**) - Exponent entry

**÷** - Copies X to Bx, subtracts X from Y, pops stack, puts result in X

**+** - Copies X to Bx, divides Y by X, pops stack, puts result in X

**×** - Copies X to Bx, multiplies X and Y, pops stack, puts result in X

**B↑** - Completes any number entry or pushes the stack

**CF** - Cancels F-button mode



Empty               	Ignores an empty line
Comment             	Ignores the program line
Number              	Sends a number into stack X
1/X                 	Computes inverse of X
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
