This page shall serve as a place to find resources on writing Makefiles

### Tutorials
* [Michael Lee's lab-style tutorial](https://github.com/mzlee/makefiles)
* [Mark Isaacson's incomplete tutorial](https://docs.google.com/a/umich.edu/document/d/1FfSjJx-oNIN-IA2RM_GsBIiZJYyyHHtfCQzE5gVQZOg) -- if you'd like to finish it, copy paste it over to a wiki page and make it happen!
* [Pat Pannuto's old makefile writeup](http://patpannuto.com/old/makefiles.html) -- Some of the later content would be good to pull and integrate into Mark's tutorial.

### Minimal Makefiles

As a general rule, you don't need much in your makefiles, there is a lot built in. Try this:

```bash
$ ls
hello_world.c
$ cat hello_world.c
#include <stdio.h>
int main() { printf("hello world\n"); }
$ make hello_world && ./hello_world
cc     hello_world.c   -o hello_world
hello world
```

Notice **there is no Makefile in this directory**, you do not need one. Make has a lot of rules built in for how source files should turn into executables. These rules are generally TheRightWay (TM) to do things. So, DO NOT define the compiler and DO NOT write rules for compiling c/c++ files. DO add edit the variables CFLAGS/CXXFLAGS as needed (e.g., `CFLAGS += -m32`). DO add targets and clean rules, e.g.

```make
all:    hello_world

clean:
        rm -f hello_world

.PHONY: all clean
```

### Sample Makefiles
* [[Starter Makefile|Sample Makefile]]
* [[Starter Makefile for Non class Purposes|Starter Makefile for Non class Purposes]]