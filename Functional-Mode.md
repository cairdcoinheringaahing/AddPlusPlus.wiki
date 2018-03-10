## Defining Functions

The main feature of Add++ are its functions. A function is defined in the following structure

    D,<name of function>,<arguments>,<commands>

Functions use a stack memory system, where the results from operations are stored on top of one another. The top value on the stack is returned from the function when it's called, and stored in the `x` accumulator. You can modify the way that the function returns through the use of flags in the argument section. You can pop values from the stack (remove them) and push the result of other operands to the stack e.g. `+` pops `a`, `b` and pushes `a+b`.

### Name

The name can consist of any character except for `,` or `>`. Literally any other characters, as `,` and `>` are used as delimiters. These are all valid function names:

- [`f`][fname]
- [`function`][funcname]
- [`this has spaces`][spacename]
- [`numb3r5`][numname]
- [`@$c!! ch@£$`][asciiname]

### Arguments

In the arguments section of the function declaration, any symbols can be used, but only 5 have any affect on the function:

- [`@`][atflag]: The number of arguments that the function takes are decided by the number of `@`s in the argument section.
- [`*`][starflag]: If this is included in the argument section, the value returned is the complete stack
- [`^`][caretflag]: If this is included in the argument section, the value returned is a string concatenation of the stack. All floats and integers are converted into ASCII characters, and added (see example)
- [`?`][inflag]: Makes the number of arguments optional
- [`:`][outflag]: Implicitly output the result of the function
- [`!`][listflag]: Push the arguments as list, rather than individually

## Commands

### Single byte commands

|   Command   | Arity | Description |
|:-----------:|:-----:|:-----------:|
| [`!`][lnot] | **1** | Logical NOT |
| [`#`][sort] | **0** | Stack sort |
| [`$`][swap] | **0** | Swap |
| [`%`][mod]  | **2** | Remainder division |
| [`&`][land] | **2** | Logical AND |
| [`'`][doub] | **1** | Double |
| [`(`][dstk] | **0** | Decrement active stack |
| [`)`][istk] | **0** | Increment active stack |
| [`*`][mul]  | **2** | Multiplication |
| [`+`][add]  | **2** | Addition |
| [`/`][div]  | **2** | Division |
| [`<`][less] | **2** | Less than |
| [`=`][eq]   | **2** | Equal to |
| [`>`][grtr] | **2** | Greater than |
| [`?`][sign] | **1** | Sign |
| [`@`][rev]  | **0** | Stack reverse |
| [`A`][farg] | **0** | Function's arguments |
| [`B`][head] | **1** | Stack head |
| [`C`][chr]  | **1** | Convert to character |
| [`D`][iret] | **1** | Retrieve from index |
| [`E`][enum] | **1** | Enumerate |
| [`F`][fac]  | **1** | Factors |
| [`G`][ret]  | **0** | Retrieve saved |
| [`H`][jout] | **0** | Output as string |
| [`J`][join] | **0** | Join the stack together |
| [`L`][len]  | **0** | Stack length |
| [`M`][max]  | **0** | Stack maximum |
| [`N`][new]  | **0** | Join the stack by newlines |
| [`O`][ord]  | **1** | Ordinal |
| [`P`][prme] | **1** | Primality test |
| [`R`][rnge] | **1** | Range |
| [`S`][ddup] | **0** | Deduplicate the stack |
| [`V`][stre] | **1** | Store popped value |
| [`X`][prt]  | **2** | Repeat and pop arguments |
| [`[`][prev] | **0** | Push the return value of the last called function |
| [`^`][pow]  | **2** | Exponentiation |
| [`_`][sub]  | **2** | Subtraction |
| [`a`][flrg] | **0** | Function's arguments as a list |
| [`c`][clr]  | **0** | Clear the stack |
| [`d`][dup]  | **0** | Duplicate the stack |
| [`e`][in]   | **2** | Is `x` in `y`? |
| [`f`][pfac] | **1** | Prime factors |
| [`h`][sprt] | **0** | Print the stack |
| [`i`][int]  | **1** | Convert to integer |
| [`j`][pjon] | **1** | Join the stack |
| [`m`][min]  | **0** | Stack minimum |
| [`n`][njon] | **0** | Join by newlines |
| [`o`][lor]  | **2** | Logical OR |
| [`p`][pop]  | **1** | Pop |
| [`q`][set]  | **1** | Convert to set |
| [`r`][drng] | **2** | Dyadic range `[x..y]` |
| [`s`][sum]  | **0** | Stack sum |
| [`t`][splt] | **2** | Split on `y` |
| [`v`][evl]  | **1** | Evaluate |
| [`x`][krpt] | **2** | Repeat without popping `x` |
| [`y`][frpt] | **2** | Flat repeat with popping |
| [`\|`][abs] | **1** | Absolute value |

### `B` commands

|    Command    | Arity | Description |
|:-------------:|:-----:|:-----------:|
| [`B!`][bnot]  | **0** | Map logical NOT |
| [`B#`][bsort] | **0** | Map sort |
| [`B%`][bmod]  | **0** | Reduce each by modulus |
| [`B&`][band]  | **0** | Reduce each by bitwise AND |
| [`B'`][bdbl]  | **0** | Map double |
| [`B(`][bpsp]  | **0** | Pop from previous stack |
| [`B)`][bnsp]  | **0** | Pop from next stack |
| [`B*`][bprod] | **0** | Product of each |
| [`B+`][bsum]  | **0** | Sum of each |
| [`B/`][bdiv]  | **0** | Reduce each by division |
| [`B=`][beq]   | **0** | Are each all equal? |
| [`B@`][brev]  | **0** | Reverse each |
| [`BA`][babs]  | **0** | Absolute value of each |
| [`BB`][bbin]  | **1** | Convert to binary |
| [`BC`][bcllt] | **0** | Collect elements at level 0 to level 1 |
| [`BD`][bdgts] | **0** | Convert each to digits |
| [`BE`][bin]   | **0** | `i` in last element, for each element |
| [`BF`][flttn] | **0** | Flatten |
| [`BJ`][bjoin] | **0** | Concatenate each |
| [`BK`][bgreg] | **0** | Push the global register |
| [`BL`][blen]  | **0** | Length of each |
| [`BM`][bmax]  | **0** | Max of each |
| [`BP`][bdeq]  | **0** | Dequeue each |
| [`BQ`][bddup] | **0** | Deduplicate each |
| [`BR`][brng]  | **0** | Range of each |
| [`BS`][bpair] | **0** | Overlapping pairs |
| [`BV`][bexec] | **1** | Execute |
| [`BW`][bfeq]  | **1** | Filter elements that aren't in `x` |
| [`BX`][brand] | **1** | Random choice |
| [`BY`][barnd] | **0** | Random choice from each |
| [`BZ`][bzro]  | **0** | Remove falsey elements |
| [`B]`][bwrap] | **0** | Wrap the stack in an array |
| [`B[`][bewrp] | **0** | Wrap each |
| [`B^`][bxor]  | **0** | Reduce each by xor |
| [`B_`][bsub]  | **0** | Reduce each by subtraction |
| [<code>B`</code>][bpow] | **0** | Reduce each by exponentiation |
| [`Ba`][btand] | **2** | Bitwise AND |
| [`Bb`][base]  | **2** | Convert to base |
| [`Bc`][zip]   | **0** | Zip the stack |
| [`Bd`][bfdiv] | **0** | Reduce each by division |
| [`Be`][bpin]  | **1** | Popping contains |
| [`Bf`][bbnot] | **1** | `-x-1` |
| [`Bi`][bint]  | **0** | Convert each to int |
| [`Bj`][bprme] | **0** | Map is prime |
| [`Bk`][bsreg] | **1** | Assign the global register to `x` |
| [`Bm`][bmin]  | **0** | Min of each |
| [`Bn`][bneg]  | **0** | Map negate |
| [`Bo`][bitor] | **2** | Bitwise OR |
| [`Bp`][bpop]  | **0** | Pop from each |
| [`Bs`][bmsum] | **0** | Sum of each |
| [`Bv`][undgt] | **0** | Undigits of each |
| [`Bw`][bfcon] | **1** | Filter elements that are in `x` |
| [`Bx`][xor]   | **2** | Bitwise XOR |
| [`B\|`][bor]  | **0** | Reduce each by bitwise OR |
| [`B~`][bbitn] | **0** | Reduce each by bitwise NOT |

### `b` commands

|    Command    | Arity | Description |
|:-------------:|:-----:|:-----------:|
| [`b!`][bfnot] | **1** | Map logical NOT over `x` |
| [`b%`][bfmod] | **1** | Reduce `x` by modulus |
| [`b&`][bfand] | **1** | Reduce `x` by bitwise AND |
| [`b'`][bfdbl] | **1** | Double each element of `x` |
| [`b(`][bpstk] | **1** | Push `x` to the previous stack |
| [`b)`][bnstk] | **1** | Push `x` to the next stack |
| [`b*`][bfprd] | **1** | Product of `x` |
| [`b+`][bfsum] | **1** | Sum of `x` |
| [`b/`][bxdiv] | **1** | Reduce `x` by division |
| [`b=`][bxeq]  | **1** | All elements of `x` are equal |
| [`bB`][bbinp] | **0** | Convert each to binary and right bad with `0` |
| [`bF`][bfltn] | **1** | Flatten `x` |
| [`bL`][bflen] | **1** | Length of `x` |
| [`bM`][bfmax] | **1** | Max of `x` |
| [`bR`][bfrev] | **1** | Reverse `x` |
| [`bU`][unpck] | **1** | Unpack `x` |
| [`bV`][sexec] | **1** | Run `x` as Add++ code |
| [`b]`][bfwrp] | **1** | Wrap `x` |
| [`b^`][bfxor] | **1** | Reduce `x` by bitwise XOR |
| [`b_`][bfsub] | **1** | Reduce `x` by subtraction |
| [<code>b`</code>][bfpow] | **1** | Reduce `x` by exponentiation |
| [`bd`][bftdv] | **1** | Reduce `x` by floor division |
| [`bi`][iden]  | **1** | Return `x` |
| [`bm`][bfmin] | **1** | Min of `x` |
| [`b\|`][bfor] | **1** | Reduce `x` by bitwise OR |
| [`b~`][bfbf]  | **1** | Map bitwise NOT over `x` |

### Strings

Finally, the [`"`][str] character will toggle string mode. Strings must be on one line, and do not have to be closed if they end the function code. Any character except `"` can be in a string.

## Quicks

Quicks are commands which consume the next command and use that function over the stack in various different ways.

| Quick | Description | Result of `'`/`+` and `[1 3 5 0 2 4]` |
|:-----:|:-----------:|:-------------------------------:|
| [`€`][qeach] | `€`ach. Iterate the function over the stack  | `€' [2 6 10 0 4 8]`
| [`§`][qsort] | `§`ort. Sort the stack by the given function | `§' [0 1 2 3 4 5]`
| [`«`][qmax]  | Max. Push the value that results in the maximum result of the function | `«' [5]`
| [`»`][qmin]  | Min. Push the value that results in the minimum result of the function | `»' [0]`
| [`Þ`][qft]   | Filterkeep. Keep values which return True from the function | `Þ' [1 3 5 2 4]`
| [`þ`][qff]   | Filterdiscard. Remove values which return True from the function | `þ' [0]`
| [`¦`][qred]  | Reduce. Reduce a dyadic function over the stack | `¦+ [15]`
| [`¬`][qacc]  | Accumulate. Cumulatively reduce a dyadic function over the stack | `¬+ [1 4 9 9 11 15]`
| [`£`][qstar] | Star `£`ach. Iterate a function, unpacking the arguments. Requires lists/strings |
| [`ª`][qall]  | `ª`ll. Return whether all results are truthy from iterating the function | `ª' [0]`
| [`º`][qany]  | Any. Return whether any result is truthy from iterating the function | `º' [1]`
| [`↑`][qtake] | Takewhile. Keep values until a falsey result is returned | `↑' [1 3 5]`
| [`↓`][qdrop] | Dropwhile. Drop values until a falsey result is returned | `↓' [0 2 4]`
| [`¢`][qgroup]| Group. Group stack values by their results of the function | `¢' [[0], [1], [2], [3], [4], [5]]`
| [`Ñ`][qneigh]| `Ñ`eighbours. Apply function over overlapping pairs | `Ñ+ [4 8 5 2 6]`

Quicks can only take a single command after them (including `Bb` commands), but can also take the name of another function, so

[<pre><code>D,main,?*:,€{square}
D,square,@,2^</code></pre>][qfunc]

works to generate `n` square numbers.

## Calling functions

What are functions, without being able to call them? Functions are called using the following syntax

    $name>arg>arg>etc.

The arguments are pushed [in reverse to the stack][argpush], and if an argument isn't provided, `-1` is used instead. For example, lets use this function:

    D,f,@@,+

to subtract 1 from the input. Some ways of writing this could be

    $f>?>-1
    or
    $f>?

as this -1 is implicit. The returned value from the function is automatically stored in `x`.

Functions can be called with a variety of different arguments. Lets use

    D,f,@,h

as an example for the following arguments:

- Integers: [`$f>5`][intarg]
- Floats: [`$f>1.5`][floatarg]
- Input: [`$f>?`][inarg]
- Pop from the second stack: [`$f>G`][poparg]
- Retrieve from second stack: [`$f>g`][retarg]
- The `x` accumulator: [`$f>x`][xarg]
- The `y` accumulator: [`$f>y`][yarg]
- The second stack: [`$f>_`][stkarg]

However, if you want to call a function with the inputs as arguments, you don't need to explicitly call it, the interpreter does it for you. That means, that these two code snippets are functionally identical

    D,f,@@@,++
    $f>?>?>?
    O

and 

    D,f,@@@,++

## Lambdas

Lambdas are defined in a similar way to normal functions, but in a 'golfier' form. The above example (`D,f,@@@,++`) as a lambda function would become

    L,++

A regex that would accept lambda syntax would be something along the lines of `^L[*\^?:!]*,.*$`. The flags for the function come directly after the `L` and before the `,` such as [`L:,"Hello, World!"`][lambdahw] to output `Hello, World!`. The commands in lambda codes are the exact same as the commands in normal function declarations.

## Calling functions inside other functions

Functions can now call other functions! There are two ways to call an auxiliary function:

If calling a function, or a lambda, you use the syntax `{aux}`, which pop the required number of arguments for functions, and pass the stack if calling a lambda. I have created two (rather complicated) programs, which are functionally equivalent. The first program is the naive way of completing the task, not using `{func}` syntax. It weighs in at a hefty 119 bytes (don't worry if you don't understand it):

    D,m,@@@*,+$A
    D,a,@,bU$_$V@p@B]B+G*
    D,o,@@,$bUpppp$b]9$@*BF@/
    D,f,@,d1%d@$_*10*i
    $m>?>?>?
    V
    $a>x
    $o>G>x
    $f>x
    *9.7
    $f>x
    O

[Try it online!][long-example] or see the [explanation][long-explanation]

Whereas the equivalent program using `{func}` syntax and implicit lambda calling syntax `]` totals up to a mere 77 bytes:

    D,m,@@@:,+$A{a}b]9$@*BF@/1]9.7*1]i
    D,a,@@@@,$_$VB]B+G*
    L,d1%d@$_*10*
    $m>?>?>?

[Try it online!][short-example] or see the [explanation][short-explanation]

<!--- Start the TIO builtin links --->

[fname]:     https://tio.run/##S0xJKSj4/99FJ03HQcfQQJtLJc3O0IDL//9/AA
[funcname]:  https://tio.run/##S0xJKSj4/99FJ600L7kkMz9Px0HH0ECbSwXGtzM04PL//x8A
[spacename]: https://tio.run/##S0xJKSj4/99FpyQjs1ghI7FYobggMTm1WMdBx9BAm0sFTdjO0IDL//9/AA
[numname]:   https://tio.run/##S0xJKSj4/99FJ680N8m4yFTHQcfQQJtLBcq1MzTg8v//HwA
[asciiname]: https://tio.run/##S0xJKSj4/99Fx0ElWVFRITnD4dBiFR0HHUMDbS4VZDE7QwMu////AQ

[atflag]:    https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFBx4dLBcS2MzSAIC7///8B
[starflag]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFBS6eYSwXEsTM0gCAu////AQ
[caretflag]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwcEhTkcpMSlZiUsFJGBnaGBgZ25kZ2zC5f//PwA
[inflag]:    https://tio.run/##S0xJKSj4/99FJzcxM0/HXieDSwXEsjM0MLAzN7IzNoHyTf7/BwA
[outflag]:   https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFKR12bSwXEsTMyACIo29AAiP7/BwA
[listflag]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwUFRJ4NLBcS2MzIAIijb0ACI/v8HAA

[lnot]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwUpHkUsFxLQzgNKG//8DAA
[sort]: https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKR5lLBcS2M7AzsTO0M7Yz@v8fAA
[swap]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwUHLSidDhUsFxLMzsDP5/x8A
[mod]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFKR5VLBcS2M7cz@f8fAA
[land]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFKR41LBcS2M7cz@f8fAA
[doub]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwUpHnUsFxLQz//8fAA
[dstk]: http://example.com/
[istk]: http://example.com/
[mul]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFKR4tLBcS2M7cz/v8fAA
[add]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFKR5tLBcS2M7cz/v8fAA
[div]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFKR59LBcS2M7cz/v8fAA
[less]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFKx4ZLBcS2M7cz/v8fAA
[eq]:   https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFKx5ZLBcS2M7cz/v8fAA
[grtr]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFKx45LBcS2M7cz/v8fAA
[sign]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwUrHnksFxLQz//8fAA
[rev]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFBy0onw4FLBcS1M7czsTP@/x8A
[farg]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFBy0onw5FLBcS1M7czsTP@/x8A
[head]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFBy0rHyIlLBcS1M7czsTP@/x8A
[chr]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwUrHmUsFxLQzNDD4/x8A
[iret]: https://tio.run/##S0xJKSj4/99FJzcxM0/H3krHyIVLBcS2M7QzsjO2M7Ez/f8fAA
[enum]: https://tio.run/##S0xJKSj4/99FJzcxM0/HXtFKx1VBQSEp1CmWSwUkZGdoZ2RnbGdiZ/r/PwA
[fac]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HQctKx41LBcS2MzL5/x8A
[ret]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HQctKJ8zdnUsFxLMzMvn/HwA
[jout]: https://tio.run/##S0xJKSj4/99FJzcxM0/HQUvHzYNLBcS2MzL5/x8A
[join]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwUrHzYtLBcS2MzL5/x8A
[len]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwUrHzYdLBcS2MzL5/x8A
[max]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwUrHzZdLBcS2MzL5/x8A
[new]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwUrHzY9LBcS2MzL5/x8A
[ord]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HSkcpRcmfSwXE@f8fAA
[prme]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwUongEsFxLQzh9IW//8DAA
[rnge]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwUoniEsFxLQz//8fAA
[ddup]: https://tio.run/##S0xJKSj4/99FJzcxM0/H3konmEsFxLQztzO1M7MzApKm//8DAA
[stre]: https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKJyMsw51LBcS1M7cztTOzMwKSpv//AwA
[prt]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFKJ4JLBcS2M7cz/f8fAA
[prev]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFKpzqxtKI2WpvLRQfIAIroaHOpgCTtzO1M//8HAA
[pow]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFKJ45LBcS2M7cz/f8fAA
[sub]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFKJ55LBcS2M7cz/f8fAA
[flrg]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwUHLSieRSwXEsTO3M/3/HwA
[clr]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwUHLSicjmUsFxLMztzP9/x8A
[dup]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwUHLSicjhUsFxLMztzP9/x8A
[in]:   https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFKUcc0lUsFxLMztzP9/x8A
[pfac]: https://tio.run/##S0xJKSj4/99FJzcxM0/HQctKJ41LBcS2MzQw@P8fAA
[sprt]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwcFBy0ong0sFxLMzsTO2s/j/HwA
[int]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HQctKJyWTSwXEsTPRM/7/HwA
[pjon]: https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKRylRKYtLBcS1M7QzsjO2M7Ez/f8fAA
[min]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HSsdQwUjBWMFEwVTBTCFDIZdLBST@//9/Xd3SkjQA
[njon]: https://tio.run/##S0xJKSj4/99FJzcxM0/HSsdQwUjBWMFEwVTBTCFDIY9LBST@//9/Xd3SkjQA
[lor]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwUHLSiefSwXEsTOwM/3/HwA
[pop]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwUHLSiejgEsFxLMzsDP9/x8A
[set]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKUSejkEsFxLMzBEIjO6P//wE
[drng]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwUHLSqeISwXEsTO1M/z/HwA
[sum]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwUHLSqeYSwXEsTO1M/z/HwA
[splt]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwUHLSkelhEsFxLNLSkxOTElMTUyzS/z/HwA
[evl]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HQctKR0ldKcUhK6UspYxLBSRoZ2jw/z8A
[krpt]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwUHLSqeCSwXEsTO1MzT4/x8A
[frpt]: https://tio.run/##S0xJKSj4/99FJzcxM0/HwUHLSqeSSwXEsTO1MzT4/x8A
[abs]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HQctKJ6WGSwXEsdM1NPj/HwA

[bnot]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFYwVTBQMFIwUTBSZFLBST@//9/Xd3SkjQA
[bsort]: https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKpzqxtKI2KVTBSZnLRQfI1gGKGSoYKRgrmCiYKpgpGB9apMqlAlL@//9/Xd3SkjQA
[bmod]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKpzqxtKI2KVTBSZXLRQfI1gGKGSoYKRgrmCiYKpgpGB9apMqlAlL@//9/Xd3SkjQA
[band]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKpzqxtKI2KVTBSY3LRQfI1gGKGSoYKRgrmCiYKpgpGB9apMqlAlL@//9/Xd3SkjQA
[bdbl]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKx1DBSMFYwUTBVMHMSZ1LBST@/z8A
[bpsp]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKx0mDSwXEsTO0M7IztjOxM/3/HwA
[bnsp]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKx0mTSwXEsTO0M7IztjOxM/3/HwA
[bprod]: https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKpzqxtKI2KVTBSYvLRQfI1gGKGSoYKRgrmCiYKpgpGB9apMqlAlL@//9/Xd3SkjQA
[bsum]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKpzqxtKI2KVTBSZvLRQfI1gGKGSoYKRgrmCiYKpgpGB9apMqlAlL@//9/Xd3SkjQA
[bdiv]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKpzqxtKI2KVTBSZ/LRQfI1gGKGSoYKRgrmCiYKpgpGB9apMqlAlL@//9/Xd3SkjQA
[beq]:   https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKpzqxtKI2KVTByZbLRQfI1gGKGSoYKRgrmCiYKpgpGB9apMqlAlL@//9/Xd3SkjQA
[brev]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKpzqxtKI2KVTByYHLRQfI1gGKGSoYKRgrmCiYKpgpGB9apMqlAlL@//9/Xd3SkjQA
[babs]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKJ8PJkUsFxLPTNbLTNbQzsDO0M/r/HwA
[bbin]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HwUrHyYlLBcS2MzQ1@f8fAA
[bcllt]: https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKpzqxtKI2KdTJmctFB8jUAQoZKhg5xSoYK5gomCqYcamAlP7/DwA
[bdgts]: https://tio.run/##S0xJKSj4/99FJzcxM0/HQctKx8mFSwXEsTM0Mjb5/x8A
[bin]:   https://tio.run/##S0xJKSj4/99FJzcxM0/HQctKx8klQ8FQwVjBVMHcQcHJVeFR05pMLhWQtJ2hkbHJ////dXVLS9IA
[flttn]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMHJjctFB8gGiRkqGCkYK5gomCqYKRgfWqTKpQJS/f//f13d0pI0AA
[bjoin]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMHJi8tFB8gGiRkqGCkYK5gomCqYKRgfWqTKpQJS/f//f13d0pI0AA
[bgreg]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0olbByZvLRQfI0rHSMTRQSHHK5lIBKfj/HwA
[blen]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMHJh8tFB8gGiRkqGCkYK5gomCqYKRgfWqTKpQJS/f//f13d0pI0AA
[bmax]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMHJl8tFB8gGiRkqGCkYK5gomCqYKRgfWqTKpQJS/f//f13d0pI0AA
[bdeq]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMEpgMtFB8gGiRkqGCkYK5gomCqYKRgfWqTKpQJS/f//f13d0pI0AA
[bddup]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMEpkMtFB8gGiRkqGCkYK0BI40OLVLlUQKr///@vq1takgYA
[brng]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMFUIcMpiEsFJPz/PwA
[bpair]: https://tio.run/##S0xJKSj4/99FJzcxM0/HSsdQwUjBWMFEwVQhwymYSwUk@v8/AA
[bexec]: https://tio.run/##S0xJKSj4/99FJzcxM09HR6mgKDOvREPdIzUnJ19HITy/KCdFUV1TyUPBKYxLBaTm/38A
[bfeq]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HSsdQwUjBWMFEwVTBTMHoUdMaVYUMBcOkWAWncC4VkJL////r6paWpAHJ1KKi/CIA
[brand]: https://tio.run/##S0xJKSj4/99FJzcxM0/HSsdQwUjBWMFEwVTBTCHDKVbBKYJLBST1//9/Xd3SkjQA
[barnd]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMEpkstFB8gGiRkqGCkYK5gomCqYKRgfWqTKpQJS/f//f13d0pI0AA
[bzro]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HSsdQwUjBWMFEwVTBTMHoUdMaVQWnKC4VkOT///91dUtL0gA
[bwrap]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMFUwUwhQ8EplksFJPP//39d3dKSNAA
[bewrp]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMFUwUwhQ8EpmksFJPP//39d3dKSNAA
[bxor]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMEpjstFB8gGiRkqGCkYK5gomCqYKRgfWqTKpQJS/f//f13d0pI0AA
[bsub]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMEpnstFB8gGiRkqGCkYK5gomCqYKRgfWqTKpQJS/f//f13d0pI0AA
[bpow]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMEpgctFB8gGiRkqGCkYK5gomCqYKRgfWqTKpQJS/f//f13d0pI0AA
[btand]: https://tio.run/##S0xJKSj4/99FJzcxM0/HSsdQwUjBKZFLBcT9//@/rm5pSRoA
[base]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HSsfQTEHJIE1JwSmJSwUk9P//f13d0pI0AA
[zip]:   https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMEpmctFB8gGiRkqGCkYK5gomCqYKRgfWqTKpQJS/f//f13d0pI0AA
[bfdiv]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMEphctFB8gGiZkpmCqYKBgrGCkYKhgfWqTKpQJS/f//f13d0pI0AA
[bpin]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HSsdQwUjBWMFEwVTBTMEpNkPBMCnWKClWW8EplUsFpOT///@6uqUlaQA
[bbnot]: https://tio.run/##S0xJKSj4/99FJzcxM0/HSsfIKY1LBcT@//@/rm5pSRoA
[bint]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMFUwUzB6FHTGv0MBadMLhWQ9P///3V1S0vSAA
[bprme]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMFUwUzBKYtLBST@//9/Xd3SkjQA
[bsreg]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHyVshQ6E6sbSiVsHJm8tFB8jS0dIxNFBwyuZSASn6//@/rm5pSRoA
[bmin]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMEpl8tFB8gGiZkpmCqYKBgrGCkYKhgfWqTKpQJS/f//f13d0pI0AA
[bneg]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMFUwUwhQ8Epj0sFJPP//39d3dKSNAA
[bitor]: https://tio.run/##S0xJKSj4/99FJzcxM0/HSsfQQMHIQMEpn0sFJPD//39d3dKSNAA
[bpop]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMGpgMtFB8gGiZkpmCqYKBgrGCkYKhgfWqTKpQJS/f//f13d0pI0AA
[bmsum]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMGpmMtFB8gGiZkpmCqYKBgrGCkYKhgfWqTKpQJS/f//f13d0pI0AA
[undgt]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFYwVTBQMFIwUTB@NAiVQWnMi4VkOT///91dUtL0gA
[bfcon]: https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKJ9lQwUjBWMFEwVTBLFEhQ8GpnEsFJGlnaGf6//9/Xd3SkjQA
[xor]:   https://tio.run/##S0xJKSj4/99FJzcxM0/HSsfQQMHIQMGpgksFJPD//39d3dKSNAA
[bor]:   https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVMGphstFB8gGiZkpmCqYKBgrGCkYKhgfWqTKpQJS/f//f13d0pI0AA
[bbitn]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMFUwUwhQ8GpjksFJPP//39d3dKSNAA

[bfnot]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHQMFQwUjBWMEpNiVDIUnx////urqlJWkA
[bfmod]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHQMFQwUjBWMEpNiVDIUn1////urqlJWkA
[bfand]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHQMFQwUjBWMEpNiVDIUnt////urqlJWkA
[bfdbl]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHQMFQwUjBWMEpNiVDIUn9////urqlJWkA
[bpstk]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHQMFQwUjBWCFDIUlDQVPBSeP///@6uqUlaQA
[bnstk]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHQMFQwUjBWCFDIUlTQUPBSfP///@6uqUlaQA
[bfprd]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMEpNiVDIUnr////urqlJWkA
[bfsum]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMEpNiVDIUn7////urqlJWkA
[bxdiv]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMHBKTYlQyFJ/////7q6pSVpAA
[bxeq]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMEpNiVDIcn2////urqlJWkA
[bbinp]: https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKJ8lJwSk20cEpmUsFJGZnaGdkZ2xn8v//f13d0pI0AA
[bfltn]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMHIKdZYwcTJ2Sk2RSHJ7f///7q6pSVpAA
[bflen]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMEpNiVDIcnn////urqlJWkA
[bfmax]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMEpNiVDIcn3////urqlJWkA
[bfrev]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMEpNiVDISno////urqlJWkA
[unpck]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMEpNiVDISn0////urqlJWkA
[sexec]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0pHyVDBSMFYwaRYKSns////urqlJWkA
[bfwrp]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIIUMhKfb///@6uqUlaQA
[bfxor]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMEpNiVDISnu////urqlJWkA
[bfsub]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMEpNiVDISn@////urqlJWkA
[bfpow]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMHBKTYlQyEp4f///7q6pSVpAA
[bftdv]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMHBKTYlQyEp5f///7q6pSVpAA
[iden]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMHBKTYlQyEp8////7q6pSVpAA
[bfmin]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMHBKTYlQyEp9////7q6pSVpAA
[bfor]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMHBKTYlQyGp5v///7q6pSVpAA
[bfbf]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFIwVjBRMHBKTYlQyGp7v///7q6pSVpAA

[str]:   https://tio.run/##S0xJKSj4/99FJzcxM09Hy0pHKTEpWUlBKSU1DUimZ2RyqYBk/v//r6tbWpIGAA

[qfunc]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HXstK51HTmuriwtLEotRaLhcdCEvHQccojksFpMbO0M7IztjOxM70/38A
[qeach]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFYwVTBQMFIwUThUdMadS4VkMz///91dUtL0gA
[qsort]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFYwVTBQMFIwUTh0HJ1LhWQxP///3V1S0vSAA
[qmax]:   https://tio.run/##S0xJKSj4/99FJzcxM0/HSsdQwVjBVMFAwUjBROHQanUuFZD4////dXVLS9IA
[qmin]:   https://tio.run/##S0xJKSj4/99FJzcxM0/HSsdQwVjBVMFAwUjBROHQbnUuFZD4////dXVLS9IA
[qft]:    https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFYwVTBQMFIwUTh8Dx1LhWQxP///3V1S0vSAA
[qff]:    https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFYwVTBQMFIwUTh8D51LhWQxP///3V1S0vSAA
[qred]:   https://tio.run/##S0xJKSj4/99FJzcxM0/HSsdQwVjBVMFAwUjBROHQMm0uFZD4////dXVLS9IA
[qacc]:   https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFYwVTBQMFIwUTh0BptLhWQxP///3V1S0vSAA
[qstar]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0qnOrG0ojYpVOHQYi0uFx0gByRoqGCkYKxgomCqYKZgfGiRKpcKSPn///91dUtL0gA
[qall]:   https://tio.run/##S0xJKSj4/99FJzcxM0/HSsdQwVjBVMFAwUjBROHQKnUuFZD4////dXVLS9IA
[qany]:   https://tio.run/##S0xJKSj4/99FJzcxM0/HSsdQwVjBVMFAwUjBROHQLnUuFZD4////dXVLS9IA
[qtake]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFYwVTBQMFIwUThUdtEdS4VkMz///91dUtL0gA
[qdrop]:  https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFYwVTBQMFIwUThUdtkdS4VkMz///91dUtL0gA
[qgroup]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFYwVTBQMFIwUTB@NAiVS4VkMz///91dUtL0gA
[qneigh]: https://tio.run/##S0xJKSj4/99FJzcxM09Hy0rHUMFYwVTBQMFIwUTh8MR4LhWQxP///3V1S0vSAA

[argpush]:  https://tio.run/##S0xJKSj4/99FJzcxM0/HXstKJ0NBm0sFxLMztDOyM7YzsTP9//@/rm5pSRoA
[intarg]:   https://tio.run/##S0xJKSj4/99FJ03HQSeDSyXNzvT///@6uqUlaQA
[floatarg]: https://tio.run/##S0xJKSj4/99FJ03HQSeDSyXNzlDP9P///7q6pSVpAA
[inarg]:    https://tio.run/##S0xJKSj4/99FJ03HQSeDSyXNzv7////RhjoKRjoKxjoKJjoKprH/dXVLS9IA
[poparg]:   https://tio.run/##S0xJKSj4/99FJ03HQSeDS9vQgCuMSyXNzv3///@6uqUlaQA
[retarg]:   https://tio.run/##S0xJKSj4/99FJ03HwUEng0vb0IArjEslzS7dLv3///@6uqUlaQA
[xarg]:     https://tio.run/##S0xJKSj4/99FJ03HwUEng0vb0IBLJc2u4v///7q6pSVpAA
[yarg]:     https://tio.run/##S0xJKSj4/99FJ03HwUEng6vSytCASyXNrvL///@6uqUlaQA
[stkarg]:   https://tio.run/##S0xJKSj4/99FJ03HXieDq8LK0IDLTSdMR9uQSyXNLv7///@6uqUlaQA
[lambdahw]: https://tio.run/##S0xJKSj4/9/HSkfJIzUnJ19HITy/KCdFUen///@6uqUlaQA

<!--- Start the TIO example links --->

[long-example]: https://tio.run/##JUoxCsMwENvvHdflcjR2O5Qs7tWEZuyUbCHYmECHEI/5/fVCJZCEpFRKrao9bywixA2@oOfEwnnEBSepEufYDGTtbhfGPFYD5rlDofiW1pbV/sVfiuBC3tEXcAvPkzABpnAA7mE4bTWh7vr4p4@qeqc3p3f3Aw "Add++ – Try It Online"
[long-explanation]: https://tio.run/##lZXfb9owEMefk7/iHpgqdYg5FLTRaCzrulZ7mDp1aveA0GSI21oNJnJsCn99drYDDflRGO0L@PO9833vbNM4TtM8v@wuKBfdKIpOu14Il2yeUMmAgpIbGvM5PGgxV3wp4MSAJ6CeqALJlJYiwy8MmFAcFZmi82ffwxjf13SRJhhDPuoFrmbnAJOAQJ/AGZn63ntkfutFCJWPYYYG6BjghaZVYjIkEBjgKwK/dPZk8@/ShAUApVwI3tq9Fqikm/NdpBLoX3apXnejfQ8WS1HxAKHCAkWfWYZMwjMFywcQejFjMmt3oJoTdze7Q/hOpOhc2FBpuZC3PTH/ZwZG8q@1d6YknauwkQyOC2ixe4PRFWvFpuVfA@J7kfV8hV7siyYu6rCuSE07l2njQFQSHJWjSXExRckf2VBvoZnWJa2D2q@lKCTXpyj5qRPF02QDsw1kaF0cWombsqVWeNj2xyyunjSETo4fJLCx2xuKy/Bfw2cEtQFM8eP6BANY0USzLNwXHBgqt8tZax8QsS4hNNqe71HYzMDIJItsAXKpqNobg0nBuD2VW9JADSx0cYXUVUKVYiKsmeGY1qEb7Kr7YPrKVzxmVUt7/aHt/wMXNDl8z1iseQbOX@N5sQmj04TP9y2w61BAwTtTm7kOMDRNIKXSXQyOIseEIiUyMl2@rbmOKNlm3aKtd5Ej3@oO6dm9k@qJCkhYzAIuc1z8IRR7ZPK1rGLR75gHa/zF/CH2jSbJ9g174cq9HVykWuEtnpVfkTV8rl/A915xEVqdZBluye/gczBee7vo9nWwwav619JMdBwWv4OHfHyN6q3YHPpmMVARG43bmvHX79gBKandwDi9IcL6BWXVQ/901PvoVUzFn5oEJd3gU@9AVkO0Ze0PiH9jkt5ohY7neR6QvE/yM/IP
[short-example]: https://tio.run/##FcqxDkAwEADQvd9xluuFHoMwcJqGxWxrpNLFILGLbz@Rt76U832rBrpIRHqyMD3pPWIHgn6WimNXtsjxNIHSX4Rgh81Hbxc0K2UussCO7NDANYw/VWWntdPGfQ "Add++ – Try It Online"
[short-explanation]: https://tio.run/##jdRRj5pAEAfwZ/gU83ANSUvsophWN2mtZ@/S5Jo017R9IOaywt65CawEFu8uzX12OoOgiHoWfZH8docd/qOIojQty5kriid3gpdrcbjMpDASBBhpMhGpEO4LHRq10uCgc2wL0dcnkaQxquyhSKQ2@RjwCjwG@O0zGLC5bV0g/PkoUg7dq4YDsgjvKlkssF5owCylhrxeV0uP2G9SYi1P7Tff3fCYbU3n03fVvsnhAgj6bV6taP2wreu3uPR7ERuVxs@weIYcC0e8XopPY9@41q5bTiySRSTAO96ecV2z1x/iOSIUsyKNVYhL@f5ToYCaeW/QXVFLsPcihlRkhrcd@7/tWMtOqNO3K9OVhFlTu8F3rbfCj1k07TYdmOoUrNtJjzUwQGDP3EQoTfEb78cvU530kXMwHsLAqjBpYXJQxsnhXlF7MpljkTPpbKL5SjBQDc@kd1gH8guSH0W@3BXie6Q9DH9xdl7Ir1LwQegIQhHHm5Hila9iZS3miP5kp@pW4UM2akqP@CkFIzrFBOEvnR155UGtNsd95UVunF@x6RWFMhbGSM0PRorVioreyrXM8m7MAn970veUW7VW0WEUmwmgXlxWbdrOF99Fxxr1PnTDhbca4X/snduk79ODKATftJEPMmsP2RbYF5S8T5/ps91rE8ZHZZb0hwVKUx7LsvRY2WflgP0D