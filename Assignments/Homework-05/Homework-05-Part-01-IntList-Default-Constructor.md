## Background

The IntList class and its iterator are highly connected to each other, and over the course of this assignment you'll be implementing pieces of each in tandem.

For each piece that you implement, there are four steps that you will go through:

1. **Planning**: By drawing pictures and making notes, you will sketch out *what* you want to do. Your notes/picture should take into account any edge cases that you will need to consider. You will submit your planning to us by uploading a picture, which we'll check for completeness. We will *not* grade the correctness of your planning, and you should complete this step in the way that is most beneficial to you for understanding what you're being asked to implement.

1. **Writing Tests**: After you plan, but before you start writing *any* code, you will add tests to the appropriate section of the `intlist-test.cpp` file. Your tests should be designed to confirm that working implementations are correct, and also to identify problems with broken implementations. You should specifically test any edge cases that you identified in planning. We will run your tests against working and broken implementations of IntList, and you'll be graded both for completeness (your *coverage* of cases) and for correctness (do your tests check the things that they say they're checking?)

1. **Implement**: Once you're satisfied with your planning and test writing, you will implement the function(s) for the step you're on. Like all coding parts in CS70, we will grade your implementation for *completeness*, *correctness*, *style*, *elegance*, and *clarity*.

1. **Verify**: After your implementation is written, you should run your tests and confirm that your implementation passes them. If your implementation *doesn't* pass your tests, you should ask yourself whether the problem is with your test (for example, are you testing for something that should be undefined behavior?) or with your implementation (is your IntList not doing what it's supposed to be doing)?  Fixing the problem may require changes to your planning, your tests, and/or your implementation. You don't need to upload revised versions of your planning document, but you should correct your tests and implementation as needed. We won't directly grade your verification work, but doing this step will help you make sure that your "writing tests" and "implementation" submissions are correct.

As an example, we have completed these four steps for this first part of `IntList` for you. There's nothing for you to turn in (we've already done all of the pieces below!), but you should look through each of the steps and make sure they're clear before moving on to the next issue.

Be sure to read the Helpful Hints as well.

## To complete this part of the assignment

- **Plan**  Review the planning picture `Part_1.jpg` in the `Planning` directory to see what planning the `IntList` default constructor could look like. 
- **Writing tests.** Review the test(s) in the Part 1 section of `intlist-test.cpp` that test the `IntList` default constructor.
- **Implement code.** Review the implementation of the `IntList` default constructor to `intlist.cpp`.
- **Run and verify.** Run your test(s) on the `IntList` implementation so far and verify that they work. Note that a `Makefile` has been provided for you. After making, you can run `./intlist-test`.

## Helpful Hints

* Note the use of `affirm` in the tests.
  * `affirm` is part of a lightweight testing library that is installed in the CS70 docker container. It evaluates its arguments. If the evaluation returns false, then it logs an error, which will cause tests to fail and which will be reported when you run `./intlist-test`.
  * Many of `IntList`'s member functions end with `affirm(consistent());` to check that your `IntList` has not ended up in an inconsistent state.  If this affirm ever fails, it means that there is an issue with your implementation.  Look at the provided `consistent` member function in `IntList` to see what it checks for.

* Remember to `add` your new image file to your repository so that we can see it!

* The sample test in `intlist-test.cpp` tests the default constructor, and it does so in the format you should use for your own tests throughout this assignment:
   * Create a TestingLogger object.
   * Set up any objects/steps needed to get to the condition you want to test.
   * Use one or more `affirm`s to check state.
   * Return a summary of the `TestingLogger`'s state.

* When `intlist-test` exits, it will display a summary of all of the tests that have been run. For the sample tests we gave you, the output should look like:

```
default constructor passed!
push_front passed!

All tests passed! Summary of affirmations:
----
Fails	/ Total	Issue
0	/ 1	intlist-test.cpp:104:	defaultConstructorTest()
0	/ 1	intlist-test.cpp:108:	pushFrontTest()
```

## Next Step

Move on to the next step of this assignment.

[[Part 2: Add (and test!) empty, push_front, and pop_front|Homework-05-Part-02-Add-Empty-PushFront-PopFront]]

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
