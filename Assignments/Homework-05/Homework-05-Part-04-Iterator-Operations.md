## Background
In this step, you will implement the following member function(s) of the `IntList` class:

* `begin()`
* `end()`

You will implement the following member function(s) of the `Iterator` class:

* `operator*()` (the dereference operator)
* `operator++()` (the increment operator)
* `operator==(…)` (the equal-to operator)


Notice that we have already implemented a private, parameterized `Iterator` constructor which you may wish to use in your `begin()` and `end()` member functions.  We declared this constructor in `intlist.hpp` with the `explicit` keyword to prevent the compiler from trying to give us some "helpful" (but not actually helpful...) behavior. 

## To complete this part of the assignment

- **Planning.** Plan what the functions listed above should do. Upload your planning as `Planning/Part_4.jpg`.
- **Writing tests for `begin()`.** Add tests to the `Part 4` section of `intlist-test.cpp` to test `begin()`.
- **Writing Tests for `end()`.** Add tests to the `Part 4` section of `intlist-test.cpp` to test `end()`.
- **Writing Tests for `operator*()`.** Add tests to the `Part 4` section of `intlist-test.cpp` to test `operator*()`.
- **Writing Tests for `operator++()`.** Add tests to the `Part 4` section of `intlist-test.cpp` to test `operator++()`.
- **Writing Tests for `operator==()`.** Add tests to the `Part 4` section of `intlist-test.cpp` to test `operator==()`.
- **Implement `begin`.** Add the implementation of `begin` to `intlist.cpp`.
- **Implement `end`.** Add the implementation of `end` to `intlist.cpp`.
- **Implement `operator*`.** Add the implementation of `operator*` to `intlist.cpp`.
- **Implement `operator++`.** Add the implementation of `operator++` to `intlist.cpp`.
- **Implement `operator==`.** Add the implementation of `operator==` to `intlist.cpp`.
- **Verify and run.** Run your test(s) on your `IntList` implementation and verify that they work.

## Helpful Hints

* You don't need to check if a user is trying to dereference an invalid iterator. That's undefined behavior.

* Also undefined behavior: dereferencing `end()` and incrementing `end()`.

* Don't forget that the [[Specifications|Homework-05-IntList-Specifications]] document contains information on the interface that you are implementing.

* The `++` operator returns a reference to an iterator. You _don't_ want to return a reference to a local variable that is a new iterator (why not?). Instead you want to update the iterator _in place_ (by modifying its data member), then return the same iterator on which the `++` member function was called, i.e., `return *this`.

* See [[Part 1|Homework-05-Part-01-IntList-Default-Constructor]] for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through, and of what we're looking for in each.

* Remember to `git add` your new .jpg file to the repository so that we can see it!

* When writing tests, remember to add the appropriate `affirms` to the `main` function in `intlist-test.cpp`.

## Next Step

Move on to the next step of this assignment.

[[Part 5: IntList ==|Homework-05-Part-05-IntList-==]]

## Table of Contents

[[Homework 5 Home Page|Homework-05-Writeup]]
1. [[IntList Default Constructor|Homework-05-Part-01-IntList-Default-Constructor]]
1. [[Add Empty PushFront PopFront|Homework-05-Part-02-Add-Empty-PushFront-PopFront]]
1. [[~Intlist|Homework-05-Part-03-~IntList]]
1. [[Iterator Operations|Homework-05-Part-04-Iterator-Operations]]
1. [[Intlist ==|Homework-05-Part-05-IntList-==]]
1. [[PushBack and InsertAfter|Homework-05-Part-06-PushBack-And-InsertAfter]]
1. [[Copy Constructor and Assignment Operator|Homework-05-Part-07-Copy-Constructor-And-Assignment-Operator]]
1. [[Check Your Submission|Homework-05-Part-08-Check-Your-Submission]]