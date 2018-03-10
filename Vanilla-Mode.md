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
|   [`!`][A]   | Compute the factorial | 2432902008176640000 |
|   [`~`][B]   | Negate `x` | -20 |
|   [`&`][C]   | Add the ASCII letter of `x` to the output string | `` |
|   [`#`][D]   | Double `x` | 40 | 
|   [`@`][E]   | Halve `x` | 10 |
|   [`N`][F]   | Logical NOT | 0 |
|   [`P`][G]   | Print the ASCII char of `x`, or the output string | `` |
|   [`O`][H]   | Output `x` | 20 |
|   [`H`][I]   | Print the ASCII char of `x`, or the output string, without a newline | `` |
|   [`S`][J]   | Compute the square root | 4.47 |
|   [`Q`][K]   | Print the source code | N/A |
|   [`_`][L]   | Store the inputs in the second stack | N/A |
|   [`V`][M]   | Store `x` in the second stack | N/A |
|   [`}`][N]   | Swap the values of `x` and `y` | N/A |
|   [`R`][O]   | Generate a random integer between 0 and `x` | N/A |
|   [`G`][P]   | Set the accumulator to the last value on the second stack | N/A |
|   [`K`][n]   | Set the global register to `x` | N/A |
|   [`U`][o]   | Retrieve the global register | N/A |

### Explicit

Explicit commands are commands that are immediately followed by the value used by the function e.g. `+7` would add 7 to the accumulator.

Any character can follow a command, but if the character is not in the set of literals, nothing happens. The values that can follow a command are:

- Any numerical value, with an optional leading `-` and an optional `.` for floats e.g. [`-10.3`][Q]
- [`x`][R] to represent the value held by the `x` accumulator
- [`y`][S] to represent the value held by the `y` accumulator
- [`?`][T] to represent the input given to the program
- [`G`][U] to represent the value popped from the second stack
- [`g`][V] to represent the top value on the second stack (doesn't pop)

| Command | Description | Result for `x = 60` and argument is 20 |
|:------------:|:-----------:|:------------------------------:|
|   [`+`][W]   | Add the argument to `x` | 80 |
|   [`-`][X]   | Subtract the argument from `x` | 40 |
|   [`*`][Y]   | Multiply `x` by the argument | 1200 |
|   [`/`][Z]   | Divide `x` by the argument | 3 |
|   [`\`][a]   | Floor divide `x` by the argument | 3 |
|   [`^`][b]   | Raise `x` to the argument | [60^20][c] |
|   [`>`][d]   | Is `x` greater than the argument? | 1 |
|   [`<`][e]   | Is `x` less than the argument? | 0 |
|   [`%`][f]   | Modulo `x` by the argument | 0 |
|   [`=`][g]   | Return 1 if `x` equals the argument, else 0 | 0 |
|   [`R`][h]   | Generate a random integer between `x` and the argument | N/A |

### Compound

Compound statements are loops and conditions. The syntax follows the structure of

    <command symbol>,<command>,<command>etc.

For example, `W,+1,O` is a while loop that continually increases the accumulator, and outputs it. The command symbols are

- [`F`][i]: For loop; for as many iterations as `x`; resets `x` to 0 each time
- [`W`][j]: While loop; while x is not 0, repeat; doesn't reset x each time
- [`E`][k]: Foreach loop; generates a range from 0 to `x-1` and iterates over it; sets x to the value each time
- [`I`][l]: If statement; if x is not 0, execute; resets x

### Assignment

If you want to reassign the accumulator, rather than trying to make a mathematical operation to get the wanted number, you can use the assignment command, [`:`][m] such as

    x:20
    y:10

which assigns `x` to 20, and `y` to 10

[A]: https://tio.run/##S0xJKSj4X2FlZPBf8b//fwA
[B]: https://tio.run/##S0xJKSj4X2FlZPC/7r//fwA
[C]: https://tio.run/##S0xJKSj4X2FlZPBf7X/AfwA
[D]: https://tio.run/##S0xJKSj4/7/CypBLmcv/////hgYA
[E]: https://tio.run/##S0xJKSj4/7/CypDLgcv/////hgYA
[F]: https://tio.run/##S0xJKSj4X2FlZPDf77//fwA
[G]: https://tio.run/##S0xJKSj4X2FlZPA/4P9/AA
[H]: https://tio.run/##S0xJKSj4X2FlZPDf//9/AA
[I]: https://tio.run/##S0xJKSj4X2FlZPDf4/9/AA
[J]: https://tio.run/##S0xJKSj4X2FlZPA/@L//fwA
[K]: https://tio.run/##S0xJKSj4/z@QK/D/fwA
[L]: https://tio.run/##S0xJKSj4/z@eS9udy/////@GBgA
[M]: https://tio.run/##S0xJKSj4/1/b0IArjEvbncv//38A
[N]: https://tio.run/##S0xJKSj4/7/CytCAq9LKyICrlssfhP//BwA
[O]: https://tio.run/##S0xJKSj4/7/CytCAK4jL//9/AA
[P]: https://tio.run/##S0xJKSj4/9@eK4xL29CAy5/Lncv/////hgYA
[Q]: https://tio.run/##S0xJKSj4/7/CypBLS9fQQM@Yy///fwA
[R]: https://tio.run/##S0xJKSj4/7/CypBLu4LL//9/AA
[S]: https://tio.run/##S0xJKSj4/7/CypBLu5LL//9/AA
[T]: https://tio.run/##S0xJKSj4/7/CypBL257L/////4YGAA
[U]: https://tio.run/##S0xJKSj4/7/CypArnkvbHYT8////b2gAAA
[V]: https://tio.run/##S0xJKSj4/7/CypArnks7HYT8////b2gAAA
[W]: https://tio.run/##S0xJKSj4/7/CypBL29CAy/////@GBgA
[X]: https://tio.run/##S0xJKSj4/7/CypBL19CAy/////@GBgA
[Y]: https://tio.run/##S0xJKSj4/7/CypBLy9CAy/////@GBgA
[Z]: https://tio.run/##S0xJKSj4/7/CypBL39CAy/////@GBgA
[a]: https://tio.run/##S0xJKSj4/7/CypArxtCAy/////@GBgA
[b]: https://tio.run/##S0xJKSj4/7/CypArztCAy/////@GBgA
[c]: https://tio.run/##S0xJKSj4/7/CysyAK87IgMv//38A
[d]: https://tio.run/##S0xJKSj4/7/CypDLztCAy///fwA
[e]: https://tio.run/##S0xJKSj4/7/CypDLxtCAy///fwA
[f]: https://tio.run/##S0xJKSj4/7/CysyAS9XIgMv//38A
[g]: https://tio.run/##S0xJKSj4/7/CysyAy9bIgMv//38A
[h]: https://tio.run/##S0xJKSj4/7/CysyAK8jIgMv//38A
[i]: https://tio.run/##S0xJKSj4/1/byIDLTUfbXUfbUCdMx///fwA
[j]: https://tio.run/##S0xJKSj4/1/byIArXEfXUMf//38A
[k]: https://tio.run/##S0xJKSj4/1/byIDLVcf//38A
[l]: https://tio.run/##S0xJKSj4/1/bnstTx/////@GAA
[m]: https://tio.run/##S0xJKSj4/7/Cyp7L/////4YGAA
[n]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwUHLSsfJm6vCytCAy5tLBSRoZ29n////f8P/RgA
[o]: https://tio.run/##S0xJKSj4/99FJzcxM0/HQccpm0sFxLSz5/LnCuXy////v6EBAA