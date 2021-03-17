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

### [0006_Tabulation](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/0006_Tabulation.MK52)

Demonstrates tabulation of a user-provided function, with the results recorded into the extended memory

After loading program, press **[GOTO]**, **[0]**, **[2]**, **[0]**, **[0]**, **[F]**, **[PRG]** and enter/edit the user-provided function. In the example, the function is a simple logarithm, Ln. The function must take the argument from X and place the result back to X. The function ends with `RETURN` statement (**[B/0]** key).

Press **[F]**, **[ABT]**, **[B/O]**, **[S/P]**. Enter the start value, iteration step, number of iterations and the extended memory location for the result. Press **[S/P]**.

After the program completion

The calculator displays: X=4475.9543221

The original MK-52 gave 4475.9543 due to lower precision. Note that the original calculator took about 35 minutes to execute this program. ESP32 is about 175 times faster.

