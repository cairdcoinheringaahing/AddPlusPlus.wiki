The primary coding mode in Add++ is vanilla mode. In vanilla mode, we use variables as our memory model.

By default, two variables are already assigned at the start of the program: `x = 0` and `y = 0`.

Commands in vanilla mode can optionally take variable arguments, which specify which variables to be used as arguments to that command.
If a value or a variable is missing, the the **active** variable is used by default. As the start of the program, the `x` value is the **active** variable. The result from each command is automatically assigned to the **active** variable after the command has been run.

## Assignment

There are three *variable commands* i.e commands that require or operate entirely on variables. They are:

- Assignment
- Activation
- Exchange

*Assignment*, as the name indicates, assigns a value to the provided variable. The syntax for assignment is

    <var>:<val>

where `<var>` is a collections of upper and lower case letters, and `<val>` is a Python parseable expression e.g. `5` or `"abc"`

---

*Activation* changes the **active** variable and uses the syntax

    `<var>

`<var>` must have already been set as a variable.

---

*Exchange* swaps the values of the two provided variables with the syntax

    <var>&<var>

Again, both `<var>` must be set before this command is used.

## Additionals

In addition to the normal commands (specified below), there are two addition special types of syntax:

- Extensions
- Executions

Executions use the syntax

    }<code>

Where `<code>` is an arbitrary single line Python statement.

**Be warned:** This uses `exec`, so make sure that any malicious code is run in a safe environment.

---

Extensions use the syntax

    ]<cmd>

Where `<cmd>` is one of the following commands. The result is always assigned to the **active** variable, and the arguments change, dependant on the arity of the `<cmd>`:

- If the arity is **0**, no argument is taken, and a single value is returned
- If the arity is **1**, the **active** variable is used
- If the arity is **n > 1**, the first **n** variables to be created are used as arguments

### Extension commands

| Command | Arity | Description |
|:-------:|:-----:|:-----------:|
|`getchar`| **0** | Get a single character from STDIN |
| `sleep` | **1** | Sleep for `x` seconds |
|`divmod` | **2** | Return `(x // y, x % y)` |

The commands can be found [here](https://github.com/cairdcoinheringaahing/AddPlusPlus/blob/master/extensions.py).

## Commands

As with the extension commands, each command has an arity, which determines how many arguments the command takes. Commands that take a single argument are *monads*, and use [prefix](https://en.wikipedia.org/wiki/Polish_notation) notation, whereas commands that take two arguments are *dyads* and use [infix](https://en.wikipedia.org/wiki/Infix_notation) notation.

### Monads

| Command | Description |
|:-------:|:-----------:|
|   `!`   | [Factorial](https://en.wikipedia.org/wiki/Factorial) |
|   `#`   | Negate |
|   `N`   | Logical NOT |
|   `O`   | Print, ending with a newline |
|   `o`   | Print, ending with no character |
|   `H`   | Print the char value, ending with a newline |
|   `h`   | Print the char value, ending with no character |
|   `d`   | Print, ending with a space |
|   `_`   | Return the input list |

### Dyads

| Command | Description |
|:-------:|:-----------:|
|   `+`   | Addition |
|   `-`   | Subtraction |
|   `*`   | Multiplication |
|   `/`   | Division |
|   `\`   | Float division |
|   `^`   | Exponentiation |
|   `%`   | Modulo |
|   `=`   | Equality |
|  `\|`   | Inequality |
|   `R`   | Random integer |
|   `@`   | Print `x`, with `y` as the ending character |

## Constructs

There are 5 different looping constructs:

- For
- Each
- While
- If
- Do-while

Each looping construct has the same syntax:

    <loop><var>,<cmd>,<cmd>,<cmd>...

Where each `,` represents a newline in a normal vanilla mode script. If you wish to nest looping constructs, use multiple `,`. For example, to convert this Python snippet to Add++, the code would be:

    y = input()
    x = 10
    for i in range(x):
        for j in range(y):
            print(1)

Which would convert to

    y:?
    x:10
    n:1
    Fx,
        Fy,,
            On

Each loop uses a different character as `<loop>` in the construct:

- For: `F`
- Each: `E`
- While: `W`
- If: `I`
- DoWhile: `D`