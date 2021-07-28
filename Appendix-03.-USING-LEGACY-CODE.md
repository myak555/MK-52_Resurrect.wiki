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

would jump to the calculation of square and then stop at line 13, because code "50" is also a code for "STOP". Resurrect do not support such tricks, but its memory is much larger, so none of these tricks are required. Just rewrite as:

`0012: GOTO 0050`

`0013: STOP`

`...`

`0050: Fx²`

`0051: GOTO 0013`

`0052: # COMMENT`
