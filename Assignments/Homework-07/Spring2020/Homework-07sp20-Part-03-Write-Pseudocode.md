## Overview

Having read the assignment and written tests, you'll have a good
understanding of what operations `ChunkyString` should support and how those operations should work. Over the course of the next two assignments, you'll be implementating many of those operations (_note_: you will not be implementating `insert` or `erase`).

In this step, you will write pseudocode for most of the data structure's operations that you will be implementing next week. As with the testing part of this assignment, you may optionally later choose to think about pseudocode for other operations (but you will not be graded on that). 

## Background

The end result of this work should be *specific* enough that another student in CS 70 could be convinced of its accuracy, and could use it to implement `ChunkyString` operations without having to make any major design decisions, but *general* enough that it's not actually an implementation. We want to give each other a chance to recognize flaws in our designs *before* we start writing code, so that we all have a clear picture of how a `ChunkyString` should work. Using pictures
may be helpful here. In fact, for some functions a pictorial "pseudocode" may be all you need. Unlike Homework 5, though, your pictures need to be understandable by other people in the class. In other words, we're not just grading your planning for *completion*—we're also grading it for *correctness* and *clarity*.

Be sure to refer back to the [[ChunkyString Specifications|Homework-07sp20-Part-01-Read-The-ChunkyString-Specifications]] for the encoding for a `ChunkyString` and for its `iterator`. You'll also see there which `ChunkyString` operations are O(1). However, _do not_ worry about the constants. You should strive for simplicity, clarity, and correctness over raw speed.
<!--
All operations should have the minimum asymptotic complexity possible, given the chunk representation. _Do not_ worry about the constants, though. You should strive for simplicity, clarity, and correctness over raw speed.  The default constructor, `push_back`, `insert`, `erase`, `size`, and `utilization`
should all be O(1). The stream output is inherently O(n), where n is the size
of the string, and should be implemented that way. All other operations may
also be O(n).
-->

## To complete this part of the assignment

Again, the Hints & Tips section below is quite extensive, be sure to refer to it as you work on this issue!

Modify the file `WrittenAnswers/Pseudocode.md` to include pseudocode for most of the `ChunkyString` operations you'll work on in the next assignment for the first part of the implementation:

<!--
- **`ChunkyString::Iterator`** Include a clearly labeled picture, similar to the one in the Specification, of the encoding of the `ChunkyString::Iterator`.
-->

- **Iterator member functions** The `ChunkyString::Iterator` member functions `operator*`, `operator==`, `operator++`, and `operator--`.

- **encoding for empty `ChunkyString`** Include a clearly labeled picture showing the  encoding for an empty `ChunkyString`.

- **`ChunkyString` member functions** The `ChunkyString` member functions `begin`, `end`, and `push_back`.

If any of the above use private helper member functions, their pseudocode should be provided as well.

# Pseudocode  markdown formatting requirements

Your pseudocode should be nicely formatted using [GitHub-style markdown syntax](https://guides.github.com/features/mastering-markdown/) so that it is readable in a web browser. To check that this is so, you can commit your file, `WrittenAnswers/Pseudocode.md`, push it, and then click on that file in the browser to see how it looks.


Any pictures that you upload should be *linked* from the
`WrittenAnswers/Pseudocode.md` file, so that viewing that file in the GitHub web interface shows all of your planning work. For example, if you have a subdirectory `WrittenAnswers/Planning` that contains an image
`iterator_encoding.jpg`, you can include that in the markdown for
`WrittenAnswers/Pseudocode.md` with the statement `![Iterator encoding
picture](Planning/iterator_encoding.jpg)`.  Don't forget to `git add` any pictures!

# Helpful Hints

* Code simplicity and correctness are of paramount importance; elegant
  solutions are possible.  Inelegant solutions are possible, too, but more in theory than in practice - if it's hard to convince a reader that a solution is correct in all cases, it probably isn't.

* The more carefully you think about boundary cases (and the most elegant ways to handle those cases) during the design, the more likely you are to have an easier time during coding. (Also, in the coding phase, you will receive more credit for simple unoptimized code than for very complex code that is difficult to understand but experimentally appears to work.)

* Draw diagrams of the `ChunkyString` data structure. Refer back the `ChunkyString` iterator encoding and begin mulling how the
  iterator will work.  With some thought, writing `operator++` and `end()` such that incrementing an `Iterator` at the last character yields `end()` will not require complex code, but to get to such a design, you may need to
  think carefully. <!--The `insert` and `erase` functions may also be tricky, so give yourself time to think it through.(Even if you don't turn in your diagrams, they will help you to complete the coding in following weeks.)-->

* Design is a non-linear process. Sometimes novice designers can hang onto an initial idea and keep adding and tweaking until it is complicated and unwieldy. Instead, be prepared to consider multiple approaches at once. Be both hopeful for and skeptical of them all! Keep building on approaches that seem to be yielding elegant solutions and scrap/re-think approaches that start to get out of hand. 

* When thinking about the empty `ChunkyString`, consider: Are all empty strings represented the same way? For example, <!-- does removing the last character from a string yield the same representation as creating the default (i.e., empty) string? W-->when a string is empty, `begin()` and `end()` should return the same value -- does this happen for your empty strings?  Are all empty strings equal?  What strategy will create the simplest and most elegant code?

<!--
* It requires some thought to make `insert` and `erase` work without a mess of buggy conditional code.  Draw diagrams and think about how to reuse code that already exists.  For example, perhaps you would write less code if you called `insert` to do some of the clean-up work that `erase` (or a helper function) does. Perhaps `insert` could sometimes call `push_back`?  Simple code that is correct will take you significantly less time to debug than a tangled mess of
  nested special cases.
  -->

* Remember that although you should not rely on `CHUNKSIZE` being exactly 12, it is considered _a fixed constant_.  If, for example, you had a piece of code that did O(CHUNKSIZE) = O(1) work for every character in a chunk, the code would require time O(CHUNKSIZE*CHUNKSIZE) = O(1).

* There is no law that says every "chunk" in your `ChunkyString` has to be 100% full. <!--You will find the assignment _much_ easier if you realize that leaving some or all chunks partially full is okay.-->  You will only receive full credit if your `ChunkyString` cannot be coaxed into producing long strings that average about one character per chunk. <!--(What sequences of operations could conceivably cause a naive implementation of `ChunkyString` to leave just one character per chunk?)-->

<!--
* You might find it helpful to write some private helper functions that move characters between chunks.  These functions will not change the contents of the list as seen from the outside, but you can use them to make sure that the main algorithms used in `insert` and `erase` never have to deal with an "awkward" case.
-->
<!--
* Both `insert` and `erase` on STL `string`s invalidate iterators.  After using them, the only valid iterator pointing into the data structure is the one they return.  Using an invalid iterator does not generate a friendly error message -- as usual, the consequences are _undefined_.  This feature is especially important if you decide to use `insert` or `erase` in a loop.  (In contrast, the STL's `std::list<T>` class template does not invalidate iterators in this way.)
  -->

* A `std::list<T>` is really a doubly linked list, although this
  representational choice isn't fully exposed in the interface.  It supports most of the vector operations (not subscript, because that operation can't be implemented efficiently) plus a few more, and has
  `std::list<T>::iterator`<!-- and `std::list<T>::const_iterator` types-->. Thus you can use list iterators and `++` and `--` to move around in the underlying list of chunks.  (The iterators we've seen in class mostly go forward; with the doubly-linked list representation, iterators in `std::list<T>` can support going backwards as well.)

## Next Step

Move on to the next step of this assignment.

[[Part 4: Check Your Submission|Homework-07sp20-Part-04-Check-Your-Submission]]


## Table of Contents 
1. [[Read the ChunkyString Specifications|Homework-07sp20-Part-01-Read-The-ChunkyString-Specifications]]
1. [[Write Tests|Homework-07sp20-Part-02-Write-Tests]]
1. [[Write Pseudocode|Homework-07sp20-Part-03-Write-Pseudocode]]
1. [[Check Your Submission|Homework-07sp20-Part-04-Check-Your-Submission]]
1. [[(Optional) More Tests/Pseudocode|Homework-07sp20-Part-05-Optional]]


[[Main Homework 07 Page|Homework-07-Writeup]]