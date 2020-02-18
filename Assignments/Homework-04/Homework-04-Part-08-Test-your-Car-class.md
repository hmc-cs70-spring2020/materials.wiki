## Background

For this assignment, we gave you very little code to start with. We only provided a `main.cpp` file. In this part of the assignment, you are going to test out your car class using the `main.cpp` file. You will also learn about a tool called `valgrind` to analyze memory errors.

Take a look at the `main.cpp` file. There are several test functions that increase in complexity. All of them are commented out in the `main()` function. In this step, you will uncomment each of the `Car` tests one at a time to make sure your code does what it is supposed to do. 

`main()` takes in a command line parameter which can be an `S` or a `B` to indicate if you are using a `SMART` train or a `BASIC` train. For now, since we have not yet implemented any train functionality, we will be ignoring this parameter.

## Reason about expected output in test cases

Open `main.cpp` and look at the test cases that involve the `Car` (the section of code labeled `Car Testing Functions` in comments). Note how some of the tests have a comment above that describes what the expected output is. This is helpful for figuring out whether your code is working correctly when you run the tests!

Not every test case is labeled with its expected output (if it generates any). You are encouraged to add to the comments for the remaining tests that are lacking this annotation; later, you'll want to do the same for the `Train` test cases. 

## Test `Car` constructor and destructor

The function `testDeclareCar()` declares a `Car` and does nothing else. This should cause the `Car` constructor and destructor to be called.

1. Uncomment the line `testDeclareCar();` in `main()`.
2. Compile using `make`.
3. Run your code using `valgrind` and make sure you do not have memory errors with your constructor or destructor. If you do, fix them before moving on.

```
valgrind --leak-check=full ./main B
```

(Note: we are passing the `B` parameter here because `main` expects it, but we are not doing anything with it yet!)


## Test `Car` output streaming, `operator<<`

Now is a good time to make sure you can print out a `Car` object before we start doing anything more interesting with it.

1. Uncomment `testOutputEmptyCar();` in `main()`.
2. Compile using `make`.
3. Run your code using `valgrind` and make sure you do not have memory or **correctness** errors with your `operator<<` function. If you do, fix them before moving on.

When you run with valgrind, you should see the output of your program mixed in with the valgrind output. Here is what a successful run might look like:

```
==95== Memcheck, a memory error detector
==95== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==95== Using Valgrind-3.13.0 and LibVEX; rerun with -h for copyright info
==95== Command: ./main B
==95== 
testDeclareCar()
testOutputEmptyCar()
[_][_][_][_]~
==95== 
==95== HEAP SUMMARY:
==95==     in use at exit: 0 bytes in 0 blocks
==95==   total heap usage: 4 allocs, 4 frees, 73,736 bytes allocated
==95== 
==95== All heap blocks were freed -- no leaks are possible
==95== 
==95== For counts of detected and suppressed errors, rerun with: -v
==95== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

You can see that this code had correctly output an empty car:

```
[_][_][_][_]~
```

## Make sure you can run the remaining `Car` tests

There are several more test functions for `Car`s. They do various things like add packages to cars, add and remove packages, add and print then remove and print, and so on. Make sure your code does the right thing for each of the tests by uncommenting them one at a time, compiling, and running with valgrind. 

You may wish to comment out some tests while running others, but if you make a major change because you discover a bug, you may want to go back and retest some functionality!

## Ungraded: Write more tests!

There is no guarantee that this set of tests will find all possible correctness or memory errors in your code. We always suggest that you come up with tests of your own if you think it will help debug your program. We won't specifically evaluate your test code, but we will check the correctness of your code with our own extensive suite of tests and correctness certainly factors into your grade!

## To complete this part of the assignment

- Confirm the functionality of the `Car` car interface by calling it using the tests inside of `main.cpp`.

## Next Step

Part 09: [[Implement Train Member Functions|Homework-04-Part-09-Implement-Train-Member-Functions]]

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
