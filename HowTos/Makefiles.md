Manually running the compiler and linker at the command-line gets quite tedious. It’s also quite easy to make mistakes (i.e., recompile and not relink, or vice versa, or recompile the wrong parts). Fortunately, we can use a tool called `make` to automate much of this work.

To tell `make` what to do, we create a configuration file named Makefile. A Makefile lets you specify rules of the form "if any of these ‹dependencies› change, then ‹target› needs to be updated by running one or more ‹commands›." For example, here is a Makefile that will compile Homework 3's segfaultGenerator code:
```
generateSegfault: generateSegfault.o helloSayer.o
	clang++ -o generateSegfault -g -std=c++11 -pedantic -Wall -Wextra generateSegfault.o helloSayer.o

generateSegfault.o: generateSegfault.cpp helloSayer.hpp
        clang++ -c -g -std=c++1z -pedantic -Wall -Wextra generateSegfault.cpp

helloSayer.o: helloSayer.cpp helloSayer.hpp
	clang++ -c -g -std=c++11 -pedantic -Wall -Wextra helloSayer.cpp
```

Each section of the Makefile has the form
```
‹target› : ‹dependences›
    ‹commands›
```

Make is smart in two ways:

1. It can detect when some or all of your program has not changed and skips those commands.
2. It operates recursively. If helloSayer.cpp changes and we try to make `generateSegfault`, then `helloSayer.o` will be regenerated. After that, the rule for `generateSegfault` will run. 

There are a couple of tricks to getting your Makefile working:
* It's impossible to see in the example, but every `‹command›` line in the `Makefile` must start with a literal "tab" character! If you try to use 8 space characters instead of one tab character, your Makefile will not work at all. Thus, Makefiles are exempt from the usual CS 70 rule that you should indent using spaces rather than tab characters.
* Of course, you also need to get the dependencies right. In general, a `.o` file will depend on the corresponding `.cpp` file and any user-written header files that `.cpp` file includes (and any header files they include and so on...). Similarly, a runnable program like `shuffle` will depend on the `.o` files to be linked.

## Phony Targets

In addition to the names of files or programs that we want to keep up-to-date, we can define "phony" targets in our Makefiles. It is idiomatic to include the following "phony" targets:
* `clean`, which gets rid of all generated files (e.g. `.o` files and compiled executables)
* `all`, which has all relevant programs as dependencies, but runs no commands. Having this target ensures all its dependencies are up to date (as usual), but then doesn't do anything else. It is idiomatic for `all` to be the *first* target in a Makefile, so that running `make` will bring all executables up to date. 

We can add these phony targets to the Makefile above:

```
all: generateSegfault

generateSegfault: generateSegfault.o helloSayer.o
	clang++ -o generateSegfault -g -std=c++11 -pedantic -Wall -Wextra generateSegfault.o helloSayer.o

generateSegfault.o: generateSegfault.cpp helloSayer.hpp
        clang++ -c -g -std=c++1z -pedantic -Wall -Wextra generateSegfault.cpp

helloSayer.o: helloSayer.cpp helloSayer.hpp
	clang++ -c -g -std=c++11 -pedantic -Wall -Wextra helloSayer.cpp

clean:
	rm -rf *.o generateSegfault
```

## Eliminating Redundancy

One problem with the `Makefile` above is its redundancy. If we wanted to use the `g++` compiler instead of `clang++`, or if we wanted to turn on even more compiler warnings, we’d have to make lots of changes in lots of places, which is tedious and error-prone.

We can reduce that redundancy by using variables (also known as macros). Specifically, if we have the line
```makefile
VARIABLE=some text
```
in the Makefile, then any appearance of the phrase `$(VARIABLE)` is automatically replaced by `some text`.

We can update our Makefile from above to include variables:

```
CXX = clang++
CXXFLAGS = -g -std=c++11 -pedantic -Wall -Wextra

generateSegfault: generateSegfault.o helloSayer.o
	$(CXX) -o generateSegfault $(CXXFLAGS) generateSegfault.o helloSayer.o

generateSegfault.o: generateSegfault.cpp helloSayer.hpp
        $(CXX) -c $(CXXFLAGS) generateSegfault.cpp

helloSayer.o: helloSayer.cpp helloSayer.hpp
	($CXX) -c $(CXXFLAGS) helloSayer.cpp

clean:
	rm -rf *.o generateSegfault
```

## Special Macros
In addition to defining our own macros, `make` provides predefined macros based on the target and dependencies.  The following three are especially useful for us:

* `$@`: The target
* `$<`: The first dependency
* `$^`: All of the dependencies

We can update our Makefile from above to make use of these special macros: 

```
CXX = clang++
CXXFLAGS = -g -std=c++11 -pedantic -Wall -Wextra

generateSegfault: generateSegfault.o helloSayer.o
	$(CXX) -o $@ $(CXXFLAGS) $^

generateSegfault.o: generateSegfault.cpp helloSayer.hpp
        $(CXX) -c $(CXXFLAGS) $<

helloSayer.o: helloSayer.cpp helloSayer.hpp
	($CXX) -c $(CXXFLAGS) $<

clean:
	rm -rf *.o generateSegfault
```

You can read about more special macros [here](https://users.cs.duke.edu/~ola/courses/programming/Makefiles/node7.html#SECTION00016000000000000000).