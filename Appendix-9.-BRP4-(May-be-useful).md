## BRP-4 Expansion Module ROM

[Some programs](https://github.com/myak555/MK-52_Resurrect/tree/main/MK-52_Sample_Programs/BRP-4)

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
