## Background

The `TreeStringSet` class and its iterator are highly connected to each other, and over the course of this assignment you'll be implementing pieces of each in tandem.

For each piece that you implement, you will use the same four steps as last week:

1. **Plan**: By drawing pictures and making notes, you will sketch out *what* you want to do. Your notes/picture should take into account any edge cases that you will need to consider. You will submit your planning to us by uploading a picture, which we'll check for completeness. We will *not* grade the correctness of your planning, and you should complete this step in the way that is most beneficial to you for understanding what you're being asked to implement.

1. **Write Tests**: After you plan, but before you start writing *any* code, you will add tests to your `treestringset-test.cpp` file. Your tests should be designed to confirm that working implementations are correct, and also to identify problems with broken implementations. You should specifically test any edge cases that you identified in planning. We will run your tests against working and broken implementations of `TreeStringSet`, and you'll be graded both for completeness (your *coverage* of cases) and for correctness (do your tests check the things that they say they're checking?)

1. **Implement**: Once you're satisfied with your planning and test writing, you will implement the function(s) for the step you're on. Like all coding parts in CS70, we will grade your implementation for *completeness*, *correctness*, *style*, *elegance*, and *clarity*.

1. **Verify**: After your implementation is written, you should run your tests and confirm that your implementation passes them. If your implementation *doesn't* pass your tests, you should ask yourself whether the problem is with your test (for example, are you testing for something that should be undefined behavior?) or with your implementation (is your `TreeStringSet` not doing what it's supposed to be doing)?  Fixing the problem may require changes to your planning, your tests, and/or your implementation. You don't need to upload revised versions of your planning document, but you should correct your tests and implementation as needed. We won't directly grade your verification work, but doing this step will help you make sure that your "writing tests" and "implementation" submissions are correct.

Be sure to read the Helpful Hints on each step as well.

## This Part

For this part, you will plan, implement, and test:

* The `TreeStringSet` constructors (or explicitly set them to be default/synthesized)
* The `TreeStringSet` destructor
* The `TreeStringSet::size()` member function

Remember that we never call a class's destructor directly, so you shouldn't write tests for it. But you **should use Valgrind here (and on every step from here on out!) to make sure that memory is being managed correctly**. 

Although it is not part of the public interface (and, consequently, shouldn't be tested directly), you should also plan and implement: 

* The `Node` parameterized constructor 

## A Note on Random Numbers in C++

C++ makes it harder than we think it *should* be to work with random numbers in a way that is both safe and correct. Because random number generation is not the primary focus of this assignment, we're providing a CS70-specific class that makes it easier to generate random numbers. You will want to initialize an instance of the `RandUInt32` class in each of your `TreeStringSet` constructors; see the [[Random Numbers in CS70|Random-Numbers-in-CS-70]] wiki page for a description of how to do that. 

In order to link code that uses `RandUInt32` you will need to add the `-lranduint32` flag to your `clang++` linking step; be sure to add that to your `Makefile` if you haven't already.

## To complete this part of the assignment

- **Plan**  what each of the functions listed above should do. Upload your planning image as `Planning/Part_02.jpg`. 
- **Write tests.** Add test(s) to `treestringset-test.cpp` to test the functions listed above. 
- **Implement code.** Add the implementation of the functions listed above to `treestringset.cpp`.
- **Run and verify.** Run your test(s) on your `TreeStringSet` implementation and verify that they work and that you do not get memory errors from `valgrind`.

## Helpful Hints

* Remember to `add` your new image file to your repository so that we can see it!

* Remember that your tests will have the following structure:
   * Create a `TestingLogger` object.
   * Set up any objects/steps needed to get to the condition you want to test.
   * Use one or more `affirm`s to check state.
   * Return a summary of the `TestingLogger`'s state.

## Next Step

Move on to the next step of this assignment.

[[Part 3: Insert at Leaf and Exists|Homework-06-Part-03-InsertLeaf-Exists]]


## Table of Contents

[[Homework 6 Home Page|Homework-06-Writeup]]
1. [[Stubs and Interface|Homework-06-Part-01-Stubs-and-Interface]]
1. [[TreeStringSet Constructors|Homework-06-Part-02-TreeStringSet-Constructors]]
1. [[Insert at Leaf and Exists|Homework-06-Part-03-InsertLeaf-Exists]]
1. [[Print|Homework-06-Part-04-Print]]
1. [[TreeStringSet::Iterator|Homework-06-Part-05-Iterator]]
1. [[Tree (In)equality|Homework-06-Part-06-Tree-Equality]]
1. [[Tree Statistics|Homework-06-Part-07-Tree-Statistics]]
1. [[Insert at Root|Homework-06-Part-08-Root-Insert]]
1. [[Randomized Insert|Homework-06-Part-09-Randomized-Insert]]
1. [[Check Your Submission|Homework-06-Part-10-Check-Your-Submission]]