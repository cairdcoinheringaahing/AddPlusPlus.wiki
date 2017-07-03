# Basics

Add++ is a functional, register based language that, somehow, is Turing complete. Despite its range of commands, it is remarkably difficult to code in. String manipulation is close to impossible as Add++ has no idea what strings are. As a single register is impossible to confirm Turing Completeness, Add++ also has functions that use a stack memory system. In addition to this, the three commands `V`, `G` and `_` can store things in the memory stack, which is only used for storage. Things in the memory stack cannot be manipulated.

Due to the fact that some commands are duplicated in Functional and Vanilla mode, we will use those terms to describe those modes. *Vanilla* is regular, outside of function coding and *Functional* is the code that happens inside a function.

Add++ uses *prefix* notation, the less common cousin of postfix notation. Essentially, all this means is that each builtin function has its argument after each. Each builtin has 1 implicit argument which doesn't need to be referred to in the code, the main register. However we can still give a function the accumulator as an argument.

Let's check out a fairly basic program. Imagine a problem where you have take a number as input, add the input divided by 2 and then exponent by itself. As this is based in maths, Add++ is quite able to handle this. This is the full program:

    x:?
    V
    /2
    +G
    ^x
    O

Let's also introduce a new website, [Try it online!](https://tio.run/#addpp), an online interpreter hosted by [Dennis Mitchell](https://github.com/DennisMitchell). This allows us to check our programs without having to download this repository. So now, [Try that online!](https://tio.run/##S0xJKSj4/1/bniuMS9@IS9udK66Cy/////9GAA)

But what good is just showing you a program without telling you how it works? This is just a basic overview however, see the Vanilla Commands page for the full list. For this example, let's assume an input of 2 and we will refer to the accumulator/register as `x`.

    x:?  assign the input (2) to x; x = 2
    V    saVe x in the memory stack; x = 2
    /2   divide x by 2; x = 1.0
    +G   Get the value from memory (2) and add it to x; x = 3.0
    ^x   exponent x by x; x = 27.0
    O    Output x as a number

We can refer to the value in the register in the program by using `x` as an argument. This isn't always helpful but can work out. The same goes for `?` to retrieve the next input given.

Now you know how the basic Add++ commands work, go forth and do systems coding with it! (Or read the rest of the tutorial, it's up to you)