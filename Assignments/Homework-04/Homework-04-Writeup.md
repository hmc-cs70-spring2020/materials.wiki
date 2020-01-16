# Homework 4

* Due date: October 9, 2019 at 11:59pm
* Get the [starter code](https://classroom.github.com/g/2aLHeZ6O) from Github Classroom

## Overview

Quinn is a train engineer whose company transports packages. The train visits stations and picks up or delivers packages as it travels. If Quinn's train gets completely full of packages, all of the packages need to be moved to a larger train in order to make room for more packages. If there is enough unused space in the train, Quinn might decide to move all of those packages to a smaller train.

In this scenario, Quinn must deal with the following financial concerns:

1. There is a shipping charge to a customer who sends a package.
1. Transporting a package has a handling cost, which Quinn pays for labor.
1. Moving packages to a new train also has a handling cost.

Quinn would like you to help design a simulation that takes these concerns into consideration so that the train company can assess financial trade-offs of different train resizing protocols.

## Learning Goals: 

In this assignment, you will model the changing of train sizes and movement of packages using dynamically allocated arrays. You will investigate two different approaches, namely, 

1. creating a new array (train) with an _added or subtracted_ constant amount of space, or 
1. creating a new array (train) by _multiplying or dividing_ the size of the train by a constant.

By completing this assignment, you will practice...
* Writing code with dynamically allocated arrays of both primitives and objects on the heap.
* Memory management using `new` and `delete`.
* Writing code from scratch.
* Code design by writing function 'stubs'.
* Writing a Makefile.
* Experimentally investigating the resource usage of your code.

## Reading

We suggest focusing specifically on the following sections of the textbook, [*C++ Primer, 5th Edition*](https://learning.oreilly.com/library/view/c-primer-fifth/9780133053043/),this week:

* Sections 12.2 and 12.2.1

In addition, please review our CS70 idioms that we expect you to use in your code.

* [CS70 C++ Idioms](https://github.com/hmc-cs70-fall2019/Materials/wiki/CS70-Idioms)

You should also check out our page on using `valgrind`

* [CS70 Valgrind Wiki](https://github.com/hmc-cs70-fall2019/Materials/wiki/ValgrindHowTo)

## Grading
Your submission will be graded as follows:
* 18 Points: Written Questions
* 6 Points: Partner Contract
* 5 Points: Makefile
* 10 Points: Repository Quality (code compiles without warnings, cpplint, no extra/missing files) 
* 32 Points: Code Correctness 
* 20 Points: Coding Style (clarity, elegance, style)
* 9 Points: Tests of Train Growth Strategies


## Instructions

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
