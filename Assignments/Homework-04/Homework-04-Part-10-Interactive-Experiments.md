## Background

In this part of the assignment, you will experiment with your implementation to explore the differences between the two train resizing strategies.

## Running Interactively

We have provided a function `interact(traintype ttype)` that will allow you to simulate sending an receiving packages. You can comment out all of the tests for now and uncomment the `interact(ttype)` function.

When this function runs, you can 

- type `s` and hit `enter` to send a package
- type `r` and hit `enter` to receive a package
- type `;` to stop interaction

You can run your code from the command line using a flag for `main` which is either a `B` to interact with a basic train or an `S` to interact with a smart train. You can still interact with the program when running with valgrind, which we recommend.

```
==81== Memcheck, a memory error detector
==81== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==81== Using Valgrind-3.13.0 and LibVEX; rerun with -h for copyright info
==81== Command: ./main B
==81== 
s
(4, 1) [x][_][_][_]~
s
(8, 2) [x][x][_][_]~
s
(12, 3) [x][x][x][_]~
s
(16, 4) [x][x][x][x]~
s
(20, 9) [x][x][x][x]~[x][_][_][_]~
r
(20, 13) [x][x][x][x]~
r
(20, 13) [x][x][x][_]~

r 
(20, 13) [x][x][_][_]~
r
(20, 13) [x][_][_][_]~
r
(20, 13) [_][_][_][_]~
;
==81== 
==81== HEAP SUMMARY:
==81==     in use at exit: 0 bytes in 0 blocks
==81==   total heap usage: 10 allocs, 10 frees, 74,856 bytes allocated
==81== 
==81== All heap blocks were freed -- no leaks are possible
==81== 
==81== For counts of detected and suppressed errors, rerun with: -v
==81== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

## Using file redirection

Rather than typing each send and receive instruction, you can also send input from a file. You can cause the input to come from a file by using the `<` character

```
somecommand < inputfile
```

We have given some test files for you to try out in a `tests` directory, which you can run like this

```
Dockery > valgrind --leak-check=full ./main B < tests/test-02
==82== Memcheck, a memory error detector
==82== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==82== Using Valgrind-3.13.0 and LibVEX; rerun with -h for copyright info
==82== Command: ./main B
==82== 
(4, 1) [x][_][_][_]~
(8, 2) [x][x][_][_]~
(12, 3) [x][x][x][_]~
(16, 4) [x][x][x][x]~
(20, 9) [x][x][x][x]~[x][_][_][_]~
(24, 10) [x][x][x][x]~[x][x][_][_]~
(28, 11) [x][x][x][x]~[x][x][x][_]~
(28, 11) [x][x][x][x]~[x][x][_][_]~
==82== 
==82== HEAP SUMMARY:
==82==     in use at exit: 0 bytes in 0 blocks
==82==   total heap usage: 8 allocs, 8 frees, 77,900 bytes allocated
==82== 
==82== All heap blocks were freed -- no leaks are possible
==82== 
==82== For counts of detected and suppressed errors, rerun with: -v
==82== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

## Explore worst cases for the `BASIC` train

The `BASIC` train will resize whenever possible. Experiment with the `BASIC` train and find a sequence of inputs that causes Quinn to lose money. I.e. the operating cost exceeds the revenue.

Create two input files that cause Quinn's operating cost to exceed the revenue. 

- One input file named `basic_worst_case_01` that never uses more than two cars.
- One input file named `basic_worst_case_02` that uses at least three cars.

You should create these files in the `tests` directory.

## Explore the behavior of the `SMART` train.

Can you come up with a sequence of inputs that causes Quinn to lose money when using a `SMART` train? 

Create a file called `smart_train_behavior` and 

- if you came up with a money-losing sequence, include it here
- if you cannot come up with such a sequence, write at least three sentences explaining why

## To complete this part of the assignment

1. Experiment with finding behaviors of the `BASIC` and `SMART` train that correspond to worst case inputs. 
1. Create the files `basic_worst_case_01`, `basic_worst_case_02`, and `smart_train_behavior` as described above. 

## Next step
1. This is the last step: [[Check Your Submission and Turn in|Homework-04-Part-11-Check-Your-Submission]]

### Table of Contents
[[Homework 4 Home Page|Homework-04-Writeup]]
1. [[Written Questions and Partner Contract|Homework-04-Part-01-Written-Questions-and-Partner-Contract]]
1. [[Create car.hpp|Homework-04-Part-02-Create-car.hpp]]
1. [[Create car.cpp|Homework-04-Part-03-Create-car.cpp]]
1. [[Create train.hpp|Homework-04-Part-04-Create-train.hpp]]
1. [[Create train.cpp|Homework-04-Part-05-Create-train.cpp]]
1. [[Write A Makefile|Homework-04-Part-06-Write-a-Makefile]]
1. [[Implement Car Member Functions|Homework-04-Part-07-Implement-Car-Member-Functions]]
1. [[Test Your Car Class|Homework-04-Part-08-Test-your-Car-class]]
1. [[Implement Train Member Functions|Homework-04-Part-09-Implement-Train-Member-Functions]]
1. [[Interactive Experiments|Homework-04-Part-10-Interactive-Experiments]]
1. [[Check Your Submission|Homework-04-Part-11-Check-Your-Submission]]