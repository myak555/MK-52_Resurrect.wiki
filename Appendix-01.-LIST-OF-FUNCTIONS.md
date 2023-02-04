## MK-52 implemented functions 04-Feb-2023

### Layer and Mode Keys:

**F** - calls the second keyboard layer

**K** - calls the third keyboard layer

**A** - calls the fourth keyboard layer

**FK** - calls the fifth keyboard layer

**FA** - calls the sixth keyboard layer

**↑↓** - In AUTO mode, changes between degrees, radians and grads. In PROG and FILE mode, selects the the letter keyboard layer

### Basic Keys:

**STEP→** (**ШГ→**) - Next program line

**←STEP** (**←ШГ**) - Previous program line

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

**↑↓** (DEG) - In PROG mode, sets trig mode to Degrees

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

**lg** - Copies X to Bx, computes Log<sub>10</sub>(X), puts result in X

**◌** - Copies X to Bx, pops stack, copies Bx to T

**tg** - Copies X to Bx, computes Tan(X), puts result in X

**tg⁻¹** - Copies X to Bx, computes Arctan(X), puts result in X

**ln** - Copies X to Bx, computes natural logarithm of X, puts result in X

**ABT** - Puts calculator in AUTO mode

**√** - Copies X to Bx, computes square root of X, puts result in X

**π** - Copies X to Bx, pushes stack, puts 3.1415926... in X

**x<sup>y</sup>** - Copies X to Bx, computes X^Y, puts result in X (note Y remains in stack; this is to preserve the reverse compatibility with the B3-34, MK-61 and MK-52 programs)

**ПРГ** - Puts calculator in PROG mode

**1/x** - Copies X to Bx, computes 1/X, puts result in X

**x<sup>2</sup>** - Copies X to Bx, computes X*X, puts result in X

**Bx** - Pushes stack, Swaps Bx and X

**CF** - Cancels F-button mode

### K-Keys (blue labels above the keys):

**↑↓** (RAD) - In PROG mode, RAD command (trig mode to Radian)

**KX<0** (IFNOT X<Y GOTO <line number>) - Continues execution past the line if X is less than Y

**KX=0** (IFNOT X==Y GOTO <line number>) - Continues execution past the line if X is equal to Y

**KX≥0** (IFNOT X>=Y GOTO <line number>) - Continues execution past the line if X is more or equal to Y

**KX≠0** (IFNOT X!=Y GOTO <line number>) - Continues execution past the line if X is not equal to Y

**KM→X** (**KП→X**, also **KПx** in some books) [**0** to **F** or **L0** to **L3**] - Copies X into Bx, pushes stack, puts Extended Memory content to X by address stored in the register; registers 0-3 are auto-decremented, registers 4-6 are auto-incremented

**KX→M** (**KX→П**, also **KП** in some books) [**0** to **F** or **L0** to **L3**] - Copies X into extended Memory by the address in the register; registers 0-3 are auto-decremented, registers 4-6 are auto-incremented

**KБП** - Deliberately not implemented

**KПП** - Deliberately not implemented

**[X]** - Copies X to Bx, puts whole part of X into X

**|X|** - Copies X to Bx, puts absolute value of X into X

**K-e<sup>x</sup>** - Copies X to Bx, pushes stack, puts e=2.71828... into X

**HOП** (#) - in PROG mode, toggles line comment

**{X}** - Copies X to Bx, puts fractional part of X into X

**ЗH** (SIGN) - Copies X to Bx, puts into X: 1 if X>0, 0 if X==0, and -1 if X<0

**K-lg** (LOG) - Copies X to Bx, pops stack, computes Log<sub>Y</sub>(X), puts result in X

**˄** (AND) - Copies X to Bx, converts X and Y to integers, computes Bitwise AND between X and Y, pops stack, puts result into X 

**max** - Copies X to Bx, puts max(X,Y) into X, pops stack

**←°′** (<-DM) Copies X to Bx, converts X in degrees(hours) and minutes representation into decimal degrees(hours)

**←°′″** (<-DMS)- Copies X to Bx, converts X in degrees(hours), minutes and seconds representation into decimal degrees(hours)

**˅** - Copies X to Bx, converts X and Y to integers, computes Bitwise OR between X and Y, pops stack, puts result into X 

**°′→** (DM->)- Copies X to Bx, converts X expressed in decimal degrees(hours) into degrees(hours) and minutes representation 

**°′″→** (DMS->)- Copies X to Bx, converts X expressed in decimal degrees(hours) into degrees(hours), minutes and seconds representation

**¤** (XOR) - Copies X to Bx, converts X and Y to integers, computes Bitwise XOR between X and Y, pops stack, puts result into X 

**СЧ** (RAND) - Copies X to Bx, pushes stack, puts a pseudo-random number in the range from 0.0 to 1.0 into X

**ИHB** (NOT) - Copies X to Bx, converts X into an integer, computes Bitwise NOT of X, puts result into X 

### A-Keys (additional functions, for this Resurrect only):

**↑↓** (GRAD) - In PROG mode, GRD command (trig mode to Grads)

**AX<0** (LT> {text}) - sets/resets the T-register label

**AX=0** (LZ> {text}) - sets/resets the Z-register label

**AX≥0** (LY> {text}) - sets/resets the Y-register label

**AX≠0** (LX> {text}) - sets/resets the X-register label

**АM→X** [address] - Copies X into Bx, pushes stack, puts Extended Memory content to X by the address

**АX→M** [address] - Copies X into extended Memory by the address

**A-БП** (LBR)- insert reset labels command (in PROG mode only)

**A-ПП** - in PROG mode, inserts an additional program line

**A-7** - LED ON

**A-4** - LED OFF

**A-0** - in PROG mode, allows to enter comment text

**A←°′** (<-RAD)- Copies X to Bx, converts X in degrees into radians

**A←°′″** (<-IN)- Copies X to Bx, converts X in inches into mm

**A-√** (CATH) - Copies X to Bx, puts √|X<sup>2</sup> - Y<sup>2</sup>| into X, pops stack

**A°′→** - (RAD->)Copies X to Bx, converts X in radians into degrees

**A°′″→** - (IN->) Copies X to Bx, converts X in mm into inches

**A-ПРГ** - Puts calculator in LIST mode

**A÷** (MOD) - Copies X to Bx, converts X and Y to integers, computes the reminder of their division, pops stack, puts result into X

**A×** (CARTE) - Assuming Y is an angle and X is the radius, computes Cartesian coordinates into X and Y

**A-СЧ** (SEED) - Copies X to Bx, converts X into an integer, puts result as a seed number, pops stack

**A-Cx** - Puts calculator to sleep

### FK-Keys (Press F followed by K, applicable for this Resurrect only):

**FKsin** (SINH) - Copies X to Bx, computes Sinh(X), puts result in X

**FKsin⁻¹** (ArSINH) - Copies X to Bx, computes Arsinh(X), puts result in X

**FKcos** (COSH) - Copies X to Bx, computes Cosh(X), puts result in X

**FKcos⁻¹** (ArCOSH)- Copies X to Bx, computes Arcosh(X), puts result in X

**FKtg** (TGH) - Copies X to Bx, computes Tanh(X), puts result in X

**FKtg⁻¹** (ArTGH) - Copies X to Bx, computes Artanh(X), puts result in X

**FK√** (PROB) - Copies X to Bx, computes Euler PROB(X) by Zelen-Severo approximation, puts result in X

**FKx<sup>y</sup>** (Y^X)  - Copies X to Bx, computes Y<sup>x</sup>, pops stack, puts result in X 

**FK1/x** (RPROB) - Copies X to Bx, computes PROB⁻¹(X) by iteratively solving Zelen-Severo approximation, puts result in X 

### FA-Keys (Press F followed by A, applicable for this Resurrect only):

**FA4** - Copies X to Bx, computes polynomial Ax+B, puts result in X, coefficients are taken from the corresponding main registers

**FA1** (POLY1) - Copies X to Bx, computes polynomial Ax+B, puts result in X, coefficients are taken from the corresponding main registers

**FA0** (INTER) - Assuming T=x<sub>1</sub>, Z=y<sub>1</sub>, Y=x<sub>2</sub>, X=y<sub>2</sub> 

**FA2** - Copies X to Bx, computes polynomial Ax<sup>2</sup>+Bx+C, puts result in X

**FA3** - Copies X to Bx, computes polynomial Ax<sup>3</sup>+Bx<sup>2</sup>+Cx+D, puts result in X

**FA√** - Copies X to Bx, computes Euler PROB(X,X<sub>mean</sub>,σ), puts result in X; X<sub>mean</sub> is taken from register B and σ - from A

**FA-√** (RADIUS) - Copies X to Bx, puts √(X<sup>2</sup> + Y<sup>2</sup>) into X, pops stack
