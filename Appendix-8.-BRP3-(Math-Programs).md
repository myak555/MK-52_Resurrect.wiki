## BRP-3 Expansion Module ROM

[All programs and the original Russian manual](https://github.com/myak555/MK-52_Resurrect/tree/main/MK-52_Sample_Programs/BRP-3)

### [BRP3 Program 1](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/BRP-3/BRP3_01_Square_Equation.MK52) Quadratic Equation (code 1000035).
Solves ax<sup>2</sup> + bx + c = 0 for Real or Complex roots.
* Put **a** into R7, **b** into R8, **c** into R9;
* **[B/O]**, **[C/П]**;
* Read Discriminant in X (it is also stored in R4);
* If positive, R5 and R6 contain two Real roots; 
* If negative, R5 contains Real part and R6 ±Imaginary.

Examples:

x<sup>2</sup> + x - 6 = 0, gives D=6.25, X<sub>1</sub> = 2, X<sub>2</sub> = -3

2x<sup>2</sup> - 3x + 5 = 0, gives D=-1.9375, X<sub>1,2</sub> = 0.75 ± 1.391941j

### [BRP3 Program 2](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/BRP-3/BRP3_02_Cubic_Equation.MK52) Numeric solution of Cubic Equation (code 1007084).
Solves x<sup>3</sup> + px<sup>2</sup> + qx + t = 0 for 3 Real or 1 Real and 2 Complex roots.
* Put **p** into R7, **q** into R8, **t** into R9, numeric accuracy **ε** into R6;
* **[B/O]**, **[C/П]**;
* Read Register X;
* If 1, R1 contains one real root, and two Complex roots are R2 ± j*R3; 
* If 0, R1, R2, R3 contain 3 Real roots.

Examples:

x<sup>3</sup> - x<sup>2</sup> + 4x - 4 = 0, ε=10<sup>-11</sup>, gives Display=1, X<sub>1</sub> = 1, X<sub>2,3</sub> = 0 ± 2j

x<sup>3</sup> + 2x<sup>2</sup> - x - 2 = 0, ε=10<sup>-11</sup>, gives Display=0, X<sub>1</sub> = 1, X<sub>2</sub> = -2, X<sub>3</sub> = -1

### [BRP3 Program 3](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/BRP-3/BRP3_03_Determinant3x3.MK52) Finds determinant of 3x3 matrix (code 1023835).
Finds determinant of A<sub>i,j</sub>, i=1..3, j=1..3 matrix
* Put **a<sub>1,1</sub>** into R7, **a<sub>1,2</sub>** into R8, **a<sub>1,3</sub>** into R9;
* Put **a<sub>2,1</sub>** into R4, **a<sub>2,2</sub>** into R5, **a<sub>2,3</sub>** into R6;
* Put **a<sub>3,1</sub>** into R1, **a<sub>3,2</sub>** into R2, **a<sub>3,3</sub>** into R3;
* **[B/O]**, **[C/П]**;
* Read the result in Register X (also stored in RA).

Example:
```
    1  4  -1
det 5  0   3 = 140
    6  9  -7
```

### [BRP3 Program 4](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/BRP-3/BRP3_04_Determinant4x4.MK52) Finds determinant of 4x4 matrix (code 1030884).
Finds determinant of A<sub>i,j</sub>, i=1..4, j=1..4 matrix
* Put **a<sub>1,1</sub>** into R7, **a<sub>1,2</sub>** into R8, **a<sub>1,3</sub>** into R9;
* Put **a<sub>2,1</sub>** into R4, **a<sub>2,2</sub>** into R5, **a<sub>2,3</sub>** into R6;
* Put **a<sub>3,1</sub>** into R1, **a<sub>3,2</sub>** into R2, **a<sub>3,3</sub>** into R3;
* Put **a<sub>4,1</sub>** into R0, **a<sub>4,2</sub>** into RA, **a<sub>3,3</sub>** into RB;
* **[B/O]**, **[C/П]**;
* Put **a<sub>1,4</sub>** into Register X, **[C/П]**;
* Put **a<sub>2,4</sub>** into Register X, **[C/П]**;
* Put **a<sub>3,4</sub>** into Register X, **[C/П]**;
* Put **a<sub>4,4</sub>** into Register X, **[C/П]**;
* Read the result in Register X.

Example:
```
    2  1  2  5
det 3  2  3  4 = 204
    1  5  6  7
    2  8  3  4
```

### [BRP3 Program 5](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/BRP-3/BRP3_05_LinearSystem2x2.MK52) Finds determinant and roots of 2x2 matrix (code 1047635).
Finds determinant and roots of A<sub>i,j</sub> * X<sub>i</sub> = Y<sub>j</sub>, i=1,2; j=1,2
* Put **a<sub>1,1</sub>** into R7, **a<sub>1,2</sub>** into R8, **Y<sub>1</sub>** into R9;
* Put **a<sub>2,1</sub>** into R4, **a<sub>2,2</sub>** into R5, **Y<sub>2</sub>** into R6;
* **[B/O]**, **[C/П]**;
* Read determinant in Register 3
* If determinant is non-zero, X<sub>1</sub> and X<sub>2</sub> are in Registers 1 and 2 

Example:
```
   5c - 8d = -7 
   2c + 6d = 9
   Determinant = 46
   c = 0.65217391304, d = 1.282606869565
```
