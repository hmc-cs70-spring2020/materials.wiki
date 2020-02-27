## Background

In this step, you will implement the following member function(s) of the `IntList` class:

* `empty()`
* `push_front(…)`
* `pop_front(…)`

You may want to consult the [[IntList Specifications|Homework-05-IntList-Specifications]] to remind yourself what these functions should do and what their runtime constraints are.

## To complete this part of the assignment

- **Planning.** Plan what the functions listed above should do. Upload your planning as `Planning/Part_2.jpg`.  (To get credit for your images, you need to give your pictures the right names. For this part, it is not `Part2.jpg` or `Part_2.jpeg` or `Part_2.JPG` or `Part_2.png`!)
- **Writing tests for `empty`.** Add tests to the `Part 2` section of `intlist-test.cpp` to test `empty`.
- **Writing tests for `push_front`.** Add tests to the `Part 2` section of `intlist-test.cpp` to test `push_front`.
- **Writing tests for `pop_front`.** Add tests to the `Part 2` section of `intlist-test.cpp` to test `pop_front`.
- **Implement `empty`.** Add the implementation of `empty` to `intlist.cpp`.
- **Implement `push_front`.** Add the implementation of `push_front` to `intlist.cpp`.
- **Implement `pop_front`.** Add the implementation of `pop_front` to `intlist.cpp`.
- **Verify and run.** Run your test(s) on your `IntList` implementation and verify that they work.

## Helpful Hints

* `pop_front` on an empty list is *undefined behavior* (which means that no matter what happens, it's not an error in the implementation). Such behavior is pointless to test because no behavior can be declared wrong --- and in fact, since we will run your tests on correct and incorrect implementations you haven't seen, it would be incorrect to test for whatever specific behavior that you happened to implement.

* See [[Part 1|Homework-05-Part-01-IntList-Default-Constructor]] for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through, and of what we're looking for in each.

* Remember to `git add` your new `.jpg` file to your repository so that we can see it!

* When writing tests, remember to add the appropriate `affirms` to the `main` function in `intlist-test.cpp`.

* The `affirm` statements in `push_front` and `pop_front` should go at the **very end of the function**, either just before the return if there is one or just before the closing curly brace if there is not.  This is true of all of the `affirm` statements in `intlist.cpp`.

## Next Step

Move on to the next step of this assignment.

[[Part 3: ~IntList|Homework-05-Part-03-~IntList]]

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