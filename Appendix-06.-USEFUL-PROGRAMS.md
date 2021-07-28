These programs are collected at various sources in Runet, and published, with the required modifications, [here](https://github.com/myak555/MK-52_Resurrect/tree/main/MK-52_Sample_Programs/MANUAL). No guarantees whatsoever...

### [Numerical Integration by Simpson Method](https://github.com/myak555/MK-52_Resurrect/blob/main/MK-52_Sample_Programs/MANUAL/Problem_11_SimpsonMethod.MK52)

Calculate the sum: f (x<sub>0</sub>) + 4f (x<sub>1</sub>) + 2f (x<sub>2</sub>) + 4f (x_<sub>3</sub>) + 2f (x_<sub>4</sub>) + ... + 4f (x<sub>n-1</sub> ) + f (<sub>n</sub>), then multiply it on dx / 3.

The original program:
```
00: P0 FO P2 FO P1
05: IP2 IP1 - IP0 / 2 / P3
13: IP1 P5
15: PP 60 P4
18: IP5 IP3 + P5 PP 60 4 * IP4 + P4
29: IP5 IP3 + P5 PP 60 2 * IP4 + P4
40: FL0 18
42: IP2 PP 60 / - / IP4 + P4
49: IP3 * 3 / SP BP 00
```

At address 60, write a function that takes a value from X and writes the result to X, for example:
```
60: x ^ 2 2 / / - / e ^ x B / O
```

Data entry: lower limit, **[B↑]**, upper limit, **[B↑]**, number of intervals, **[B/O]**, **[CП]**.

Registers:
L0 - cycle counter, 1 - lower limit, 2 - upper limit, 3 - number of intervals, 4 - integral, 5 - current value.

Check: for the given function f(x) = exp( -x<sub>2</sub>/2), a = 0, b = 1, n = 256: 0.85562439189.
 