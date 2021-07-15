## BRP-4 Expansion Module ROM

Most programs in BRP-4 are deprecated

[Some programs are here](https://github.com/myak555/MK-52_Resurrect/tree/main/MK-52_Sample_Programs/BRP-4)

**BRP4 Program 1** Rational nutrition for working adults.

**BRP4 Program 2** Rational nutrition for children.

**BRP4 Program 3** Rational nutrition for elderly.

**BRP4 Program 4** Daily doses for vitamins A, B1, B2, C, PP.

**BRP4 Program 5** Daily consumption of basic minerals.

**BRP4 Program 6** Daily calorie intake.

**BRP4 Program 7** Ideal man's body.

**BRP4 Program 8** Ideal woman's body.

**BRP4 Program 9** Body mass index and healthy blood pressure.

**BRP4 Program 10** Biorhythms.

**BRP4 Program 11** Physical performance index by the Harvard step test.

**BRP4 Program 12** Physical fitness index by the Cooper test.

**BRP4 Program 13** Physical performance index by the Ruthier-Dixon test.

### [BRP4 Program 14](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/BRP-4/BRP4_14_DATE.MK52) Perpetual calendar.

Computes the number of days N since Sunday, December 31<sup>st</sup>, 1899 for every date of the XX and XXI centuries.

This program has been modified from the original version. The formulas used:

D - day, M - month, Y - year

S = int[(22-M)/10]

N = int[(Y-1899-S)\*365.25] + int[(12*S+M-14)\*30.59] + 29 + D

Weekday = N mod 7 (0-Sunday, 1-Monday, etc.)

* Load the program;
* Enter date as DDMMYYYY, **[B/O]**, **[C/П]**;
* The program sets: Register X - Number of days N (also in RB), Register Y - Weekday (also in RC);
* The initial entry is in Register A;
* To repeat the computation, enter another date and press **[C/П]**.

> Example:
>
> Find the duration of the WW2 from 1 September 1939 to 2 September 1945:
>
>* Load program, enter 1091939, **[B/O]**, **[C/П]**;
>* The war started on Friday, 14488 days since 31-Dec-1899;
>* Store the date in Register 7;
>* Enter 2091945, **[C/П]**;
>* The war ended on Sunday, 16681 days since 31-Dec-1899;
>* Subtract the number stored in Register 7;
>* The war went on for 2193 days.
>

**BRP4 Program 15** General full-time employee income tax (in the USSR).

**BRP4 Program 16** Income tax for employees with four or more dependents (in the USSR).

**BRP4 Program 17** Income tax for the Great Patriotic War veterans (in the USSR).

**BRP4 Program 18** General part-time employee income tax (in the USSR).

**BRP4 Program 19**  Part-time income tax for the Great Patriotic War veterans (in the USSR).