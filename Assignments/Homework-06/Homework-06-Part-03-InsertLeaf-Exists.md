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

* Inserting a value that already exists in the tree is undefined behavior.

* See [[Part 2|Homework-06-Part-02-TreeStringSet-Constructors]] for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through, and of what we're looking for in each.

* Remember to `git add` your new .jpg file so that we can see it!

* When writing tests, remember to add the appropriate `affirm`s to the `main` function in `treestringset-test.cpp`. 

## Next Step

Move on to the next step of this assignment.

[[Part 4: Print|Homework-06-Part-04-Print]]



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
