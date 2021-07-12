## BRP-2 Expansion Module ROM

[Some programs and the original Russian manual](https://github.com/myak555/MK-52_Resurrect/tree/main/MK-52_Sample_Programs/BRP-2)

### [BRP2 Program 2.2](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/BRP-2/BRP2_22_Loxodrome1.MK52) Loxodrome Coordinates (codes 2196028 and 2201698).
Given the initial latitude, longitude, course azimuth and range, finds the final coordinates. Krossovsky Geoid with e=0.0818 is used. Angles are entered as DD.MMmmm, where DD is degrees, MM - whole minutes, mmm - decimal places of minutes
* Load the program, **[B/O]**, **[C/П]**;
* The program prompts for the initial data;
* Enter initial latitude, **[B↑]**;
* Enter initial longitude, **[B↑]**;
* Enter course azimuth, **[B↑]**;
* Enter range in nautical miles, **[C/П]**;
* Read the new spherical latitude and longitude values in Registers X and Y;
* If geoid values are needed, press **[C/П]** again;
* Read the new geoid latitude and longitude values in Registers X and Y;
* To repeat the computation, press **[B/O]**, **[C/П]**; note that the previous latitude and longitude values are already in X and Y, so only enter azimuth and range for the next computation.

> Examples:
>
> Find the end coordinates for the initial 45°10.3'N 150°02.5'E, course 90°, distance 100 nm:
>
>    - Gives 45°10.3'N 152°24.3'E (spherical)
>
> Find the end coordinates for the initial 30°10.3'N -150°03.7'W, course 215°19.3', distance 2896.4 nm:
>
>    - Gives 9°13.0'S 179°03.8'W (spherical) and 9°13.0'S 178°53.0'W (geoid)
>


