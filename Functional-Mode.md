## Defining Functions

The main feature of Add++ are its functions. A function is defined in the following structure

    D,<name of function>,<arguments>,<commands>

Functions use a stack memory system, where the results from operations are stored on top of one another. The top value on the stack is returned from the function when it's called, and stored in the `x` accumulator. You can modify the way that the function returns through the use of flags in the argument section. You can pop values from the stack (remove them) and push the result of other operands to the stack e.g. `+` pops `a`, `b` and pushes `a+b`.

### Name

The name can consist of any character except for `,` or `>`. Literally any other characters, as `,` and `>` are used as delimiters. These are all valid function names:

- [`f`][aa]
- [`function`][ab]
- [`this has spaces`][ac]
- [`numb3r5`][ad]
- [`@$c!! ch@£$`][ae]

### Arguments

In the arguments section of the function declaration, any symbols can be used, but only 5 have any affect on the function:

- [`@`][af]: The number of arguments that the function takes are decided by the number of `@`s in the argument section.
- [`*`][ag]: If this is included in the argument section, the value returned is the complete stack
- [`^`][ah]: If this is included in the argument section, the value returned is a string concatenation of the stack. All floats and integers are converted into ASCII characters, and added (see example)
- [`?`][ai]: Makes the number of arguments optional
- [`:`][di]: Implicitly output the result of the function
- [`!`][ec]: Push the arguments as list, rather than individually

### Commands

| Command | Pop | Push | Description |
|:------------:|:---:|:----:|:-----------:|
|   [`+`][aj]   | `a, b` | `a+b` | Add two numbers |
|   [`_`][ak]   | `a, b` | `a-b` | Subtract two numbers |
|   [`*`][al]   | `a, b` | `a*b` | Multiply two numbers |
|   [`/`][am]   | `a, b` | `a/b` | Divide two numbers |
|   [`^`][an]   | `a, b` | `a^b` | Raise `a` to the power `b` |
|   [`%`][ao]   | `a, b` | `a%b` | Modulo two numbers |
|   [`@`][ap]   | Nothing | Nothing | Reverse the stack |
|   [`!`][aq]   | `a` | `NOT a` | Logical NOT |
|   [`#`][ar]   | Nothing | Nothing | Sort the stack |
|   [`;`][as]   | `a` | `2*a` | Double a number |
|   [`\|`][at]   | `a` | `\|a\|` | Absolute value |
|   [`<`][au]   | `a, b` | `a<b` | Is `a` less than `b`? |
|   [`>`][av]   | `a, b` | `a>b` | Is `a` greater than `b`? |
|   [`?`][aw]   | `a` | `bool(a)` | Boolean True or False |
|   [`=`][ax]   | `a, b` | `a=b` | Does `a` equal `b`? |
|   [`c`][ay]   | Nothing | Nothing | Clears the stack |
|   [`d`][az]   | `a` | `a, a` | Duplicates the top of the stack |
|   [`D`][ba]   | `a` | `stack[a]` | Gets a value in the stack at index `a`, and push to the top |
|   [`L`][bb]   | Nothing | `len(stack)` | Pushes the length of the stack |
|   [`P`][bc]   | `a` | `is_prime(a)` | Tests whether `a` is prime |
|   [`p`][bd]   | `a` | Nothing | Removes the top value from the stack |
|   [`h`][be]   | Nothing | Nothing | Outputs the stack as a list |
|   [`H`][bf]   | Nothing | Nothing | Output the stack as a string |
|   [`&`][bg]   | `a, b` | `a && b` | Tests whether `a` and `b` are both true |
|   [`S`][bh]   | Nothing | the stack, with all duplicates removed | Pushes the stack with all duplicates removed |
|   [`s`][bi]   | Nothing | `sum(stack)` | Push the sum of the stack |
|   [`F`][bj]   | `a` | `factors(a)` | Push the factors of `a` to the stack |
|   [`f`][bk]   | `a` | `prime_factors(a)` | Push the prime factors of `a` |
|   [`A`][bl]   | Nothing | Arguments | Pushes the arguments given to the function |
|   [`N`][bm]   | Nothing | The stack, joined with newlines | Pushes a string representation of the stack, with items joined by newlines |
|   [`O`][bn]   | `a` | `ord(a)` | Pushes the char code of `a` |
|   [`C`][bo]   | `a` | `chr(a)` | Convert `a` to Unicode character |
|   [`Q`][bp]   | `a` | Nothing | If `a` is true, return (terminate the function) |
|   [`$`][bq]   | `a, b` | `b, a` | Swap the top two elements of the stack |
|   [`o`][br]   | `a, b` | `a \|\| b` | Tests whether `a` or `b` are true |
|   [`M`][bs]   | Nothing | `max(stack)` | Retrieves the maximum value on the stack |
|   [`m`][bt]   | Nothing | `min(stack)` | Retrieves the minimum value on the stack |
|   [`n`][bu]   | Nothing | The stack, joined with newlines | Clears the stack, then pushes a string representation of the stack, with items joined by newlines |
|   [`R`][dg]   | `a` | `[1, a)` | Pushes a range from 1 to `a` |
|   [`r`][dh]   | `a, b` | `[a, b)` | Pushes a range from `a` to `b` |
|   [`Bx`][bv]   | `a, b` | `a ^ b` | Pushes bitwise xor |
|   [`Ba`][bw]   | `a, b` | `a & b` | Pushes bitwise and |
|   [`Bo`][bx]   | `a, b` | `a \| b` | Pushes bitwise or |
|   [`Bf`][by]   | `a` | `~a` | Pushes bitwise not |
|   [`BB`][bz]   | `a` | `bin(a)` | Pushes the binary representation of a |
|   [`Bb`][dp]   | `a, b` | `int(a, b)` | Base conversion |
|   [`Bc`][cb]   | The stack | The columns of the stack | Pushes the columns of the stack |
|   [`B+`][cc]   | Nothing | Nothing | Reduce each element in the stack by addition |
|   [`B*`][cd]   | Nothing | Nothing | Reduce each element in the stack by multiplication |
|   [`B\`][ce]   | Nothing | Nothing | Reduce each element in the stack by division |
|   [`B_`][cf]   | Nothing | Nothing | Reduce each element in the stack by subtraction |
|   [<code>B`</code>][cg]   | Nothing | Nothing | Reduce each element in the stack by exponentiation |
|   [`B%`][ch]   | Nothing | Nothing | Reduce each element in the stack by modulus |
|   [`B/`][ci]   | Nothing | Nothing | Reduce each element in the stack by integer division |
|   [`B&`][cj]   | Nothing | Nothing | Reduce each element in the stack by bitwise and |
|   [`B\|`][ck]   | Nothing | Nothing | Reduce each element in the stack by bitwise or |
|   [`B^`][cl]   | Nothing | Nothing | Reduce each element in the stack by bitwise xor |
|   [`B=`][dj]   | Nothing | Nothing | Reduce each element in the stack by equality |
|   [`B!`][dk]   | Nothing | Nothing | Map logical not over each element in the stack |
|   [`B~`][cm]   | Nothing | Nothing | Map bitwise not over each element in the stack |
|   [`BM`][cn]   | Nothing | Nothing | Map `max` over each element in the stack |
|   [`Bm`][co]   | Nothing | Nothing | Map `min` over each element in the stack |
|   [`B]`][cp]   | Nothing | Nothing | Wrap the stack in a list |
|   [`BC`][cq]   | `a, b` | `int(concat(a), b)` | Convert a concatenated `a` to base `b` |
|   [`BR`][dl]   | `a` | `reverse(a)` | Push the reversed version of `a` |
|   [`BF`][dm]   | Nothing | Nothing | Flatten the stack |
|   [`bM`][cr]   | `a` | `max(a)` | Push the maximum value of `a` |
|   [`bm`][cs]   | `a` | `min(a)` | Push the minimum value of `a` |
|   [`b]`][ct]   | `a` | `[a]` | Wrap `a` in a list |
|   [`b+`][cu]   | `a` | `reduce(a, add)` | Reduce `a` by addition |
|   [`b_`][cv]   | `a` | `reduce(a, sub)` | Reduce `a` by subtraction |
|   [`b*`][cw]   | `a` | `reduce(a, mul)` | Reduce `a` by multiplication |
|   [`b\`][cx]   | `a` | `reduce(a, div)` | Reduce `a` by division |
|   [<code>b`</code>][cy]   | `a` | `reduce(a, exp)` | Reduce `a` by exponentiation |
|   [`b%`][cz]   | `a` | `reduce(a, mod)` | Reduce `a` by modulus |
|   [`b/`][da]   | `a` | `reduce(a, intdiv)` | Reduce `a` by integer division |
|   [`b&`][db]   | `a` | `reduce(a, and)` | Reduce `a` by and |
|   [`b\|`][dc]   | `a` | `reduce(a, or)` | Reduce `a` by or |
|   [`b^`][dd]   | `a` | `reduce(a, xor)` | Reduce `a` by xor |
|   [`b=`][dn]   | `a` | `reduce(a, eq)` | Reduce `a` by equality |
|   [`b!`][do]   | `a` | `map(a, not)` | Map logical not over `a` |
|   [`b~`][de]   | `a` | `map(a, bitflip)` | Map bitflip over `a` |
|   [`bB`][ca]   | Nothing | Nothing | Convert each element to binary |
|   [`bU`][dq]   | `a` | `*a` | Unpack `a` |
|   [`bF`][dr]   | `a` | `flatten(a)` | Flatten `a` |
|   [`E#`][ds]   | Nothing | Nothing | Sort every value |
|   [`E@`][dt]   | Nothing | Nothing | Reverse every value |
|   [`ER`][du]   | Nothing | Nothing | Generate a range for every value |
|   [`EC`][dv]   | Nothing | Nothing | Collect; raise elements of depth 1 to depth 2 |
|   [`ED`][dw]   | Nothing | Nothing | Convert each to digits |
|   [`Ed`][dx]   | Nothing | Nothing | Convert each from digits |
|   [`EP`][dy]   | Nothing | Nothing | Dequeue each element |
|   [`Ep`][dz]   | Nothing | Nothing | Pop from each element |
|   [`EL`][ea]   | Nothing | Nothing | Get the length of each element |
|   [`Es`][eb]   | Nothing | Nothing | Get the sum of each element |

## Calling functions

What are functions, without being able to call them? Functions are called using the following syntax

    $name>arg>arg>etc.

The arguments are pushed [in reverse to the stack][df], and if an argument isn't provided, `-1` is used instead. For example, lets use this function:

    D,f,@@,+

to subtract 1 from the input. Some ways of writing this could be

    $f>?>-1
    or
    $f>?

as this -1 is implicit. The returned value from the function is automatically stored in `x`.

Functions can be called with a variety of different arguments. Lets use

    D,f,@,h

as an example for the following arguments:

- Integers: [`$f>5`][ed]
- Floats: [`$f>1.5`][ee]
- Input: [`$f>?`][ef]
- Pop from the second stack: [`$f>G`][eg]
- Retrieve from second stack: [`$f>g`][eh]
- The `x` accumulator: [`$f>x`][ei]
- The `y` accumulator: [`$f>y`][ej]
- The second stack: [`$f>_`][ek]

However, if you want to call a function with the inputs as arguments, you don't need to explicitly call it, the interpreter does it for you. That means, that these two code snippets are functionally identical

    D,f,@@@,++
    $f>?>?>?
    O

and 

    D,f,@@@,++

[aa]: https://tio.run/##S0xJKSj4/99FJ03HwUFH@////4YGAA
[ab]: https://tio.run/##S0xJKSj4/99FJ600L7kkMz9Px8FBR/v/fwA
[ac]: https://tio.run/##S0xJKSj4/99FpyQjs1gBiIoLEpNTi3UcHHS0//8HAA
[ad]: https://tio.run/##S0xJKSj4/99FJ680N8m4yFTHwUFH@/9/AA
[ae]: https://tio.run/##S0xJKSj4/99Fx0ElWVFRITnD4dBiFR0HBx3t//8B
[af]: https://tio.run/##S0xJKSj4/99FJ03HwUFHm0slzc7QAIi4/P//BwA
[ag]: https://tio.run/##S0xJKSj4/99FJ03HQUvH0ECbSyXNztCAy///fwA
[ah]: https://tio.run/##S0xJKSj4/99FJ03HIU5HySM1JydfiUslzc7QwIDL//9/AA
[ai]: https://tio.run/##S0xJKSj4/99FJ03HPk4nhUslzc7QwAAZc/n//w8A
[aj]: https://tio.run/##S0xJKSj4/99FJ03HwUFHm0slzc7QAIi4/P//BwA
[ak]: https://tio.run/##S0xJKSj4/99FJ03HwUEnnkslzc7QAIi4/P//BwA
[al]: https://tio.run/##S0xJKSj4/99FJ03HwUFHi0slzc7QAIi4/P//BwA
[am]: https://tio.run/##S0xJKSj4/99FJ03HwUFHn0slzc7QAIi4/P//BwA
[an]: https://tio.run/##S0xJKSj4/99FJ03HwUEnjkslzc7QAIi4/P//BwA
[ao]: https://tio.run/##S0xJKSj4/99FJ03HwUFHlUslzc7QAIi4/P//BwA
[ap]: https://tio.run/##S0xJKSj4/99FJ03HwUEnwyGDSyXNztDAzvT/fwA
[aq]: https://tio.run/##S0xJKSj4/99FJ03HwUFHkUslzc7QwM6Uy///fwA
[ar]: https://tio.run/##S0xJKSj4/99FJ03HwUEnQzmDSyXNztDAzpTL//9/AA
[as]: https://tio.run/##S0xJKSj4/99FJ03HwUHHmkslzc7QAIi4/P//BwA
[at]: https://tio.run/##S0xJKSj4/99FJ03HwUGnhkslzc7QgMv//38A
[au]: https://tio.run/##S0xJKSj4/99FJ03HwUHHhkslzc7QwM6Uy///fwA
[av]: https://tio.run/##S0xJKSj4/99FJ03HwUHHjkslzc7QwM6Uy///fwA
[aw]: https://tio.run/##S0xJKSj4/99FJ03HwUHHnkslzc7QwM6Uy///fwA
[ax]: https://tio.run/##S0xJKSj4/99FJ03HwUHHlkslzc7QwM6Uy///fwA
[ay]: https://tio.run/##S0xJKSj4/99FJ03HwUEnIzmDSyXNztDAzvT/fwA
[az]: https://tio.run/##S0xJKSj4/99FJ03HwUEnJYNLJc3O0MDO9P9/AA
[ba]: https://tio.run/##S0xJKSj4/99FJ03HwUEnw8glg0slzc7QwM70/38A
[bb]: https://tio.run/##S0xJKSj4/99FJ03HwUHHh0slzc7QwM6Uy///fwA
[bc]: https://tio.run/##S0xJKSj4/99FJ03HwUEngEslzc7QwM6Uy///fwA
[bd]: https://tio.run/##S0xJKSj4/99FJ03HwUEnoyCDSyXNztDAzvT/fwA
[be]: https://tio.run/##S0xJKSj4/99FJ03HwUEng0slzc7QwM70/38A
[bf]: https://tio.run/##S0xJKSj4/99FJ03HwUHHg0slzc7QwM70/38A
[bg]: https://tio.run/##S0xJKSj4/99FJ03HwUFHjUslzc7QwM6Uy///fwA
[bh]: https://tio.run/##S0xJKSj4/99FJ03HwcFBJyM4g0slzc7QwM4USPz/DwA
[bi]: https://tio.run/##S0xJKSj4/99FJ03HwUGnmEslzc7QwM6Uy///fwA
[bj]: https://tio.run/##S0xJKSj4/99FJ03HQcctg0slzc7Q4P9/AA
[bk]: https://tio.run/##S0xJKSj4/99FJ03HQSctg0slzc7Q4P9/AA
[bl]: https://tio.run/##S0xJKSj4/99FJ03HQccxg0slzc7Q4P9/AA
[bm]: https://tio.run/##S0xJKSj4/99FJ03HQccvg0slzc7Q4P9/AA
[bn]: https://tio.run/##S0xJKSj4/99FJ03HQUcpUck/g0slzc7Q4P9/AA
[bo]: https://tio.run/##S0xJKSj4/99FJ03HQcc5g0slzc7Q4P9/AA
[bp]: https://tio.run/##S0xJKSj4/99FJ03HwUHHwT4wg0slzc7AztDg/38A
[bq]: https://tio.run/##S0xJKSj4/99FJ03HwcFBJ0Mlg0slzc7Q1M7QwM70/38A
[br]: https://tio.run/##S0xJKSj4/99FJ03HwUEnn0slzc7AztCAy///fwA
[bs]: https://tio.run/##S0xJKSj4/99FJ03HwUHHl0slzc7AztCAy///fwA
[bt]: https://tio.run/##S0xJKSj4/99FJ03HwUEnl0slzc7AztCAy///fwA
[bu]: https://tio.run/##S0xJKSj4/99FJ03HwUEnL4NLJc3OwM7Q4P9/AA
[bv]: https://tio.run/##S0xJKSj4/99FJ03HwUHHqYJLJc3OwM7QgMv//38A
[bw]: https://tio.run/##S0xJKSj4/99FJ03HwUHHKZFLJc3OwM7QgMv//38A
[bx]: https://tio.run/##S0xJKSj4/99FJ03HwUHHKZ9LJc3OwM7QgMv//38A
[by]: https://tio.run/##S0xJKSj4/99FJ03HwUHHKY1LJc3OwM7QgMv//38A
[bz]: https://tio.run/##S0xJKSj4/99FJ03HwUHHySmDSyXNzsDO0IDL//9/AA
[ca]: https://tio.run/##S0xJKSj4/99FJ03HwUHHKSmDSyXNzsDO0OD/fwA
[cb]: https://tio.run/##S0xJKSj4/99FJ03HwUHHKSnDKTmDSyXNzsDO0OD/fwA
[cc]: https://tio.run/##S0xJKSj4/99FJ03HwUHHKSnDSTuDSyXNzsDO0OD/fwA
[cd]: https://tio.run/##S0xJKSj4/99FJ03HwUHHKSnDSSuDSyXNzsDO0OD/fwA
[ce]: https://tio.run/##S0xJKSj4/99FJ03HQScowykmg0slzc7Q4P9/AA
[cf]: https://tio.run/##S0xJKSj4/99FJ03HQSfIKT6DSyXNztDg/38A
[cg]: https://tio.run/##S0xJKSj4/99FJ03HQSfIKSGDSyXNztDg/38A
[ch]: https://tio.run/##S0xJKSj4/99FJ03HQSfISTWDSyXNztDg/38A
[ci]: https://tio.run/##S0xJKSj4/99FJ03HQSfIST@DSyXNztDg/38A
[cj]: https://tio.run/##S0xJKSj4/99FJ03HQSfISS2DSyXNztDg/38A
[ck]: https://tio.run/##S0xJKSj4/99FJ03HQSfIqSaDSyXNztDg/38A
[cl]: https://tio.run/##S0xJKSj4/99FJ03HQSfIKc7jv0qanf3//2YA
[cm]: https://tio.run/##S0xJKSj4/99FJ03HQcepjkslzc7QgMv/P5C2/w8A
[cn]: https://tio.run/##S0xJKSj4/99FJ03HQSfIyTeDSyXNztDg/38A
[co]: https://tio.run/##S0xJKSj4/99FJ03HQSfIKTeDSyXNztDg/38A
[cp]: https://tio.run/##S0xJKSj4/99FJ03HQccpNoNLJc3O0OD/fwA
[cq]: https://tio.run/##S0xJKSj4/99FJ03HQcfJydDMwck5g0slzc7Q4P9/AA
[cr]: https://tio.run/##S0xJKSj4/99FJ03HQScoyTeDSyXNztDg/38A
[cs]: https://tio.run/##S0xJKSj4/99FJ03HQScoKTeDSyXNztDg/38A
[ct]: https://tio.run/##S0xJKSj4/99FJ03HQScoSTuDSyXNztDg/38A
[cu]: https://tio.run/##S0xJKSj4/99FJ03HQScoKT6DSyXNztDg/38A
[cv]: https://tio.run/##S0xJKSj4/99FJ03HQScoSSuDSyXNztDg/38A
[cw]: https://tio.run/##S0xJKSj4/99FJ03HQScoKSaDSyXNztDg/38A
[cx]: https://tio.run/##S0xJKSj4/99FJ03HQScoKSGDSyXNztDg/38A
[cy]: https://tio.run/##S0xJKSj4/99FJ03HQScoKSGDSyXNztDg/38A
[cz]: https://tio.run/##S0xJKSj4/99FJ03HQScoSTWDSyXNztDg/38A
[da]: https://tio.run/##S0xJKSj4/99FJ03HQScoST@DSyXNztDg/38A
[db]: https://tio.run/##S0xJKSj4/99FJ03HQScoSS2DSyXNztDg/38A
[dc]: https://tio.run/##S0xJKSj4/99FJ03HQScoqSaDSyXNztDg/38A
[dd]: https://tio.run/##S0xJKSj4/99FJ03HQScoKS6DSyXNztDg/38A
[de]: https://tio.run/##S0xJKSj4/99FJ03HQScoqS6DSyXNztDg/38A
[df]: https://tio.run/##S0xJKSj4/99FJ03HwcFBJ4NLJc3O0M7Izvj/fwA
[dg]: https://tio.run/##S0xJKSj4/99FJ03HQScog0slzc7Q4P9/AA
[dh]: https://tio.run/##S0xJKSj4/99FJ03HwUGnKINLJc3O0MDO4P9/AA
[di]: https://tio.run/##S0xJKSj4/99FJ03HwUrHgUslzc7QwM7w/38A
[dj]: https://tio.run/##S0xJKSj4/99FJ03HXkvHKTbFyfb////GIAgA
[dk]: https://tio.run/##S0xJKSj4/99FJ03HXkvHSfH////GIAgA
[dl]: https://tio.run/##S0xJKSj4/99FJ03HXkvHKTbDKej///@G/43@GwMA
[dm]: https://tio.run/##S0xJKSj4/99FJ03HXkvHKTbDye3///@G/43@GwMA
[dn]: https://tio.run/##S0xJKSj4/99FJ03HXkvHKTYjyfb///@G/43@GwMA
[do]: https://tio.run/##S0xJKSj4/99FJ03HXkvHKTYjSfH///@G/43@GwMA
[dp]: https://tio.run/##S0xJKSj4/99FJ03HQUtHydDA0EDJKen///9GAA
[dq]: https://tio.run/##S0xJKSj4/99FJ01HS0fJ0MDQQCkp9P9/AA
[dr]: https://tio.run/##S0xJKSj4/99FJ03HXkvHKTYxye3///@m/83@mwMA
[ds]: https://tio.run/##S0xJKSj4/99FJ03HXkvHKTbFVfn////m/83@mwIA
[dt]: https://tio.run/##S0xJKSj4/99FJ03HXkvHKTbF1eH////m/83@mwIA
[du]: https://tio.run/##S0xJKSj4/99FJ03HXkvHNej////m/83@mwIA
[dv]: https://tio.run/##S0xJKSj4/99FJ03HXksnMcPV@f///@b/zf6bAgA
[dw]: https://tio.run/##S0xJKSj4/99FJ03HXkvH1eX////m/83@mwIA
[dx]: https://tio.run/##S0xJKSj4/99FJ03HXkvHKTbDNeX////m/83@mwIA
[dy]: https://tio.run/##S0xJKSj4/99FJ03HXkvHKTbDNeD////m/83@mwIA
[dz]: https://tio.run/##S0xJKSj4/99FJ03HXkvHKTbDFcj7b/7f7L8pAA
[ea]: https://tio.run/##S0xJKSj4/99FJ03HXkvHKdbV5////@b/zf6bAgA
[eb]: https://tio.run/##S0xJKSj4/99FJ03HXkvHKda1@P///@b/zf6bAgA
[ec]: https://tio.run/##S0xJKSj4/99FJ03HwUFRS@f///@m/80B
[ed]: https://tio.run/##S0xJKSj4/99FJ03HQSeDSyXNzvT/fwA
[ee]: https://tio.run/##S0xJKSj4/99FJ03HQSeDSyXNzlDP9P9/AA
[ef]: https://tio.run/##S0xJKSj4/99FJ03HQSeDSyXNzv7///@mAA
[eg]: https://tio.run/##S0xJKSj4/99FJ03HQSeDK55LJc3OHUz8///fFAA
[eh]: https://tio.run/##S0xJKSj4/99FJ03HQSeDK55LJc0uHUz8///fFAA
[ei]: https://tio.run/##S0xJKSj4/99FJ03HQSeDq8LK0IBLJc2u4v9/AA
[ej]: https://tio.run/##S0xJKSj4/99FJ03HQSeDq9LK0IBLJc2u8v9/AA
[ek]: https://tio.run/##S0xJKSj4/99FJ03HXieDK55LJc0u/v///8b/TQE