# Welcome to the Add++ wiki!

Add++ is a programming language designed to represent a fashion of line-by-line, functional programming.

If an error is encountered in the program, most likely due to a lack of enough inputs, `Error encountered!` will be displayed, and it is up to you to find where the error is.

## Vanilla Mode

Add++ has two modes of programming: Vanilla and Functional. To start with, let's focus entirely on Vanilla mode.

Vanilla mode has 3 types of memory:

- Accumulator (named `x`)
- Second stack
- Output string

Most commands operate on the accumulator. Add++ also has a secondary accumulator (`y`) which can only be used to store a value. Programs can begin with `x:<number>` which assigns the accumulator to the value given, but this line must be the first in the program/

Add++ uses **prefix** notation, where the command comes before the arguments e.g. to add 3 to the accumulator, the command would be `+3`. There are 3 different forms of commands in Add++: implicit, explicit and compound.

### Implicit

Implicit commands are commands that don't have an argument following them e.g. `~`. In the table below, click the symbol to see an example of usage.

| Command | Description | Result from an input of 60 |
|:------------:|:-----------:|:---------------------------:|
|   [`>`][1]   | Double `x` | 120 | 
|   [`<`][2]   | Halve `x` | 50.0 |
|   [`!`][3]   | Compute the factorial | [60!][G] |
|   [`~`][4]   | Negate `x` | -60 |
|   [`&`][5]   | Add the ASCII letter of `x` to the output string | `<` |
|   [`N`][6]   | Logical NOT | `False` |
|   [`P`][7]   | Print the ASCII char of `x`, or the output string | `<` |
|   [`O`][8]   | Output `x` | 60 |
|   [`H`][9]   | Print the ASCII char of `x`, or the output string, without a newline | `<` |
|   [`S`][A]   | Compute the square root | 7.75 |
|   [`Q`][B]   | Print the source code | N/A |
|   [`_`][C]   | Store the inputs in the second stack | N/A |
|   [`V`][D]   | Store `x` in the second stack | N/A |
|   [`}`][E]   | Swap the values of `x` and `y` | N/A |
|   [`R`][F]   | Generate a random integer between 0 and `x` | N/A |

### Explicit

Explicit commands are commands that are immediately followed by the value used by the function e.g. `+7` would add 7 to the accumulator.

Any character can follow a command, but if the character is not in the set of literals, nothing happens. The values that can follow a command are:

- Any numerical value, with an optional leading `-` and an optional `.` for floats e.g. [`-10.3`][H]
- [`x`][I] to represent the value held by the `x` accumulator
- [`y`][J] to represent the value held by the `y` accumulator
- [`?`][K] to represent the input given to the program
- [`G`][L] to represent the value popped from the second stack

| Command | Description | Result for inputs of 60 and 20 |
|:------------:|:-----------:|:------------------------------:|
|   [`+`][M]   | Add the argument to `x` | 80 |
|   [`-`][N]   | Subtract the argument from `x` | 40 |
|   [`*`][O]   | Multiply `x` by the argument | 1200 |
|   [`/`][P]   | Divide `x` by the argument | 3 |
|   [`\`][Q]   | Floor divide `x` by the argument | 3 |
|   [`^`][R]   | Raise `x` to the argument | [60^20][Z] |
|   [`%`][S]   | Modulo `x` by the argument | 0 |
|   [`=`][T]   | Return 1 if `x` equals the argument, else 0 | `False` |
|   [`R`][U]   | Generate a random integer between `x` and the argument | N/A |

### Compound

Compound statements are loops and conditions. The syntax follows the structure of

    <command symbol>,<command>,<command>etc.

For example, `W,+1,O` is a while loop that continually increases the accumulator, and outputs it. The command symbols are

- [`F`][V]: For loop; for as many iterations as `x`; resets `x` to 0 each time
- [`W`][W]: While loop; while x is not 0, repeat; doesn't reset x each time
- [`E`][X]: Foreach loop; generates a range from 0 to `x-1` and iterates over it; sets x to the value each time
- [`I`][Y]: If statement; if x is not 0, execute; resets x

## Functional

The main feature of Add++ are its functions. A function is defined in the following structure

    D,<name of function>,<arguments>,<commands>

Functions use a stack memory system, where the results from operations are stored on top of one another. The top value on the stack is returned from the function when it's called, and stored in the `x` accumulator. You can modify the way that the function returns through the use of flags in the argument section. You can pop values from the stack (remove them) and push the result of other operands to the stack e.g. `+` pops `a`, `b` and pushes `a+b`.

### Name

The name can consist of any character except for `,`. Literally any characters, as `,` is used as the delimiter. These are all valid function names:

- [`f`][aa]
- [`function`][ab]
- [`this has spaces`][ac]
- [`numb3r5`][ad]
- [`@$c!! ch@£$`][ae]

### Arguments

In the arguments section of the function declaration, any symbols can be used, but only 3 have any affect on the function:

- [`@`][af]: The number of arguments that the function takes are decided by the number of `@`s in the argument section.
- [`*`][ag]: If this is included in the argument section, the value returned is the complete stack
- [`^`][ah]: If this is included in the argument section, the value returned is a string concatenation of the stack. All floats and integers are converted into ASCII characters, and added (see example)

### Commands

| Command | Pop | Push | Description |
|:------------:|:---:|:----:|:-----------:|
|   [`+`][ai]   | `a, b` | `a+b` | Add two numbers |
|   [`_`][aj]   | `a, b` | `a-b` | Subtract two numbers |
|   [`*`][ak]   | `a, b` | `a*b` | Multiply two numbers |
|   [`/`][al]   | `a, b` | `a/b` | Divide two numbers |
|   [`^`][am]   | `a, b` | `a^b` | Raise `a` to the power `b` |
|   [`%`][an]   | `a, b` | `a%b` | Modulo two numbers |
|   [`@`][ao]   | Nothing | Nothing | Reverse the stack |
|   [`!`][ap]   | `a` | `NOT a` | Logical NOT |
|   [`#`][aq]   | Nothing | Nothing | Sort the stack |
|   [`;`][ar]   | `a` | `2*a` | Double a number |
|   [`\|`][as]   | `a` | `\|a\|` | Absolute value |
|   [`<`][at]   | `a, b` | `a<b` | Is `a` less than `b`? |
|   [`>`][au]   | `a, b` | `a>b` | Is `a` greater than `b`? |
|   [`?`][av]   | `a` | `bool(a)` | Boolean True or False |
|   [`=`][aw]   | `a, b` | `a=b` | Does `a` equal `b`? |
|   [`c`][ax]   | Nothing | Nothing | Clears the stack |
|   [`d`][ay]   | `a` | `a, a` | Duplicates the top of the stack |
|   [`D`][az]   | `a` | `stack[a]` | Gets a value in the stack at index `a`, and push to the top |
|   [`L`][ba]   | Nothing | `len(stack)` | Pushes the length of the stack |
|   [`P`][bb]   | `a` | `is_prime(a)` | Tests whether `a` is prime |
|   [`p`][bc]   | `a` | Nothing | Removes the top value from the stack |
|   [`h`][bd]   | Nothing | Nothing | Outputs the stack as a list |
|   [`H`][be]   | Nothing | Nothing | Output the stack as a string |
|   [`&`][bf]   | `a, b` | `a && b` | Tests whether `a` and `b` are both true |
|   [`S`][bg]   | Nothing | the stack, with all duplicates removed | Pushes the stack with all duplicates removed |
|   [`s`][bh]   | Nothing | `sum(stack)` | Push the sum of the stack |
|   [`F`][bi]   | `a` | `factors(a)` | Push the factors of `a` to the stack |
|   [`f`][bj]   | `a` | `prime_factors(a)` | Push the prime factors of `a` |
|   [`A`][bl]   | Nothing | Arguments | Pushes the arguments given to the function |
|   [`N`][bm]   | Nothing | The stack, joined with newlines | Pushes a string representation of the stack, with items joined by newlines |
|   [`O`][bk]   | `a` | `ord(a)` | Pushes the char code of `a` |
|   [`C`][bp]   | `a` | `chr(a)` | Convert `a` to Unicode character |
|   [`r`][bn]   | `a` | Nothing | If `a` is true, return |

## Calling functions

What are functions, without being able to call them? Functions are called using the following syntax

    $<function name>,<argument>,<argument>etc.

The arguments are pushed [in reverse to the stack][bo], and if an argument isn't provided, `-1` is used instead. For example, lets use this function:

    D,f,@@,+

to subtract 1 from the input. Some ways of writing this could be

    $f,?,-1
    or
    $f,?

as this -1 is implicit. The returned value from the function is automatically stored in `x`.

## And that's it!

IF you have any questions, please email me at valyrio.email@gmail.com or, if you have an account on [Programming Puzzles and Code Golf][zx], with 20 or more reputation, ping me in [The Nineteenth Byte][zx] with [`@cairdcoinheringaahing`][zz].

[1]: https://tio.run/##S0xJKSj4/7/CytDAgMuOy///fwA
[2]: https://tio.run/##S0xJKSj4/7/CytDAgMuGy///fwA
[3]: https://tio.run/##S0xJKSj4/7/CytDAgEuRy///fwA
[4]: https://tio.run/##S0xJKSj4/7/CytDAgKuOy///fwA
[5]: https://tio.run/##S0xJKSj4/7/CytDAgEuNK@D/fwA
[6]: https://tio.run/##S0xJKSj4/7/CytDAgMuPy///fwA
[7]: https://tio.run/##S0xJKSj4/7/CytDAgCvg/38A
[8]: https://tio.run/##S0xJKSj4/7/CytDAgMv//38A
[9]: https://tio.run/##S0xJKSj4/7/CytDAgMvj/38A
[A]: https://tio.run/##S0xJKSj4/7/CytDAgCuYy///fwA
[B]: https://tio.run/##S0xJKSj4/z@Q6/9/AA
[C]: https://tio.run/##S0xJKSj4/7/CytDAgCueS9udy/////9ADgA
[D]: https://tio.run/##S0xJKSj4/7/CytDAgCuMS9udy///fwA
[E]: https://tio.run/##S0xJKSj4/7/CytDAgKuWS9sIRPr//w8A
[F]: https://tio.run/##S0xJKSj4/7/CysyAK4jL//9/AA
[G]: https://pastebin.com/AueSnqXv
[H]: https://tio.run/##S0xJKSj4/7/CytDAgEtf19BAz5jL//9/AA
[I]: https://tio.run/##S0xJKSj4/7/CytDAgCuugsv//38A
[J]: https://tio.run/##S0xJKSj4/7/CytDAgCuuksv//38A
[K]: https://tio.run/##S0xJKSj4/7/CytDAgEvXnsv/////hqYA
[L]: https://tio.run/##S0xJKSj4/7/CytDAgCuMS9edy///fwA
[M]: https://tio.run/##S0xJKSj4/7/CysyAS9vIgMv//38A
[N]: https://tio.run/##S0xJKSj4/7/CysyAS9fIgMv//38A
[O]: https://tio.run/##S0xJKSj4/7/CysyAS8vIgMv//38A
[P]: https://tio.run/##S0xJKSj4/7/CysyAS9/IgMv//38A
[Q]: https://tio.run/##S0xJKSj4/7/CysyAK8bIgMv//38A
[R]: https://tio.run/##S0xJKSj4/7/CysyAK87IgMv//38A
[S]: https://tio.run/##S0xJKSj4/7/CysyAS9XIgMv//38A
[T]: https://tio.run/##S0xJKSj4/7/CysyAy9bIgMv//38A
[U]: https://tio.run/##S0xJKSj4/7/CysyAK8jIgMv//38A
[V]: https://tio.run/##S0xJKSj4/7/CysiAK4zLTUfbXcdfJ@z/fwA
[W]: https://tio.run/##S0xJKSj4/7/CypArXEfbUMf//38A
[X]: https://tio.run/##S0xJKSj4/7/CysiAy1VH21DH//9/AA
[Y]: https://tio.run/##S0xJKSj4/7/CysiAy1NH21DH//9/AA
[Z]: https://tio.run/##S0xJKSj4/1/bnivOnsv/////Zgb/jQwA

[aa]: https://tio.run/##S0xJKSj4/99FJ03HwUFH@/9/AA
[ab]: https://tio.run/##S0xJKSj4/99FJ600L7kkMz9Px8FBR/v/fwA
[ac]: https://tio.run/##S0xJKSj4/99FpyQjs1ghI7FYobggMTm1WMfBQUf7/38A
[ad]: https://tio.run/##S0xJKSj4/99FJ680N8m4yFTHwUFH@/9/AA
[ae]: https://tio.run/##S0xJKSj4/99Fx0ElWVFRITnD4dBiFR0HBx3t//8B
[af]: https://tio.run/##S0xJKSj4/99FJ03HwUFHm0slTcdex57L/////2b/zQE
[ag]: https://tio.run/##S0xJKSj4/99FJ03HQUsnJSWFSyVNx57L/////4YGBgA
[ah]: https://tio.run/##S0xJKSj4/99FJ03HIU4nJSWFSyVNx57L/////4YGBgA
[ai]: https://tio.run/##S0xJKSj4/99FJ03HwUFHm0slTcdex57L/////4YG/40MAA
[aj]: https://tio.run/##S0xJKSj4/99FJ03HwUEnnkslTcdex57L/////4YG/40MAA
[ak]: https://tio.run/##S0xJKSj4/99FJ03HwUFHi0slTcdex57L/////4YG/40MAA
[al]: https://tio.run/##S0xJKSj4/99FJ03HwUFHn0slTcdex57L/////4YG/40MAA
[am]: https://tio.run/##S0xJKSj4/99FJ03HwUEnjkslTcdex57L/////4YG/40MAA
[an]: https://tio.run/##S0xJKSj4/99FJ03HwUFHlUslTcdex57L/////4YG/40MAA
[ao]: https://tio.run/##S0xJKSj4/99FJ03HwUFLx4FLJU3HXseey/////@GBv@NDAA
[ap]: https://tio.run/##S0xJKSj4/99FJ03HwUFHkUslTcdex57L/////4YG/40MAA
[aq]: https://tio.run/##S0xJKSj4/99FJ03HwUFLR5lLJU3HXseey/////9GBv8NDQA
[ar]: https://tio.run/##S0xJKSj4/99FJ03HwUHHmkslTcdex57L/////4YG/40MAA
[as]: https://tio.run/##S0xJKSj4/99FJ03HwUGnhkslTcdex57L/////4YG/3WNDAA
[at]: https://tio.run/##S0xJKSj4/99FJ03HwUHHhkslTcdex57L/////4YG/40MAA
[au]: https://tio.run/##S0xJKSj4/99FJ03HwUHHjkslTcdex57L/////4YG/40MAA
[av]: https://tio.run/##S0xJKSj4/99FJ03HwUHHnkslTcceSPn////f0OC/kQEA
[aw]: https://tio.run/##S0xJKSj4/99FJ03HwUHHlkslTcdex57L/////4YG/40MAA
[ax]: https://tio.run/##S0xJKSj4/99FJ03HwUFLJ5lLJU3HXseey/////@GBv@NDAA
[ay]: https://tio.run/##S0xJKSj4/99FJ03HwUFLJ4VLJU3HXseey/////@GBv@NDAA
[az]: https://tio.run/##S0xJKSj4/99FJ03HwUFLx8iFSyVNx17Hnsv/////hgb/jQwA
[ba]: https://tio.run/##S0xJKSj4/99FJ03HwUHHh0slTcdex57L/////4YG/40MAA
[bb]: https://tio.run/##S0xJKSj4/99FJ03HwUEngEslTcdex57L/////4YG/40MAA
[bc]: https://tio.run/##S0xJKSj4/99FJ03HwUGngEslTcdex57L/////4YG/40MAA
[bd]: https://tio.run/##S0xJKSj4/99FJ03HwUEng0slTcdex57L/////4YG/40MAA
[be]: https://tio.run/##S0xJKSj4/99FJ03HwUHHg0slTcdex57L/////4YG/40MAA
[bf]: https://tio.run/##S0xJKSj4/99FJ03HwUFHjUslTcdex57L/////4YG/40MAA
[bg]: https://tio.run/##S0xJKSj4/99FJ03HwUFLJyUjmEslTcdex57L/////4YG/40MAA
[bh]: https://tio.run/##S0xJKSj4/99FJ03HwUGnmEslTcdex57L/////4YG/40MAA
[bi]: https://tio.run/##S0xJKSj4/99FJ03HQUvHjUslTceey/////9GBgA
[bj]: https://tio.run/##S0xJKSj4/99FJ03HQUsnjUslTceey/////9GBgA
[bk]: https://tio.run/##S0xJKSj4/99FJ03HQUfJWcmfSyVNx9CAy///fwA
[bl]: https://tio.run/##S0xJKSj4/99FJ03HQUvHkUslTceey/////@GBgA
[bm]: https://tio.run/##S0xJKSj4/99FJ03HwSFOR8kjNScnX8nBz6GgoIBLJU3H0MAAiA25/P//BwA
[bn]: https://tio.run/##S0xJKSj4/99FJ03HQUexKINLJU3H4P9/AA
[bo]: https://tio.run/##S0xJKSj4/99FJ03HwUFLh0slTcdex57L/////4YG/40MAA
[bp]: https://tio.run/##S0xJKSj4/99FJ03HQceZSyVNx9DAgMv//38A

[zx]: https://codegolf.stackexchange.com/
[zy]: https://chat.stackexchange.com/rooms/240/the-nineteenth-byte
[zz]: https://codegolf.stackexchange.com/users/66833/caird-coinheringaahing