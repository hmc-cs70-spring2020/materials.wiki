<!-- 
For use after Spring 2020, change the Instructions' links to the 
not "sp20" versions and get rid of the optional page!
 -->

## Quick Start

* Due date: April 15, 2020 at 11:59pm
* Get the [starter code](https://classroom.github.com/g/hneluxhf) from Github Classroom

## Overview

If you were to read up on `basic_string<char>` (which is the real C++ type for which `string` is an abbreviation), you would discover that the C++ standard is quite vague about the asymptotic complexity of various string operations. In particular, the complexity of the `insert` and `erase` operations are unspecified, but the documentation claims that these operations may be linear in the length of the string. 

This performance may not be sufficient for situations where `insert` and `erase` happen often. For example, a program that allows editing of character input (e.g., a text editor) might need very efficient code to insert and delete characters in the middle of a string. Constant-time insertion and deletion are not possible if the string is represented using, for example, a primitive array of characters (even if the array is stored on the heap). Alternatively, a doubly-linked list of characters could have as much as 31 bytes of overhead for each 1-byte character, depending on the list's encoding and the computer architecture.

Your task over the next few assignments is to develop your own variant of `string` that can efficiently insert and remove characters anywhere in the string. This variant is called `ChunkyString`. The goal of this week's assignment is to understand what operations `ChunkyString` should support and how they should work. To do so, you will write **tests** and **pseudocode** for `ChunkyString`. In future assignments, you'll use the tests and pseudocode to help you implement `ChunkyString` in C++.

## Learning Goals: 

In this assignment, you will practice...

* Writing thorough tests
* Understand undefined behavior -- and avoiding testing for it! 
* Thinking through the encoding and implementation of a non-trivial data structure before writing any code

## Reading

In addition to reading this assignment, we strongly recommend the following resources:

* The C++ reference for [bidirectional iterators](http://www.cplusplus.com/reference/iterator/BidirectionalIterator/), as your ChunkyString iterator will support pre-increment and pre-decrement.

* [Code Complete](https://learning.oreilly.com/library/view/-/0735619670/?ar) Chapter 9, for writing good pseudocode. Section 9.3, in particular, describes a good process for writing pseudocode (although you won't be writing any implementation code this week). The book recommends that pseudocode be in exclusively in English, but we are less dogmatic about that particular point, preferring to emphasize *clarity*. Your pseudocode should be clear and detailed enough that someone else in the class could implement your ideas without making any significant design decisions. As with all work, you should strive for elegance and clarity.  Helper "functions" are also appropriate when  writing pseudocode. Remember that pictures can be a great way to plan, and may (or even _should_) constitute a large portion of your pseudocode!

* [Code Complete](https://learning.oreilly.com/library/view/-/0735619670/?ar) Chapter 22, on testing. This chapter has a lot of good tips, though not all of them are applicable to this assignment. The checklist in Section 22.7 (on page 532 of the hard-copy book) is an excellent place to start.

## Grading

Your submission will be graded as follows: 

* 11 Points: Written Questions
* 9 Points: Repository Status (code compiles, no missing/extra files, etc.) 
* 38 Points: Tests
* 42 Points: Pseudocode


## Helpful Hints

We suggest that you budget your time for the issues as follows:

1. Read the specification and documentation (5% of your time). 

1. Write tests (50% of your time). 

1. Write pseudocode (45% of your time). 

Though a separate planning component is not strictly required, we **highly** recommend that you carefully plan `ChunkyString` operations using diagrams and worked examples before writing anything in your repository files. This will pay dividends in the coming weeks!


## Instructions
1. [[Read the ChunkyString Specifications|Homework-07sp20-Part-01-Read-The-ChunkyString-Specifications]]
1. [[Write Tests|Homework-07sp20-Part-02-Write-Tests]]
1. [[Write Pseudocode|Homework-07sp20-Part-03-Write-Pseudocode]]
1. [[Check Your Submission|Homework-07sp20-Part-04-Check-Your-Submission]]
1. [[(Optional) More Tests/Pseudocode|Homework-07sp20-Part-05-Optional]]


## A Final Note on the "Chunky String" Concept

Although it has evolved considerably over time, a "chunky string" assignment has existed in CS 70 for many years. It was first conceived by Prof. Kuenning, and it was he who named it "chunky string". This name is CS70-specific. (Dividing a sequence of items into a collection of fixed-size chunks isn't that unusual, but it does not seem to have a widely-used name.)