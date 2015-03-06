A place for resources on how to debug as well as the tools that assist in that endeavor.

### Step 1
**Nothing on this page will be of any use to you if you don't write test cases!**

TODO: Make a page on writing test cases

### For crashes and/or "weird behavior"

Run each of your test cases in valgrind *first*. For an explanation on how to use Valgrind, what it can do for you, and what parts to pay attention to, read: [Valgrind is \*NOT\* a leak checker](valgrind ./myProgram myProgramsFirstArg myProgramsSecondArg)

GDB can also be useful. Valgrind is a fantastic first step because it tells you *why* your program crashes, and doesn't require any human input. GDB is sometimes (but not often) relevant in these cases if you need to poke around and look at the state interactively when the program dies.

### If the program never stops

This is where GDB shines. Run it with:

`gdb --ex run --args ./myProgram myFirstArg mySecondArg`

When the program appears to "infinite loop", hit control-C, then type `backtrace` to see where you are in the code. You can run other GDB commands like normal.

### For incorrect output

You probably have a logic error in your code. You'll want to:

1. Use prinstrumentation (the process of adding couts/cerrs to your code to reveal useful state)
2. Revisit the spec! I can't tell you how many times I've seen students running on bad assumptions.
3. Re-read your code. This is called debugging by inspection. If the code isn't super readable, consider refactoring and tidying up, it's a surprisingly good way to find bugs; if code looks yucky, it probably is.

Opinion: Some people like to use GDB for this as well, personally I find it clunky. (Mark Isaacson)