## Overview

We've made over 100 previous `ChunkyString` implementations available to you, and your job is to figure out which ones work and which ones don't! You'll do so by writing tests, then running the tests against all the pre-compiled implementations of `ChunkyString`. 

You will be writing tests for most of the `ChunkyString` operations. Keep in mind that the learning goal is to practice thinking about how to write tests and avoiding writing tests for undefined behavior. For full credit on this part, your test suite should detect **at least 75 of the broken implementations.**  This is a significantly lower bar than past semesters, so we hope that that this change will make the assignment more manageable considering current circumstances. Note that your tests should not say that _any of the working implementations are broken_! We recommend you __periodically upload your submission to Gradescope__ to check if your tests are doing this--that will make it much easier to figure out which of your tests need revisiting!

We also strongly recommend moving on to the next part of the assignment once you pass the threshold of 75 broken implementations; you can optionally come back to write more tests later to get additional practice. 


## Background

`ChunkyString` has been a CS70 assignment for more than a decade and has built up a somewhat notorious reputation over that time.  However, this reputation primarily stems from older versions of `ChunkyString`, which had minimal starter code and was assigned over a single week.  In recent semesters, **the vast majority of students have done very well on `ChunkyString`.**  This improvement comes from a variety of changes, including spreading the assignment over three weeks, providing better instructions/starter code, and increasing the emphasis on testing.

Moreover, this semester we have *drastically* reduced this assignment.  We hope that these changes will strike the correct balance between accommodating the current situation while still providing a valuable learning experience.  That being said, please reach out to us if you are running in to any difficulties, and we are more than happy to work with you!

## `ChunkyString` functionality to test

You'll be writing tests for most of the `ChunkyString` functionality:
* the `Iterator` member functions
* `begin`
* `end`
* `push_back`
* `ChunkyString` constructors
* `size`
* `operator==` and `operator!=`
* `operator<`
* `operator+=`
* `insert`

You will _not_ be testing:
* `erase`
* `print`


## Test Harness

You will be writing your tests in `stringtest.cpp`, in the starter code. After you `make` the `stringtest` executable, you'll be running the tests in a slighly different way than in previous assignments. You'll be using our _testing harness_. 

In the CS70 Docker image, there is a program called `chunkytests` that runs your `stringtest` on all the previous `ChunkyString` implementations. The `chunkytests` program keeps track of all test results so far in the `results` directory of your repository. You may use `chunkytests` as follows:

* `chunkytests all          ` : run `stringtest` on all available implementations
* `chunkytests count        ` : report number of working and number of failed implementations
* `chunkytests working      ` : test only those implementations that haven't yet failed
* `chunkytests one test-name` : run the `stringtest` on a particular implementation
* `chunkytests saveSet      ` : save a list of the currently working implementations
* `chunkytests saved        ` : run the tests saved by the last use of `./chunkytests saveSet`

* `chunkytests status       ` : show status (working/failed/unknown) of all implementations


### Important information about running the test harness

* **The test program is only supported on `docker`.**
Remember that you should _always_ be running/testing your code in docker because that's how we will test it!

* An example simple workflow might look like:
  1. Write some tests, `make`
  1. Run `chunkytests all`
  1. Run `chunkytests count` to get a summary of working vs. broken implementations
  1. Write more tests, `make`, run `chunkytests all` again, then run `chunkytests count` again to see what has changed


* Running all tests on all implementations can take a long time. Running a single test, `chunkytests one string-005`, for example, may be useful to focus in on a single implementation for running your tests. In addtion, running `chunkytests working` will only run your tests on those implementations that you have previously tested that have not yet failed any tests. 

* To avoid having to re-run `chunkytests all` if you clone your repo to a new machine, you can commit the `results` directory, which maintains a set of files with information about the tests you have run. That way, you can run `chunkytests working` later on a different machine, and your earlier work will be remembered in the `results` directory. 

* You can also run your test code outside of the `chunkytests` program, which is especially useful when you are debugging the tests themselves.  In `docker` run: `./stringtest /usr/lib/cs70lib/chunkystring/string-001.so`. For this command, we should expect to see messages from the testing-Logger framework, including `All tests passed! Summary of affirmations:` and a list of all of the affirmations in the main TestingLogger object.

## To complete this part of the assignment

- **Read section below.** Read the sections below. They are both extensive and helpful!

- **Add to test program.** Add to the test program in `stringtest.cpp` to thoroughly test an arbitrary `ChunkyString` implementation.

## Hints & Tips

* If you have written a bunch of tests but feel "stuck" as to what else to test, we recommend switching to writing pseudocode (the next part) and come back later to write more tests. Constructing your own implementation (and particularly if you catch yourself making and correcting an error!) can often help you identify other ways that implementations could go wrong.

## Planning your tests
* Remember the _Code Complete_ checklist, especially the first two items, which can be paraphrased: Does each member function have its own distinct test case (i.e., a test case that exercises only that behavior, if possible)?

* When performing only insertions, an acceptable utilization is one half. You do not have to test (or call) `erase`. However, note that when performing only erases (or a combination of inserts and erases), an acceptable utilization is one quarter. __We've given you a `checkUtilization` helper function in your tests that will help with that__. To test a `ChunkyString` you've only done `insert`s on, call `checkUtilization` with `divisor` set to `2` (for a utilization threshold of `1/2`. To test a `ChunkyString` that you've done `insert`s and `erase`s on, call `checkUtilization` with `divisor` set to `4` (for a utilization threshold of `1/4`). 

* The more carefully you think about and test boundary cases (e.g., the empty string), the more likely you are to have an easier time during design and coding.

* Try to design tests that depend on as few ChunkyString operations as possible. In general, it's better to have many small tests than one giant test function that tests everything.

* For `insert`<!-- and `erase`-->, design tests that confirm the member functions have the correct side effects _and_ return the right iterators.

* For each operation that you test, brainstorm all of the observable facts that must be the case after that operation completes (including things that shouldn't change!). Those are things you should confirm in your test cases. Then also brainstorm all the possible scenarios in which that operation might yield noticeably different behavior. Those are new test cases!

* Do __NOT__ test for undefined behavior. If an operation is not specified, the implementation is allowed to do _anything_ it wants: it could crash, it could do nothing, it could try to do something sensible, or it could even silently corrupt your program in some other way. Trying to test for undefined behavior is a sure way to wrongly fail some working implementations.

## Organizing your Tests
* Remember to document your tests!

* Try to make your test code as parameterized and systematic as possible. It should be easy for someone to understand what is going on.

* Be sure to name your test functions well, and give useful descriptions to your TestingLogger objects.

## Implementing your tests
* We've provided a `checkUtilization` helper function in the `stringtest.cpp` file that handles the edge cases of small `ChunkyString`s for you. Feel free to call this function in your tests.

* Your test code should exercise the functionality of objects of class `TestingString`, rather than directly creating `ChunkyString`s. (The magic of loading prior implementations is actually performed inside a wrapper class `GenericString`, which you need not examine.  All you need to know is that the `GenericString` class supports all `ChunkyString` operations, and that `TestingString` is initially aliased to `GenericString`. In a later assignment, you can use the same test code for your personal `ChunkyString` implementation by changing this alias to `ChunkyString`.)

* You can assume that the implementations work well with STL algorithms.

* The STL algorithms `std::advance` and `std::next` might be very useful.

* Watch out that your tests don't try to use invalid iterators: calls to `insert`, `erase` and even the copy constructor invalidate previously-created iterators.
<!--
* For testing the printout (`<<`), you might write code that looks something like this:
```
#include <iostream>
#include <sstream>

  TestingString testString;
  // set up testString
  std::ostringstream buffer;
  buffer << testString;               // print into an in-memory buffer
  std::string output = buffer.str();  // get that output as a std::string
  // verify that the output is what you expected.
-->

```
* `insert`ing at the `end()` of a ChunkyString:
```cpp
TestingString testString;
testString.insert(end(), 'A');
```
should function the same as:
```cpp
testString testString;
testString.push_back('A');
```
* `+=` should make deep copies:
```cpp
// string1 == "abcd", string2 == "efgh"
string1 += string2;

affirm(string1.size() == 8);
affirm(string2.size() == 4);

string1.push_back('i');

affirm(string1.size() == 9);
affirm(string2.size() == 4);
```
This shouldn't fail - a deep copy of `string2` should be made inside of `operator+=`.  Of course this should work too:

```c++
// string1 == "abcd"
string1 += string1;
affirm(string1.size() == 8);
```
## Running Tests

* `string-001` is actually `std::string` (augmented with a phony `utilization` function that returns a plausible answer). So, `string-001` should always pass your tests!

<!--
* We can't give you a precise number of "correct" solutions (we don't even know ourselves!); experience tells us that a reasonably good test suite should conclude that there are between five and 50 working implementations. Two of the implementations are broken with just our example test, which does nothing more than create a `ChunkyString` object.
-->

* You should not try to debug the bad implementations. Nor should you try to reverse engineer any implementations.

* Unlike most string classes, our `GenericString` wrapper actually _detects_ some situations where you've messed up and tried to use an invalid iterator - if it does detect iterator abuse, it throws an invalid iterator exception.

## Next Step

Move on to the next step of this assignment.

[[Part 3: Write Pseudocode|Homework-07sp20-Part-03-Write-Pseudocode]]

## Table of Contents 
1. [[Read the ChunkyString Specifications|Homework-07sp20-Part-01-Read-The-ChunkyString-Specifications]]
1. [[Write Tests|Homework-07sp20-Part-02-Write-Tests]]
1. [[Write Pseudocode|Homework-07sp20-Part-03-Write-Pseudocode]]
1. [[Check Your Submission|Homework-07sp20-Part-04-Check-Your-Submission]]
1. [[(Optional) More Tests/Pseudocode|Homework-07sp20-Part-05-Optional]]


[[Main Homework 07 Page|Homework-07-Writeup]]