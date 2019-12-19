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

* See [[Part 2|Homework-06-Part-02-TreeStringSet-Constructors]] for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through, and of what we're looking for in each.

* Remember to `git add` your new .jpg file so that we can see it!

* When writing tests, remember to add the appropriate `affirms` to the `main` function in `treestringset-test.cpp`. 

## Next Step

Move on to the next step of this assignment.

[[Part 7: Tree Statistics|Homework-06-Part-07-Tree-Statistics]]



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
