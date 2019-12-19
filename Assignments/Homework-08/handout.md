# Homework 08: ChunkyStrign Implementation Part I

## Quick Start

* Due date: November 20, 2019 at 11:59pm
* Get the [starter code](https://classroom.github.com/g/hAjVWeHA) from Github Classroom

## Overview

<!-- ![campbellschunkystring](Assignments/Homework-08/chunkystring1.png) -->

In this assignment, you'll implement a significant portion of the `ChunkyString` class you tested and wrote pseudocode for in the previous assignment. This week, you'll implement all the `ChunkyString` and `ChunkyString::iterator` operations _except_ for `insert` and `erase`. Next week, you'll implement `insert` and `erase`, and use your fully implemented ChunkyString in a program.

Specifically, you'll implement a templated class called `ChunkyList`, of which `ChunkyString` is a specific instantiation: a `ChunkyString` is a `ChunkyList<char>`.

## Learning Goals: 

This week and next, you will practice...

* Designing and building a linear data structure with a number of interesting edge cases
* Implementing an interator for that data structure
* Reasoning about time and space requirements and tradeoffs

## Reading

In addition to reading this assignment, we strongly recommend the following resources:

* Sections 10.4-10.6 of the [*C++ Primer, 5th Edition*](https://learning.oreilly.com/library/view/c-primer-fifth/9780133053043/), regarding iterators and the Standard Template Library (STL). 

* For more information on STL algorithms, check out [http://www.cplusplus.com/reference/algorithm/](http://www.cplusplus.com/reference/algorithm/). It gives good example code; just remember to be careful that you don't copy from or adapt this code. 

* We've given you quite a bit of starter code that defines the *encoding* of a `ChunkyList` and has placeholders for every function in the `interface` of the `ChunkyList` and its iterator. You should look these through and ask us questions before you start writing your own implementation! 

## Grading

Your submission will be graded as follows: 

* Team Contract: 10 points
* Design Reflections: 10 points
* Coding Style: 20 points
* Repository Status: 10 points
* Coding Correctness: 50 points

<!-- ## Instructions

1. [[Team Contract|Homework-08-Part-01-Team-Contract]]
1. [[Design Component|Homework-08-Part-02-Design-Component]]
1. [[Testing and Building Component|Homework-08-Part-03-Testing-And-Building-Component]]
1. [[Implementation Component|Homework-08-Part-04-Implementation-Component]]
1. [[Check Your Submission|Homework-08-Part-05-Check-Your-Submission]]## Background
 -->

&nbsp;

&nbsp;

&nbsp;


## Part 1: Partner Contract 

Before you start working on this assignment, you should take some time to
discuss your collaboration plans with your new partner and fill out the Pair
Programming Contract together.

## To complete this part of the assignment

- **Complete contract.** Complete the contract on gradescope together.


## Part 2: Design Component 

In this issue, you'll revisit your design and update it with anything you learned from the peer-review exercise.

When working on the assignment, you may use any design that someone in the course has developed (so long as you cite your source). This includes the pseudocode that you developed in the previous assignment or any pseudocode you saw in lab.

This week, we've given you several starter files: 

* `chunkylist.hpp`, which defines the elements you need so that the `ChunkyList` class and its iterator play nice with the functions in the Standard Template Library (STL). This file also defines both const and non-const flavors of iterators (`iterator`/`Iterator` and `const_iterator`/`ConstIterator`). 
* `chunkystring.hpp`, which defines `ChunkyString` to be a specific instantiation of `ChunkyList` where the `ELEMENT` is a `char`. This file also defined a `mycompare` function that you might find useful if you choose to use a STL function like `lexicographic_compare` in your implementation. 
* `chunkylist-private.hpp`, which contains stubs of all of the required functions in the `ChunkyList` and `ChunkyList::Iterator` interfaces. 
* A `Makefile` that should let you compile against your tests in step 3. 


## To complete this part of the assignment

- **Look over `ChunkyList`.** Look over the provided header files. Ask questions on Piazza if there is anything in the header file that is not clear. 

- **Answer design questions** Complete the written assignment on Gradescope called "Homework 08: ChunkyString Design Reflections"

## Helpful Hints

As you choose a design to start with, think about which approach(es) will make your implementation straightforward this week *and* next week. In particular:

* Follow the *simple and obviously correct* mantra. That means you should:
  * Solve problems in the general case where possible, even if there is a special case that could be done more efficiently.  If your code does a constant amount (or constant factor) of "needless work", you may decide that overhead isn't significant.  (Often human beings are *wrong* about these kinds of low-level efficiency anyway; "optimizing" some special case can actually make code run more *slowly*.)
  * Leverage your existing code (i.e., use an already-written member function in writing a related member function). [**Note:** If some part of your implementation depends on `insert` or `erase`, you'll unfortunately need to redesign that part. But hold on to the design for the next assignment!]
 
* Thinking before you code is a good idea.  You *can* come and talk to us about your ideas.  If you do, you'll probably be glad you did.


## Part 3: Testing and Building Component


## Table of Contents


Before you start implementing `ChunkyList`, you'll want to make sure that you:

   1. **Have a good test suite for your code.** You have access to all of the tests you wrote with your previous partner *and* all of the tests that your new partner wrote with their old partner. You'll use these tests to guide the development of your own implementation this week. And, of course, you can always add new tests to your test suite if you think it may not (yet) be complete! 

   1. **Can compile all the code and run the tests.**
   We've given you a `Makefile`, so as soon as you have your tests in the directory, you should be able to compile the stubs of `ChunkyList`. 

## To complete this part of the assignment

### Test suite

- **Copy test file(s).** Either copy over one of your test files from last week or combine your two test files into one test file. Call this test file `stringtest-ours.cpp` and use `git add` to add the file to this week's code repository.

### Compilation

- **Set stringtest-ours.cpp to load a local ChunkyString** Edit `stringtest-ours.cpp` to *comment out* the lines that say they are for homework 7 and *uncomment* the lines that say they are for homeworks 8 and 9. (The code from the last assignment loaded other strings to test, but from now on, you're just testing your own string.)

- **Run `make stringtest-ours.o`.** Double-check that -- without any modifications -- you can build `stringtest-ours.o`. 

## Helpful Hints

* You should comment out any tests of yours that use `insert`, this week. Just remember to _uncomment_ them all when you work on the next assignment!

## Part 4: Implementation Component

In this step, you'll begin your implementation of `ChunkyList` (yay!).

## To complete this part of the assignment
- **Implement `ChunkyList` fuctionality.** Implement all `ChunkyString` functionality *except* `insert` and `erase`. You should not need to do any rebalancing / rearranging of chunks to support these functions.

- **Implement `ChunkyList::Iterator` functionality.** Implement all the `ChunkyList::Iterator` functionality. As part of this requirement, you'll need to complete the declarations of private data members in the header file you're provided.

## Helpful Hints

* Test as you go! You can always write new tests, or small programs, to help you debug.

* Make sure that the value for `utilization` is computed using floating-point division (and not integer division followed by conversion-to-double.)

* You can (and possibly should!) add helper member functions.

* If you need to access `CHUNKSIZE` from outside the `ChunkList` class, you can use the "scope resolution operator" like so: `ChunkList<ELEMENT>::CHUNKSIZE`.

* You should know what member functions are supported by [STL lists](http://www.cplusplus.com/reference/list/list/).

* The following [STL algorithms](http://www.cplusplus.com/reference/algorithm/) may be useful:
  * `copy`
  * `copy_backward`
  * `advance`
  * `equal`
  * `lexicographical_compare`
  * `char_traits<char>::lt`
  * `back_inserter`

* In C++, `char` is an integer type. That means, briefly, that it is possible for `char`s to be `signed` or `unsigned`. By default, `lexicographic_compare` will not compare characters the way that you think it should. But there's good news! You can pass a function as one of the arguments to `lexicographic_compare` that tells it how to compare two values. In `chunkystring.hpp`, we've provided a function called `my_compare` that compares characters in the right way. You are welcome (and encouraged) to use `my_compare` in your implementation. Note that this means we're making the implicit assumption that any type you use to fill in the `ELEMENT` type in a `ChunkyList` has a `my_compare` function available for it. If you choose to use `my_compare`, you should document this requirement in a comment at the top of the `ChunkyList` class definition in `chunkylist.hpp`. 

* If you choose to use STL algorithms, take care to use them *correctly*. Ask yourself, what *exactly* does this algorithm do?  Does it work the way I think it does?

* The `ChunkyList` header file declares the constructor: `ConstIterator(const Iterator& i);` This constructor builds a `ConstIterator` (`const_iterator`) out of an `Iterator` (`iterator`), which is a safe conversion. Be sure to implement this constructor. (Hint: STL `list`s are implemented so that you can treat *their* `iterator`s as `const_iterator`s.)

## Part 5: Check Your Submission


After all of the work you've done, it's important to make sure that your submission is in good shape, and that you won't lose points for silly things.

## To complete this part of the assignment

- **Run `cpplint chunkylist.hpp chunkystring.hpp chunkylist-private.hpp stringtest-ours.cpp`.** Ensure your code produces no warnings. Note that `clang-format` does some pretty terrible things to templated C++ code, so we don't recommend using it for this assignment. 

- **Compile and run.** Confirm that your code compiles *on docker* with no errors or warnings. (Remove all `.o` files and then `make ` to force everything to recompile, to make sure you see any warnings.) Re-run `cpplint` if you have to make changes to eliminate warnings (and then re-`make` to ensure you haven't broken the code when fixing style!).

- **Run `git status`.** Run `git status` in your source directory and review the output. Make sure that there aren't any modified files in your local working copy that haven't been committed/pushed.

- **Run `git ls-files`.** Run `git ls-files` in your source directory to confirm that the list of files being tracked by git look reasonable, i.e., that no superfluous files (compiled machine code, MacOS .DS_STORE files, etc.) have been accidentally added to the repository.

- **Submit to gradescope.** To turn in your assignment, submit your code on gradescope via GitHub Classroom. 

## Helpful Hints

* For more details on uploading files to Gradescope from GitHub, check out the tutorial on the course Wiki page, [Submitting GitHub Repositories via Gradescope](https://github.com/hmc-cs70-fall2019/Materials/wiki/Gradescope-GitHub)


