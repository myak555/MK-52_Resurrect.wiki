The test programs are taken primarily, with the required modifications, from

_Shelest A.E. "Programmable Calculators in Physics", Moscow, "Nauka", 1988, ISBN 5-02-013793-6._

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

Press **[F]**, **[ABT]**, **[B/O]**, **[S/P]**. Enter the start value, iteration step, number of iterations and the extended memory location for the result. Press **[S/P]**, **[S/P]** to tabulate.

To view the results, press **[A]**, **[PRG]** to enter [DATA Mode](https://github.com/myak555/MK-52_Resurrect/wiki/8.-DATA-MODE.-Viewing-and-Editing-Contents-of-Extended-Memory.).

For the natural logarithm, X<sub>0</sub> = 1, dX = 0.5, 9 iterations:

`M0300: 0`

`M0301: 0.40546510811`

`M0302: 0.69314718056`

`M0303: 0.91629073187`

`M0304: 1.09861228867`

`M0305: 1.25276296850`

`M0306: 1.38629436112`

`M0307: 1.50407739678`

`M0308: 1.60943791243`

### [0007_ExtendedMemory](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/0007_ExtendedMemory.MK52)

Simple program to demonstrate extended memory access with `A X->M` and `A M->X` commands.

After loading program, enter any number and press **[B/O]**, **[S/P]**.

Register Y contains log<sub>10</sub> of the given number, register X - the entered number. The extended memory can be viewed by pressing **[A]**, **[PRG]**.

### [0008_NormalDistribution](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/0008_NormalDistribution.MK52)

Computes probability of value being between A and B, assuming normal distribution. To compute Laplace function Ф(X), enter Standard deviation = 1, Mean = 0, A = -X, and B = X.

After loading program, press **[B/O]**, **[S/P]**. Enter values in stack and press **[S/P]**. To perform another computation, press **[S/P]**. 

A = 6, B = 18, Standard deviation = 3, Mean = 12. Result: P(x<A) = P(x>B) = 2.27502502076E-002, P(A≤x≤B) = 0.95449949958. The original MK-52 gives P(A≤x≤B) = 0.9544995.

A = 5, B = 10, Standard deviation = 3, Mean = 8. Result: P(x<A) = 0.15865530174, P(x>B) = 0.25249258388, P(A≤x≤B) = 0.58885211438. The original MK-52 gives P(A≤x≤B) = 0.588524.

Compute Ф(1): A = -1, B = 1, Standard deviation = 1, Mean = 0. Result: P(x<A) = P(x>B) = 0.15865530174, P(A≤x≤B) = 0.68268939653. The original MK-52 gives P(A≤x≤B) = 0.6826896.

### [0009_ExperimentProcessing](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/0009_ExperimentProcessing.MK52)

Computes Mean Expected Value and Standard Error S<sub>n</sub> of data set of n values, assuming normal distribution.

After loading program, press **[B/O]**, **[S/P]**. Enter n, press **[S/P]**. Enter values, pressing **[S/P]** after each value. Upon entering all n values, the calculator displays _Expected (Mean)_ and _Sn_.

Example: n = 10, X<sub>1-10</sub> = {2.5, 7.5, 3.0, 7.0, 4.0, 5.0, 6.0, 5.0, 4.5, 5.5}

Result: Sn = 1.51657508881, Mean = 5. The original MK-52 gave Sn = 1.516575.

### [0010_ExperimentProcessing](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/0010_ExperimentProcessing.MK52)

Modified program 0009. Computes mean and standard deviation σ "as you go". This is a convenient way for processing an on-going experiment for quality control.

After loading program, press **[B/O]**, **[S/P]**. Enter experimental values one-by-one, pressing **[S/P]** after each value. Read data from the screen.

Example: X<sub>1-10</sub> = {2.5, 7.5, 3.0, 7.0, 4.0, 5.0, 6.0, 5.0, 4.5, 5.5}

Result: σ = 1.59861050777, Mean = 5, N=10. _LibreOffice Calc_ gives σ = 1.598610508

To compute the S<sub>n</sub>, σ should be multiplied by sqrt(1-1/N): 1.59861050777 * sqrt(1-1/10) = 1.51657508881, as in the example 0009.

### [0016_Molecular_Mass](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/0016_Molecular_Mass.MK52)

Computes molecular mass of a compound.

After loading program, press **[B/O]**, **[S/P]** to zero the counter. Enter atomic number, press **[ПП]**; enter number of atoms, press **[S/P]**. The atomic mass is accumulated in Register A and displayed on screen.

Example: H<sub>2</sub>SO<sub>4</sub>.

Result: 98.077 g/Mole.

To compute the S<sub>n</sub>, σ should be multiplied by sqrt(1-1/N): 1.59861050777 * sqrt(1-1/10) = 1.51657508881, as in the example 0009.

