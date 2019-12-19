# Homework 6: Randomized Trees

## Quick Start

* Due date: October 30, 2019 at 11:59pm
* Get the [starter code](https://classroom.github.com/g/2lm2JH0c) from Github Classroom
* Get the latest Docker image for this assignment:

```
docker pull harveymudd/cs70-student:fall2019
```

## Overview

This week, you’ll implement a randomized tree (a special type of balanced search tree!), along with its iterator.

## Learning Goals: 

In this assignment, you will practice...

* Implementing a self-balancing binary search tree
* Implementing an iterator for a non-linear data sttructure

## Reading

Before starting this assignment, be sure to read:

* The Homework-06-TreeStringSet-Specification for your `TreeStringSet` and `TreeStringSet::Iterator` classes. **This document describes the interface of the data structures that you'll be implementing.**

You may also want to review Sections 7.1-7.5, Section 8.3, and Sections 9.1-9.3 of the [*C++ Primer, 5th Edition*](https://learning.oreilly.com/library/view/c-primer-fifth/9780133053043/).


## Grading

Your submission will be graded as follows: 

* Planning (Completeness, not Correctness): 8 Points
* Repository Status (Code compiles, Correct files submitted, no cpplint errors): 15
* **New**: Submission on Gradescope has Both Names: 2 Points
* Coding Style: 20 Points
* Writing Tests: 25 Points
* Implementation Correctness: 30 Points



## Part 01: Stubs and Interface

This week's assignment doesn't include any starter code, so you need to create and outline the class definitions yourself. In this step, you should: 

## Create Placeholder Files

You will be submitting four code files for your homework this week: 

* treestringset.cpp
* treestringset.hpp
* treestringset-test.cpp
* Makefile

You should create placeholder (empty) files for each of them now. 

## Define class interfaces

In `treestringset.hpp`, define the interface for the `TreeStringSet`, `TreeStringSet::Iterator`, and `TreeStringSet::Node` classes. Use the [Specification](Homework-06-TreeStringSet-Specification) to identify the names of the public member functions for each class, as well as the `using` statements that your `Iterator` class will need to include. 

## Create stubs for public member functions

For each of the public member functions of the `TreeStringSet`, `TreeStringSet::Iterator`, and `TreeStringSet::Node` classes, create a function *stub* in `treestringset.cpp`. Remember that a function *stub* will have the right signature (parameter and return types), and will return something of the correct type -- but it will not do any of the work to implement the function *correctly* yet! We will walk through implementing each of the member functions in later steps of this assignment. 

## Create the main() function for testing

Set up your `treestringset-test.cpp` file with the right includes and a `main()` function that is ready to call and summarize the tests that you will write in later steps. 

## Create a Makefile

Running "make" should generate an executable called `treestringset-test`. 

At this point, you should be able to compile your code using `make` but you may generate some warnings, which will be fixed later. As long as you do not get compiler **errors**, you should be able to move on to the next step.

## To complete this part of the assignment

- **Add the interface** for `TreeStringSet`, `TreeStringSet::Node`, and `TreeStringSet::Iterator` to `treestringset.hpp` as described above. 
- **Add function stubs** for the `TreeStringSet`, `TreeStringSet::Node`, and `TreeStringSet::Iterator` public member functions as described above. 
- **Set up the testing structure** in `treestringset-test.cpp` as described above. 
- **Create a Makefile** as described above. 
- **Add to Github**. Your `treestringset.cpp`, `treestringset.hpp`, `treestringset-test.cpp`, and `Makefile` should all be in the top level of your Homework 6 repository. 

## Helpful Hints

* While there is no starter code this week, your code (and test) structure will be very similar to Homework 5. If you can't remember how to do something, we suggest that you look at your submission from last week. 

## Part 02: TreeStringSet Constructors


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

C++ makes it harder than we think it *should* be to work with random numbers in a way that is both safe and correct. Because random number generation is not the primary focus of this assignment, we're providing a CS70-specific class that makes it easier to generate random numbers. You will want to initialize an instance of the `RandUInt32` class in each of your `TreeStringSet` constructors; see the Random Numbers in CS70 wiki page for a description of how to do that. 

## To complete this part of the assignment

- **Plan**  what each of the functions listed above should do. Upload your planning image as `Planning/Part_02.jpg`. 
- **Write tests.** Add test(s) to `treestringset-test.cpp` to test the functions listed above. 
- **Implement code.** Add the implementation of the functions listed above to `treestringset.cpp`.
- **Run and verify.** Run your test(s) on your `TreeStringSet` implementation and verify that they work and that you do not get memory errors from `valgrind`.

## Helpful Hints

* Remember to `add` your new image file to your repository so that we can see it!

* Remember that your tests will have the following structure:
   * Create a TestingLogger object.
   * Set up any objects/steps needed to get to the condition you want to test.
   * Use one or more `affirm`s to check state.
   * Return a summary of the `TestingLogger`'s state.

## Part 03: Insert at Leaf and Exists


## Background

In this step, you will implement the following member function(s) of the `TreeStringSet` class:

* `insert(...)` (for `LEAF` type trees only)
* `exists(...)`

## To complete this part of the assignment

- **Plan** what the functions listed above should do. Upload your planning as `Planning/Part_03.jpg`.
- **Write tests** for the functions listed above. Add tests to `treestringset-test.cpp`. 
- **Implement** the functions listed above. Add the implementations to `treestringset.cpp`. 
- **Verify and run.** Run your test(s) on your `TreeStringSet` implementation and verify that they work and do not produce `valgrind` errors.

## Helpful Hints

* We recommend that your `insert` function have an `if` statement checking the type of the current tree. If the tree's type is `LEAF`, then it should call a private helper function, e.g. `insertAtLeafNode`. That private helper function should do the work of inserting the new value into your tree. We recommend a recursive implementation as discussed in class that traverses from top to bottom to add a new leafe node holding the desired value. 

* See Part 2 TreeStringSet Constructors for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through, and of what we're looking for in each.

* Remember to `git add` your new .jpg file so that we can see it!

* When writing tests, remember to add the appropriate `affirm`s to the `main` function in `treestringset-test.cpp`. 

## Part 04: Print

## Background

In this step, you will implement the following functions:

* `TreeStringSet::print()` 
* `ostream<<(const TreeStringSet& t, ostream& o)`

Your print function should write your tree to the provided ostream (output stream) using the following algorithm:

```
to print a (sub)tree:
if the tree is empty, print "-"
otherwise:
    print the size of the tree (as stored in the root node)
    print ":("
    print left subtree
    print ", "
    print value stored at root of this (sub)tree
    print ", "
    print right subtree
    print ")"
```

Please note: your print function should not print any newlines (or `std::endl`s)!

## To complete this part of the assignment

- **Plan** what the functions listed above should do. Upload your planning as `Planning/Part_04.jpg`.
- **Write tests** for the functions listed above. Add tests to `treestringset-test.cpp`. 
- **Implement** the functions listed above. Add the implementations to `treestringset.cpp`. 
- **Verify and run.** Run your test(s) on your `TreeStringSet` implementation and verify that they work. 

## Helpful Hints

* To test your `print` function, we suggest making use of the `stringstream` class. A `stringstream` acts like any other `ostream` object, but can be used like a `string` in your code. 

To use `stringstream` objects, you need to `#include` the `<sstream>` library. 

To write to a `stringstream` object, you will write code like: 

```
TreeStringSet tree;
stringstream ss;
ss << tree;
```

You can then convert the `stringstream` object to a `string` with its `str()` member function: 

```
std::string expected = "-";
affirm(ss.str() == expected);
```

* See Part 2 TreeStringSet Constructors for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through, and of what we're looking for in each.

* Remember to `git add` your new .jpg file so that we can see it!

* When writing tests, remember to add the appropriate `affirm`s to the `main` function in `treestringset-test.cpp`. 

## Part 05: TreeStringSet::Iterator

## Background

In this step, you will implement the `TreeStringSet::Iterator` class's member functions, as well as the iterator-related public member functions for the `TreeStringSet` class:

* The `TreeStringSet::Iterator` constructor(s), assignment operator, and destructor (either implemented by you or explicitly set to use the synthesized versions) 
* `TreeStringSet::Iterator::operator*()`
* `TreeStringSet::Iterator::operator++()`
* `TreeStringSet::Iterator::operator==(...)` and `TreeStringSet::Iterator::operator!=(...)`
* `TreeStringSet::Iterator::opeartor->()`

* `TreeStringSet::begin()`
* `TreeStringSet::end()`

While we're putting all of these functions into one step, we *strongly* encourage you to break the iterator into smaller pieces, and to step through planning, test writing, implementation, and verification for each smaller set of functions. For example, you might break them down into: 

* Constructors, assignment operator, destructor
* `begin()`
* `operator*` and `operator++`
* `operator==` and `operator!=`
* `end()` (using your implementation of `operator++` to guide your implementation of `end`)
* `operator->`

## Planning for the encoding of your Iterator

Writing an iterator for a non-linear data structure is bit more complicated than writing an iterator for a linear data structure like a linked list. In Homework 4, your iterator only needed to know which Element it was "at" in the linked list to have all of the information it needed to know where it should go next. That meant it only needed one data member: An `Element*` that stored the location of the `Element` it was "at." 

Since your tree `Node`s don't have pointers back to their parents, it won't always be possible for an iterator to use just the current `Node` to get to the "next" spot in the tree. In addition to keeping track of which `Node` it is "at", the iterator will *also* need to store a [`queue`](http://www.cplusplus.com/reference/queue/queue/) of `Node`s that it has passed, and that it should go back to. 

A [`queue`](http://www.cplusplus.com/reference/queue/queue/) is a linear data structure that is included in the C++ standard library. To be able to use a [`queue`](http://www.cplusplus.com/reference/queue/queue/), you should `#include` the `<queue>` header. Once you have access to queue, you can define a data member that is a queue of whatever type of value you want to hold. For example, to declare a queue of `Node` pointers, you might write: 

```
    std::queue<Node*> pending_;
```

You can then use the `queue`'s [`push(...)`](http://www.cplusplus.com/reference/queue/queue/push/) and [`pop()`](http://www.cplusplus.com/reference/queue/queue/pop/) member functions to add and remove values. 

## The begin() Iterator

`begin()` should return an `Iterator` that is "at" the root node of the tree, and whose queue is empty. 

## Using Your Iterator's Queue

Your `Iterator` should do a level-order traversal of your tree. That means it will visit the root, then all of the root's children (from left to right), then all of the root's grandchildren (from left to right), and so forth until it reaches the last leaf of the tree.

Before your iterator can move down to the left subtree of a given node, it should store a pointer to the right subtree in its queue of `pending_` trees that it needs to visit. In practice, this will look like: 

```
if the left subtree is not empty:
    add the left subtree to the queue
if the right subtree is not empty:
    add the right subtree to the queue
if there is anything in the queue:
    pop the front value from the queue
```

### Comparing two Iterators

* Two iterators should be equal only if they are "at" the same `Node` *and* they have the same queue of `Node*`s left to visit. 

You can test if two queues are the same (`==`) using the [overloaded `operator==` comparator](http://www.cplusplus.com/reference/queue/queue/operators/).

### The end() Iterator

You should implement `operator++` first, and determine what an instance of your `Iterator` class will look like if it steps one past the last `Node` in your tree. Then implement `end()` so that it returns an iterator that is equal to the iterator that walked past the last value in your tree. 


## To complete this part of the assignment

- **Plan** what the functions listed above should do. Upload your planning as `Planning/Part_05.jpg`.
- **Write tests** for the functions listed above. Add tests to `treestringset-test.cpp`. 
- **Implement** the functions listed above. Add the implementations to `treestringset.cpp`. 
- **Verify and run.** Run your test(s) on your `TreeStringSet` implementation and verify that they work. 

## Helpful Hints

* Your `operator->` operator should return a pointer to a `string`. Once your `operator*` is working, you can define `operator->` as: 

```
TreeStringSet::Iterator::pointer TreeStringSet::Iterator::operator->() const {
  return &(**this);
}
```


* See Part 2 TreeStringSet Constructors for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through, and of what we're looking for in each.

* Remember to `git add` your new .jpg file so that we can see it!

* When writing tests, remember to add the appropriate `affirms` to the `main` function in `treestringset-test.cpp`. 

## Part 06: Tree (In)equality

## Background

In this step, you will implement the following member functions of the `TreeStringSet` class: 

* `operator==`
* `operator!=`

We will define two `TreeStringSet` objects to be equal if they contain the same values *regardless of order*. 

To compare two trees, note that: 

* If they have different sizes, they're definitely not equal. 
* If they have the same size, we can assume that all of the values are unique. That means we can iterate through *one* of the trees, and use `exists()` to check if each of the values in that tree is also in the other tree. 

Note that this is not a particularly *efficient* implementation of `operator==`. Implementing this function efficiently would require a different iterator behavior than we're asking you to implement, though, and so we'll just ignore the complexity of this function for this week. 

## To complete this part of the assignment

- **Plan** what the functions listed above should do. Upload your planning as `Planning/Part_06.jpg`.
- **Write tests** for the functions listed above. Add tests to `treestringset-test.cpp`. 
- **Implement** the functions listed above. Add the implementations to `treestringset.cpp`. 
- **Verify and run.** Run your test(s) on your `TreeStringSet` implementation and verify that they work and do not generate memory errors with `valgrind`.

## Helpful Hints

* See Part 2 TreeStringSet Constructors for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through, and of what we're looking for in each.

* Remember to `git add` your new .jpg file so that we can see it!

* When writing tests, remember to add the appropriate `affirms` to the `main` function in `treestringset-test.cpp`. 

## Part 07: Tree Statistics

## Background

In this step, you will implement several member functions of the `TreeStringSet` class to analyze how balanced your trees are: 

* `showStatistics(...)`
* `averageNodeDepth()`
* `height()`

The `showStatistics` member function should summarize the structural properties of a `TreeStringSet` object: 

```
S nodes, height H, average depth D
```

Where `S` is the number of nodes in the tree, `H` is the tree's height, and `D` is the average depth of the nodes in the tree. **If a tree doesn't have any nodes, then its average depth should be 0.** At the end of the line of text, `showStatistics` should write a newline (`std::endl`) character.

You have already implemented a function to get the `size` of a tree, and in this part of the assignment you will implement functions to get the `height` and `averageNodeDepth` of a tree. Both of those functions (and, consequently, `showStatistics`) can take O(N) time. 


## To complete this part of the assignment

- **Plan** what the functions listed above should do. Upload your planning as `Planning/Part_07.jpg`.
- **Write tests** for the functions listed above. Add tests to `treestringset-test.cpp`. 
- **Implement** the functions listed above. Add the implementations to `treestringset.cpp`. 
- **Verify and run.** Run your test(s) on your `TreeStringSet` implementation and verify that they work and do not generate memory errors with `valgrind`.

## Helpful Hints

* The *depth* of a node is the distance from the root to that node. The root of a tree has a depth of `0`, its children each have a depth of `1`, and its grandchildren each have a depth of `2`. 

* See Part 2 TreeStringSet Constructors for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through, and what we're looking for in each.

* Remember to `git add` your new .jpg file so that we can see it!

* When writing tests, remember to add the appropriate `affirm`s to the `main` function in `treestringset-test.cpp`. 

## Part 08: Insert at Root

## Background

In this step, you will extend your `insert` functionality to allow for inserting at the `ROOT` of a tree. 

You should add a second conditional to your `insert` function to call a different private, helper member function if the tree's type is `ROOT`. 

In that private helper function, you will implement the recursive insert-at-root behavior that we described in class. You should create helper functions for left- and right-rotations to support that behavior. 

In addition to the functionality we worked through in class, your rotation functions will need to update the `size` of the subtrees rooted at each of the Nodes involved in the rotation. Just like rotation is a constant time operation, requiring only pointer manipulation local to the nodes being rotated, you should also be able to do a constant time update of the size of a tree by doing a few computations local to the nodes being rotated.

## To complete this part of the assignment

- **Plan** what the root version of `insert` should do, including the behavior of each of the rotation functions. Upload your planning as `Planning/Part_08.jpg`.
- **Write tests** for the functions listed above. Add tests to `treestringset-test.cpp`. 
- **Implement** the functions listed above. Add the implementations to `treestringset.cpp`. 
- **Verify and run.** Run your test(s) on your `TreeStringSet` implementation and verify that they work and do not generate memory errors with `valgrind`. 

## Helpful Hints

* Updating the size of trees during a rotation is by far the easiest place to make errors, so plan carefully! In particular, empty subtrees are be represented by `nullptr` rather than a node and so empty subtrees don't have a `size_` value. If there is any chance a pointer might be null, you need to include an if statement to check whether it is non-null before you ask for the `size_` of the node being pointed to.

* See Part 2 TreeStringSet Constructors for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through, and of what we're looking for in each.

* Remember to `git add` your new .jpg file so that we can see it!

* When writing tests, remember to add the appropriate `affirm`s to the `main` function in `treestringset-test.cpp`. 

## Part 09: Randomized Insert

## Background

In this step, you will extend your `insert` functionality to allow for inserting randomly, simulating the behavior of a random tree. 

You should add a second conditional to your `insert` function to call a different private, helper member function if the tree's type is `RANDOMIZED`. 

In that private helper function, you will:

* Use the `get` member function of your tree object's `RandUInt32` object to generate a random number between 0 and (size of the tree - 1). See Random Numbers in CS70 for details on using the `get` function with an instance of the `RandUInt32` class. 
* Use that number to determine whether to call `insertAtRoot` or to make a recursive call to your randomized insert function. Remember that the probability of inserting at root should be 1/(the current size of the subtree + 1). 

## To complete this part of the assignment

- **Plan** what the randomized version of `insert` should do. Upload your planning as `Planning/Part_09.jpg`.
- **Write tests** for the functions listed above. Add tests to `treestringset-test.cpp`. 
- **Implement** the functions listed above. Add the implementations to `treestringset.cpp`. 
- **Verify and run.** Run your test(s) on your `TreeStringSet` implementation and verify that they work and do not generate memory errors with `valgrind`.

## Helpful Hints

* Updating the size of trees during a rotation is by far the easiest place to make errors, so plan carefully! In particular, empty subtrees are represented by `nullptr` rather than a node and so empty subtrees don't have a `size_` value. If there is any chance a pointer might be null, you need to include an if statement to check whether it is non-null before you ask for the `size_` of the node being pointed to.

* See Part 2 TreeStringSet Constructors for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through and what we're looking for in each.

* Remember to `git add` your new .jpg file so that we can see it!

* When writing tests, remember to add the appropriate `affirm`s to the `main` function in `treestringset-test.cpp`. 

## Part 10: Check Your Submission


## Background

After all of the work you've done, it's important to make sure that your submission is in good shape and that you won't lose points for silly things.

## To complete this part of the assignment

- **Check your style**. Run `cpplint` on your .cpp file, and fix any remaining problems.

- **Check your idioms**.  Make sure that your code follows all of the CS70 idioms.

- **Turn in code that compiles**. Confirm that your code compiles in the docker image with no errors or warnings or memory errors from `valgrind`. (Re-run `cpplint` if you made changes.)

- **Submit all required files**. Run `git status` or check the status of your code in the VS Code interface. Review the output to make sure that there aren't any modified files in your local working copy that haven't been committed/pushed.

- **Don't submit unneccessary files**. Run `git ls-files` or check the status of your code in the VS Code Interface. Confirm that the list of files being tracked by git look reasonable, i.e., that no superfluous files (compiled machine code, MacOS .DS_STORE files, etc.) have been accidentally added to the repository.

- **Turn in your work**. Submit your code on [Gradescope](https://www.gradescope.com) by navigating to the submission page for this assignment and uploading files from your GitHub repository.

- **Check your results**. Gradescope will provide feedback on your code. If there are any errors indicated, you are encouraged to fix your code and resubmit. You may submit as many times as you like. 

- **Add your partner on Gradescope**. Make sure that both members of your team are listed on your final Gradescope submission. 

## Helpful Hints

* For more details on uploading files to Gradescope from GitHub, check out the tutorial on the course Wiki page, Submitting GitHub Repositories via Gradescope.


* We've been asking you to format your code according to the Google style guidelines as interpreted by the cpplint tool, because we want believe it is valuable to practice writing code in a particular (known, readable) convention.

By now you should all have a pretty good idea how to lay our your code in that convention, so it's time to mention that there is a shortcut that you can use to fix many minor errors in a single step. Specifically, the clang-format command:

`clang-format -i -style=Google *.cpp *.hpp`

will try to change your .cpp and .hpp files to better match the Google coding style convention. 

clang-format won't fix all cpplint errors. If you need to `#include` another header, or need to add the `explicit` keyword in front of the declaration of a single-argument constructor, you'll have to do that manually. But it does handle lots of common cases such as curly braces or too much/not enough whitespace.

Note: Don't take this as an excuse to write ugly code, and then hope that `clang-format` will make it readable!  But nobody writes perfect code even when trying to match a particular convention; this is just to catch the small oversights that inevitably arise.

