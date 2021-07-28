## BRP-2 Expansion Module ROM

[Some programs and the original Russian manual](https://github.com/myak555/MK-52_Resurrect/tree/main/MK-52_Sample_Programs/BRP-2)

* Krossovsky Geoid with e=0.0818 is used;
* Angles are entered as DD.MMmmm, where DD is degrees, MM - whole minutes, mmm - decimal places of minutes;
* West longitudes and South latitudes are negative;
* Distances in nautical miles (1 n.m. = 1852 meters ≈ 6076 feet ≈ 1.151 statute mile);
* Angle mode should be kept in "DEG".

### [BRP2 Program 2.2](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/BRP-2/BRP2_22_Loxodrome1.MK52) Loxodrome Coordinates (codes 2196028 and 2201698).
Given the initial latitude, longitude, course azimuth and range, finds the final coordinates.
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
> Find the end coordinates for the initial 45°10.3'N, 150°02.5'E, course 90°, distance 100 nm:
>
>    - Gives 45°10.3'N, 152°24.3'E (spherical)
>
> Find the end coordinates for the initial 30°10.3'N, 150°03.7'W, course 215°19.3', distance 2896.4 nm:
>
>    - Gives 9°13.0'S, 179°03.8'W (spherical) and 9°13.0'S, 178°53.0'W (geoid)
>

### [BRP2 Program 2.3](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/BRP-2/BRP2_23_Loxodrome2.MK52) Loxodrome Course (codes 3221263 and 3233898).
Given the initial and destination lat/long, funds loxodrome course and range.
* Load the program, **[B/O]**, **[C/П]**;
* The program prompts for the initial data;
* Enter initial latitude, **[B↑]**;
* Enter initial longitude, **[B↑]**;
* Enter destination latitude, **[B↑]**;
* Enter destination longitude, **[C/П]**;
* Read the spherical course and range in Registers T and Z;
* If geoid values are needed, press **[C/П]** again;
* Read the new geoid course and range in Registers T and Z;
* To repeat the computation, press **[B/O]**, **[C/П]**; note that the target latitude and longitude values are already in X and Y, so only enter the new destination for the next computation.

> Examples:
>
> From the initial 85°00'N, 150°00'E, set course to 85°00'N, 140°09.5'W:
>
>    - Gives 90° (due East), 360 miles (spherical)
>
> From the initial 27°52.3'N, 60°19.3'W, set course to 45°10.7'N, 31°09.5'W:
>
>    - Gives 53°20', 1738.9 miles (spherical) and 53°27', 1743.7 miles (geoid)
>

