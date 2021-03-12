MK-52 Resurrect is intended to be reverse-compatible with the legacy code. However, the following must be considered:

* In the original MK-52, the GOTO, GOSUB, IF and LOOP operators take two command lines, while Resurrect puts the address into the same command line. If the legacy program has, for example,

`52. GOTO (БП)`

`53. 17`

enter

`0052: GOTO 0017`

`0053: # COMMENT`

... or just leave line 53 blank. This way the lines in the original program do not require renumbering.

* In the original MK-52, entering numbers in the program takes multiple lines, while Resurrect allows one full number per command line. If the legacy program has, for example,

`52. 2`

`53. EE(ВП)`

`54. 2`

`55. 7`

enter

`0052: 2E27`

and leave lines 53-55 blank. This way the lines in the original program do not require renumbering.

* In the original MK-52, K M->X (К П->Х) and K X->П (К Х->П) operators address the _Primary_ registers, while Resurrect addresses the _Extended_ registers. This usually does not cause major program rework. If the original program uses, for example, register 2 to address Primary registers 5 to 7:

`52. K X->M 2`

`...`

`73. M->X 5`

`74. M->X 6`

`75. M->X 7`

enter:

`0052: K X->M 2`

`...`

`0073: A M->X 5`

`0074: A M->X 6`

`0075: A M->X 7`

* Calculated GOTO and GOSUB of the original MK-52 (K-GOTO and K-GOSUB) are not supported. **This is on purpose**. Calculated GOTOs are really bad!

* Some "very optimized" MK-52 programs used addresses as operators. For example,

`12. GOTO`

`13. 50`

`...`

`50. Fx²`

`51. GOTO`

`52. 13`

would jump to the calculation of square and then stop at line 13, because code "50" is also a code for "STOP". Resurrect do not support such tricks, but its memory is much larger, so none of these tricks are required.

The test programs are taken primarily, with the required modifications, from Shelest A.E. "Programmable Calculators in Physics", Moscow, "Nauka", 1988, ISBN 5-02-013793-6.

### [0001_Iteration](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/0001_Iteration.MK52)

Demonstrates solution of iterative equation

x<sub>n+1</sub> = 1.3 x<sub>n</sub> (1 - x<sub>n</sub>)

such as x<sub>0</sub> = 0.1, and |x<sub>n+1</sub> - x<sub>n</sub>| < 10<sup>-8</sup>

After loading program, press **[B/O]**, **[S/P]**, then enter the initial value 0.1 and press **[S/P]**.

The calculator displays result 0.23076920865 and absolute error 9.47758069247E-009. The original MK-52 gives 0.23076917 due to round-up error.

### [0002_Iteration](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/0002_Iteration.MK52)

Demonstrates solution of equation

37 x + 53 y = 201

such as x ∈ ℤ > 0

After loading program, press **[B/O]**, **[S/P]**, **[S/P]**.

The calculator displays Y=1, X=4.

### [0003_Factorial](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/0003_Factorial.MK52)

Demonstrates computation of factorial; factorials of x ≤ 0 are presumed 1.

After loading program, press **[B/O]**, then input any number and press **[S/P]**.

The calculator displays:

(-10)! = 1,

0! = 1,

12! = 479001600,

20! = 2432902008176640000 (the last calculation in 8-byte integers)

21! = 5.10909421717E+019

170! = 7.25741561531E+306 (the last calculation in 8-byte floating point)

171! = +Inf

### [0004_Summation](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/0004_Summation.MK52)

Demonstrates computation of sum ∑k¯², 1 ≤ k ≤ 30

After loading program, press **[B/O]**, **[S/P]**.

The calculator displays: Y=30, X=1.6121501176

The original MK-52 gave 1.6121501 due to lower precision.

### [0005_Summation](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/0005_Summation.MK52)

Demonstrates computation of sum ∑<sub>i=1..7</sub>∑<sub>j=1..8</sub>∑<sub>k=1..9</sub>[i j<sup>2</sup> Sin(k)],

After loading program, press **[B/O]**, **[S/P]**.

The calculator displays: X=4475.9543221

The original MK-52 gave 4475.9543 due to lower precision. Note that the original calculator took about 35 minutes to execute this program. ESP32 is about 175 times faster.

