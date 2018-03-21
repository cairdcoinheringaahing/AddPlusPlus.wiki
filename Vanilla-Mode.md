Vanilla mode has 3 types of memory:

- 2 Accumulators (named `x` and `y`)
- Second stack
- Output string

Most commands operate on the accumulators. Add++ also has a secondary accumulator (`y`) which can only be used to store a value.

Add++ uses **prefix** notation (except for the assignment command), where the command comes before the arguments e.g. to add 3 to the accumulator, the command would be `+3`. There are 3 different forms of commands in Add++: implicit, explicit and compound.

### Implicit

Implicit commands are commands that don't have an argument following them e.g. `~`. In the table below, click the symbol to see an example of usage.

| Command | Description | Result for `x = 20` |
|:------------:|:-----------:|:---------------------------:|
|   [`!`][aa]   | Compute the factorial | 2432902008176640000 |
|   [`~`][ab]   | Negate `x` | -20 |
|   [`&`][ac]   | Add the ASCII letter of `x` to the output string | `` |
|   [`#`][ad]   | Double `x` | 40 | 
|   [`@`][ae]   | Halve `x` | 10 |
|   [`N`][af]   | Logical NOT | 0 |
|   [`P`][ag]   | Print the ASCII char of `x`, or the output string | `` |
|   [`O`][ah]   | Output `x` | 20 |
|   [`H`][ai]   | Print the ASCII char of `x`, or the output string, without a newline | `` |
|   [`S`][aj]   | Compute the square root | 4.47 |
|   [`Q`][ak]   | Print the source code. Removed in v1.6 and later | N/A |
|   [`_`][al]   | Store the inputs in the second stack | N/A |
|   [`V`][am]   | Store `x` in the second stack | N/A |
|   [`}`][an]   | Swap the values of `x` and `y` | N/A |
|   [`R`][ao]   | Generate a random integer between 0 and `x` | N/A |
|   [`G`][ap]   | Set the accumulator to the last value on the second stack | N/A |
|   [`K`][aq]   | Set the global register to `x` | N/A |
|   [`U`][ar]   | Retrieve the global register | N/A |

### Explicit

Explicit commands are commands that are immediately followed by the value used by the function e.g. `+7` would add 7 to the accumulator.

Any character can follow a command, but if the character is not in the set of literals, nothing happens. The values that can follow a command are:

- Any numerical value, with an optional leading `-` and an optional `.` for floats e.g. [`-10.3`][as]
- [`x`][at] to represent the value held by the `x` accumulator
- [`y`][au] to represent the value held by the `y` accumulator
- [`?`][av] to represent the input given to the program
- [`G`][aw] to represent the value popped from the second stack
- [`g`][ax] to represent the top value on the second stack (doesn't pop)

| Command | Description | Result for `x = 60` and argument is 20 |
|:------------:|:-----------:|:------------------------------:|
|   [`+`][ay]   | Add the argument to `x` | 80 |
|   [`-`][az]   | Subtract the argument from `x` | 40 |
|   [`*`][ba]   | Multiply `x` by the argument | 1200 |
|   [`/`][bb]   | Divide `x` by the argument | 3 |
|   [`\`][bc]   | Floor divide `x` by the argument | 3 |
|   [`^`][bd]   | Raise `x` to the argument | [60^20][bd] |
|   [`>`][be]   | Is `x` greater than the argument? | 1 |
|   [`<`][bf]   | Is `x` less than the argument? | 0 |
|   [`%`][bg]   | Modulo `x` by the argument | 0 |
|   [`=`][bh]   | Return 1 if `x` equals the argument, else 0 | 0 |
|   [`R`][bi]   | Generate a random integer between `x` and the argument | N/A |

### Compound

Compound statements are loops and conditions. The syntax follows the structure of

    <command symbol>,<command>,<command>etc.

For example, `W,+1,O` is a while loop that continually increases the accumulator, and outputs it. The command symbols are

- [`F`][bj]: For loop; for as many iterations as `x`; resets `x` to 0 each time
- [`W`][bk]: While loop; while x is not 0, repeat; doesn't reset x each time
- [`E`][bl]: Foreach loop; generates a range from 0 to `x-1` and iterates over it; sets x to the value each time
- [`I`][bm]: If statement; if x is not 0, execute; resets x

### Assignment

If you want to reassign the accumulator, rather than trying to make a mathematical operation to get the wanted number, you can use the assignment command, [`:`][bn] such as

    x:20
    y:10

which assigns `x` to 20, and `y` to 10

[aa]: https://tio.run/##S0xJKSj4X2FlZPBf8b//fwA
[ab]: https://tio.run/##S0xJKSj4X2FlZPC/7r//fwA
[ac]: https://tio.run/##S0xJKSj4X2FlZPBf7X/AfwA
[ad]: https://tio.run/##S0xJKSj4/7/CypBLmcv/////hgYA
[ae]: https://tio.run/##S0xJKSj4/7/CypDLgcv/////hgYA
[af]: https://tio.run/##S0xJKSj4X2FlZPDf77//fwA
[ag]: https://tio.run/##S0xJKSj4X2FlZPA/4P9/AA
[ah]: https://tio.run/##S0xJKSj4X2FlZPDf//9/AA
[ai]: https://tio.run/##S0xJKSj4X2FlZPDf4/9/AA
[aj]: https://tio.run/##S0xJKSj4X2FlZPA/@L//fwA
[ak]: https://tio.run/##S0xJKSj4/z@QK/D//3/5BSWZ@XnF/3V1y1KLioFMW0M9UwA
[al]: https://tio.run/##S0xJKSj4/z@eS9udy/////@GBgA
[am]: https://tio.run/##S0xJKSj4/1/b0IArjEvbncv//38A
[an]: https://tio.run/##S0xJKSj4/7/CytCAq9LKyICrlssfhP//BwA
[ao]: https://tio.run/##S0xJKSj4/7/CytCAK4jL//9/AA
[ap]: https://tio.run/##S0xJKSj4/9@eK4xL29CAy5/Lncv/////hgYA
[aq]: https://tio.run/##S0xJKSj4/99FJzcxM0/HSsfJm0sFxOSqsDI04IJy/v8HAA
[ar]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwUrHKZtLBcS2MzTgCuXy//8fAA
[as]: https://tio.run/##S0xJKSj4/7/CytCAS0vX0EDPmMv//38A
[at]: https://tio.run/##S0xJKSj4/7/CytCAS6uCy///fwA
[au]: https://tio.run/##S0xJKSj4/7/CytCAq9LKlEurksv//38A
[av]: https://tio.run/##S0xJKSj4/7/CytCAS8uey/////@GBgA
[aw]: https://tio.run/##S0xJKSj4/7/CytCAK4xL253L//9/AA
[ax]: https://tio.run/##S0xJKSj4/7/CytCAK4xLOx2E/P//BwA
[ay]: https://tio.run/##S0xJKSj4/7/CysyAS9vIgMv//38A
[az]: https://tio.run/##S0xJKSj4/7/CysyAS9fIgMv//38A

[ba]: https://tio.run/##S0xJKSj4/7/CysyAS8vIgMv//38A
[bb]: https://tio.run/##S0xJKSj4/7/CysyAS9/IgMv//38A
[bc]: https://tio.run/##S0xJKSj4/7/CysyAK8bIgMv//38A
[bd]: https://tio.run/##S0xJKSj4/7/CysyAK87IgMv//38A
[be]: https://tio.run/##S0xJKSj4/7/CysyAy87IgMv//38A
[bf]: https://tio.run/##S0xJKSj4/7/CysyAy8bIgMv//38A
[bg]: https://tio.run/##S0xJKSj4/7/CysyAS9XIgMv//38A
[bh]: https://tio.run/##S0xJKSj4/7/CysyAy9bIgMv//38A
[bi]: https://tio.run/##S0xJKSj4/7/CysyAK8jIgMv//38A
[bj]: https://tio.run/##S0xJKSj4/7/CysiAy03H//9/AA
[bk]: https://tio.run/##S0xJKSj4/7/CypArXEfbUMf//38A
[bl]: https://tio.run/##S0xJKSj4/7/CytCAy1XH//9/AA
[bm]: https://tio.run/##S0xJKSj4/7/Cyp7LU0fbkMv/////BgA
[bn]: https://tio.run/##S0xJKSj4/99FJ7@0RMfBwUonj6vCysiAq9LK0IBLBShoV2FX@f8/AA