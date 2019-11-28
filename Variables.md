# Variables
In Yewscript, you have 10 RAM variables to work with. You can reference these variables in code with `Vn`, `n` being a number between 0 and 9.

The value of a variable can be set directly with the Set command. The first argument of the command is the variable, and the second is what to set it to. For example `/SetV1Test//PrintV1//End/` would set V1 to "Test" and then print V1, resulting in the computer printing `Test`.

The Mod command can perform arithmetic on variables. The first argument is the variable, the second the modifier (e.g. + to add, * to multiply, - to subtract, / to divide) and the third the number (or variable) to modify by.
