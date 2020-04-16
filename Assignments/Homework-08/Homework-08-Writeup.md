<!-- 
For use after Spring 2020, swap out the text for the Overview,
add back in the "Design Reflection" points,
and change the Instructions' links to the not "sp20" versions!
 -->

## Quick Start

* Due date: April 22, 2020 at 11:59pm PST
* Get the [starter code](https://classroom.github.com/g/KcTTij-k) from Github Classroom

## Overview

![campbellschunkystring](Assignments/Homework-08/chunkystring1.png)

<!-- Non-Spring-2020 version
In this assignment, you'll implement a significant portion of the `ChunkyString` class you tested and wrote pseudocode for in the previous assignment. This week, you'll implement all the `ChunkyString` and `ChunkyString::iterator` operations _except_ for `insert` and `erase`. Next week, you'll implement `insert` and `erase`, and use your fully implemented ChunkyString in a program.
-->
<!-- Spring-2020 version -->
Over the next two assignments, you'll implement a significant portion of the `ChunkyString` class you tested and wrote pseudocode for in the previous assignment. This week you'll focus on the `ChunkyString` operations `begin`, `end`, `push_back`, `size`, and constructor, as well all functionality for its nested classes `ChunkyString::iterator` and `ChunkyString::Chunk`. Next week you'll finish the remaining implementation for `ChunkyString` _except for `insert` and `erase`_.
<!-- end spring 2020 version -->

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

* Team Contract: 6 points
<!-- Removed for Spring 2020
* Design Reflections: 10 points
-->
* Coding Style: 20 points
* Repository Status: 10 points
* Coding Correctness: 50 points
* Submission has both partners: 4 points

## Instructions

1. [[Team Contract|Homework-08sp20-Part-01-Team-Contract]]
1. [[Design Component|Homework-08sp20-Part-02-Design-Component]]
1. [[Testing and Building Component|Homework-08sp20-Part-03-Testing-And-Building-Component]]
1. [[Implementation Component|Homework-08sp20-Part-04-Implementation-Component]]
1. [[Check Your Submission|Homework-08sp20-Part-05-Check-Your-Submission]]