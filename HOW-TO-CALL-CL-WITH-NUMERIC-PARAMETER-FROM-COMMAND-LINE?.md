### # HOW TO CALL CL WITH NUMERIC PARAMETER FROM COMMAND LINE?
-The parameter is 7,0 in the program and the value need to passed is 12

-You need to pass numeric parameters as hex. Your call will look like…

Call pgm1 (X’0000012F’)

The rules with hex values is the last position must end in F. The amount of
positions between the single quotes (including the F) must be an even
amount. For instance, if your parameter was defined as 2,0 and you wanted
to pass the value of 99, the hex value will look like…
X’099F’ = 99 for the 2,0 parameter value and an extra 0 to make the amount
of positions between the quotes an even amount.