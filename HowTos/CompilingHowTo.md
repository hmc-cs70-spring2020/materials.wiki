# Running code in various languages

To compile and run code, use the following (patterns of) commands. All should work on the CS lab computers and on knuth.

## Python

To run a python program `foo.py`, the command is 

```
python foo.py
```

## Java

To compile a Java source file `Foo.java` into a JVM bytecode file `Foo.class`, the command is 

```
javac Foo.java
```

To run a compiled Java program whose `Main` function is in the file `Foo.class`, the command is `Java Foo`(without the extension!)

## C++

To compile a single C++ source file `foo.cpp` into an executable using the `Clang` compiler, the command is
```
clang++ -std=c++11 -pedantic -Wall -Wextra  foo.cpp
```          

This command will create an executable program called `a.out`, which you can run by saying `./a.out`.

You can provide a much more descriptive name for the executable with `Clang`’s -o flag, like so:

```
clang++ -std=c++11 -pedantic -Wall -Wextra  foo.cpp -o foo
```          

You can then run the program by saying `./foo`.

## C++ With Several Source Files

If you have several C++ source files that form a single application, the command is
```
clang++ -std=c++11 -pedantic -Wall -Wextra foo1.cpp foo2.cpp foo3.cpp
```          

<!--
# Compiling for Homework 1

For the Java version of the palindromes code, you first need to compile the Java source code `Palindrome.java` into the JVM bytecode file `Palindrome.class`, which you can then run as described above. For the C++ version of the palindromes code, you will need to compile the C++ source code and to produce an executable program named `palindrome`.
-->

# Compiling with Multiple C++ Files

## Required Commands
If you have several C++ files that make up a single executable program, you should compile each of them individually to object files, like so:
```
         clang++ -c -std=c++11 -pedantic -Wall -Wextra  part1.cpp
         clang++ -c -std=c++11 -pedantic -Wall -Wextra  part2.cpp
         clang++ -c -std=c++11 -pedantic -Wall -Wextra  part3.cpp
```
Then, you should link all the object files to build the executable, like so:
```
         clang++  -o myprogram  part1.o part2.o part3.o
```

Once you have compiled and linked your C++ code to produce an executable program `my program`, you can run it by saying `./myprogram`

## Separate Compilation
The process of separate compilation—where we compile each file into its own object file, then link the corresponding object files to build an executable—can save quite a bit of time in large projects. For example, imagine that your project has 20 C++ files that must be compiled and linked to build an executable program. Without separate compilation, you would have to recompile the entire project every time you changed it. With separate compilation, you only need to re-compile the file(s) you changed, then re-link the new object file with all the previous (unchanged) ones. For example, imagine you find a bug in file16.cpp. After you fix it, you can rebuild your executable with the following command:
```
    clang++ -c -std=c++11 -pedantic -Wall -Wextra  file16.cpp
    clang++ -o program  file1.o file2.o ... file20.o
```
In other words, you only need to recompile `file16.cpp`, then re-link it with all the other object files; you don’t need to recompile all the other .cpp files. 