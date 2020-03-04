## Background

This week's assignment doesn't include any starter code, so you need to create and outline the class definitions yourself. In this step, you should: 

## Create Placeholder Files

You will be submitting four code files for your homework this week: 

* `treestringset.cpp`
* `treestringset.hpp`
* `treestringset-test.cpp`
* `Makefile`

You should create placeholder (empty) files for each of them now. 

## Define class interfaces

In `treestringset.hpp`, define the interface for the `TreeStringSet`, `TreeStringSet::Iterator`, and `TreeStringSet::Node` classes. Use the [Specification](Homework-06-TreeStringSet-Specification) to identify the names of the public member functions for each class, as well as the `using` statements that your `Iterator` class will need to include. Note that you may end up adding more private member functions and private data members later on.

## Create stubs for public member functions

For each of the public member functions of the `TreeStringSet`, `TreeStringSet::Iterator`, and `TreeStringSet::Node` classes, create a function *stub* in `treestringset.cpp`. Remember that a function *stub* will have the right signature (parameter and return types), and will return something of the correct type -- but it will not do any of the work to implement the function *correctly* yet! We will walk through implementing each of the member functions in later steps of this assignment. 

## Create the `main()` function for testing

Set up your `treestringset-test.cpp` file with the right includes and a `main()` function that is ready to call and summarize the tests that you will write in later steps. You may want to look back at the previous homework to see what's needed for the `TestingLogger`.

## Create a Makefile

Write your `Makefile` such that running "make" generates an executable called `treestringset-test`. 

Note that your linking step should include what's needed for the `TestingLogger` and `RandUInt32` libraries. E.g., see the example for [[linking RandUInt32|Random-Numbers-in-CS-70#compiling]].

At this point, you should be able to compile your code using `make` but you may generate some warnings, which will be fixed later. As long as you do not get compiler **errors**, you should be able to move on to the next step.

## To complete this part of the assignment

- **Add the interface** for `TreeStringSet`, `TreeStringSet::Node`, and `TreeStringSet::Iterator` to `treestringset.hpp` as described above. 
- **Add function stubs** for the `TreeStringSet`, `TreeStringSet::Node`, and `TreeStringSet::Iterator` public member functions as described above. 
- **Set up the testing structure** in `treestringset-test.cpp` as described above. 
- **Create a Makefile** as described above. 
- **Add to Github**. Your `treestringset.cpp`, `treestringset.hpp`, `treestringset-test.cpp`, and `Makefile` should all be in the top level of your Homework 6 repository. 

## Helpful Hints

* While there is no starter code this week, your code (and test) structure will be very similar to Homework 5. If you can't remember how to do something, we suggest that you look at your submission from last week. 

## Next Step

Move on to the next step of this assignment.

[[Part 2: TreeStringSet Constructors|Homework-06-Part-02-TreeStringSet-Constructors]]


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
Homework-06-Part-02-TreeStringSet-Constructors.md
