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

* See [[Part 2|Homework-06-Part-02-TreeStringSet-Constructors]] for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through, and of what we're looking for in each.

* Remember to `git add` your new .jpg file so that we can see it!

* When writing tests, remember to add the appropriate `affirm`s to the `main` function in `treestringset-test.cpp`. 

## Next Step

Move on to the next step of this assignment.

[[Part 9: Randomized Insert|Homework-06-Part-09-Randomized-Insert]]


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
