### How to look at this file

1. See the [[Makefiles|Makefiles]] wiki page for a list of Makefile tutorials
2. If some of it appears to be black magic, that's probably fine. The only part you *need* to understand is how and when to add new Makefile rules like the `foo.o` one. See the inline comment for a brief explanation.

Have questions? Ask in the [UMich CSE Group](https://fb.facebook.com/groups/343020979078852/), or better still, your class' Piazza.

### The Makefile

```Makefile
# Switches to a modern C++ compiler on CAEN
PATH := /usr/um/gcc-4.8.2/bin:$(PATH)
LD_LIBRARY_PATH := /usr/um/gcc-4.8.2/lib64
LD_RUN_PATH := /usr/um/gcc-4.8.2/lib64

CXX              = g++
CPP_FILES        = $(wildcard *.cpp)
COMPILED_OBJECTS = $(CPP_FILES:%.cpp=%.o)
EXECUTABLE       = exe
SUBMIT_FILE = submit.tar.gz

CXXFLAGS = -std=c++11 -Wall -Wextra -pedantic

release: CXXFLAGS += -O3 -DNDEBUG
release: all

debug: CXXFLAGS += -g3 -DDEBUG
debug: clean all

all: $(COMPILED_OBJECTS)
	$(CXX) $(CXXFLAGS) $(COMPILED_OBJECTS) -o $(EXECUTABLE)
	@echo '\033[0;32m==========Successfully finished build==========\033[0m'

# If the pattern matching rule below is the default, this is an example of
# an exception. If you #include more than the header with the same name, you
# need to create the Makefile rule manually, like this:
foo.o: foo.h foo.cpp bar.h
	$(CXX) $(CXXFLAGS) -c foo.cpp

# The default "fall-back" rule
%.o:
	$(CXX) $(CXXFLAGS) -c $*.cpp

clean:
	rm -f $(COMPILED_OBJECTS) $(EXECUTABLE) $(SUBMIT_FILE)


test: debug
	# You add tests here

MY_FILES=$(wildcard Makefile *.h *.cpp test*.txt)
$(SUBMIT_FILE): $(MY_FILES)
	dos2unix $(MY_FILES)
	tar -vczf $(SUBMIT_FILE) $(MY_FILES)

submit_file: $(SUBMIT_FILE)

# These targets do not create any files
.PHONY: all release debug clean submit test
# Disable built-in rules
.SUFFIXES:
```