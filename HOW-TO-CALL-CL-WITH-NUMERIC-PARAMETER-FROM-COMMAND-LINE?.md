-The parameter is 7,0 in the program and the value need to passed is 12

-You need to pass numeric parameters as hex. Your call will look like…

Call pgm1 (X’0000012F’)

The rules with hex values is the last position must end in F. The amount of
positions between the single quotes (including the F) must be an even
amount. For instance, if your parameter was defined as 2,0 and you wanted
to pass the value of 99, the hex value will look like…
X’099F’ = 99 for the 2,0 parameter value and an extra 0 to make the amount
of positions between the quotes an even amount.

1.23 '456' 789 'A much longer value than any of the others'

* PARM       NBR1       TYPE(*DEC)   LEN(7 2)
* PARM       SHORTCHAR  TYPE(*CHAR)  LEN(3)
* PARM       KWD(NBR2)  TYPE(*DEC)   LEN(3)
* PARM       LONGCHAR   TYPE(*CHAR)  LEN(60)

CALL PGM(ITJPGM)
     PARM(X'0000123F' '456' X'789F' 'A much longer value than any of the others')