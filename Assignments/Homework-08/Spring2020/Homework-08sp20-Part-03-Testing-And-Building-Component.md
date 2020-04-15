## Background

Before you start implementing `ChunkyList`, you'll want to make sure that you:

   1. **Have a good test suite for your code.** You have access to all of the tests you wrote with your previous partner *and* all of the tests that your new partner wrote with their old partner. You'll use these tests to guide the development of your own implementation this week. And, of course, you can always add new tests to your test suite if you think it may not (yet) be complete! 

   1. **Can compile all the code and run the tests.**
   We've given you a `Makefile`, so as soon as you have your tests in the directory, you should be able to compile the stubs of `ChunkyList`. 

## To complete this part of the assignment

### Test suite

- **Copy test file(s).** Either copy over one of your test files from last week or combine your two test files into one test file. Call this test file `stringtest-ours.cpp` and add the file to this week's code repository.

### Compilation

- **Set stringtest-ours.cpp to load a local ChunkyString.** Edit `stringtest-ours.cpp` to *comment out* the lines that say they are for homework 7 and *uncomment* the lines that say they are for homeworks 8 and 9. (The code from the last assignment loaded other strings to test, but from now on, you're just testing your own string.) Some of these lines of code are at the top of the file with the `include` statements, and one is at the beginning of `main`.

- **Run `make stringtest-ours.o`.** Double-check that -- without any modifications -- you can build `stringtest-ours.o`. 

## Helpful Hints

* You should comment out any tests of yours that use `insert` (or `erase`) since you won't be implementing either of those operations.

* You may want to comment out tests that involve operations you are not working on until next week. Just remember to _uncomment_ them when you work on the next assignment!

## Next Step

Move on to the next step of this assignment.

[[Part 4: Implementation Component|Homework-08sp20-Part-04-Implementation-Component]]

## Table of Contents

[[Homework 8 Home Page|Homework-08-Writeup]]

1. [[Team Contract|Homework-08sp20-Part-01-Team-Contract]]
1. [[Design Component|Homework-08sp20-Part-02-Design-Component]]
1. [[Testing and Building Component|Homework-08sp20-Part-03-Testing-And-Building-Component]]
1. [[Implementation Component|Homework-08sp20-Part-04-Implementation-Component]]
1. [[Check Your Submission|Homework-08sp20-Part-05-Check-Your-Submission]]
