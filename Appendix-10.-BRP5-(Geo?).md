## BRP-5 Expansion Module ROM

This is presumably a geostatistical module (AKA "Geo"), but the user manual has never been published.

### [BRP5 Program 15](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/BRP-5/015_NormalCDF.MK52) Cumulative probability function (CDF) for Normal Distribution (code 1156884).

Approximation by Zelen and Severo, 1964.

Given the x, finds the CDF(x).

t = 1/(0.33267x+1)

Ф(x) ≈ (0.4361836 t – 0.1201676 t<sup>2</sup> + 0.93733 t<sup>3</sup> ) (2/π exp(x<sup>2</sup>))<sup>-0.5</sup> 

* Load the program;
* Enter x, **[B/O]**, **[C/П]**;
* Read CDF in Register X;

> Examples:
>
> Ф(0.9) ≈ 0.18406036374 (the actual from Libre Office is 0.1840601253)
>
> Ф(0) ≈ 0.50001031772 (the actual is 1/2)
>
> Ф(-0.9) ≈ 0.82580002162 (the actual from Libre Office is 0.8159398747)
>
