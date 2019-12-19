## Background

In this step, you will extend your `insert` functionality to allow for inserting randomly, simulating the behavior of a random tree. 

You should add a third conditional to your `insert` function to call a different private, helper member function if the tree's type is `RANDOMIZED`. 

In that private helper function, you will:

* Use the `get` member function of your tree object's `RandUInt32` object to generate a random number between 0 and the upper bound you deem appropriate. See [[Random Numbers in CS70|Random-Numbers-in-CS-70]] for details on using the `get` function with an instance of the `RandUInt32` class. 
* Use that number to determine whether to call `insertAtRoot` or to make a recursive call to your randomized insert function. Remember that the probability of inserting at root should be 1/(the current size of the subtree + 1). 

## To complete this part of the assignment

- **Plan** what the randomized version of `insert` should do. Upload your planning as `Planning/Part_09.jpg`.
- **Write tests** for the functions listed above. Add tests to `treestringset-test.cpp`. 
- **Implement** the functions listed above. Add the implementations to `treestringset.cpp`. 
- **Verify and run.** Run your test(s) on your `TreeStringSet` implementation and verify that they work and do not generate memory errors with `valgrind`.

## Helpful Hints

* See [[Part 2|Homework-06-Part-02-TreeStringSet-Constructors]] for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through and what we're looking for in each.

* Remember to `git add` your new .jpg file so that we can see it!

* When writing tests, remember to add the appropriate `affirm`s to the `main` function in `treestringset-test.cpp`. 

## Next Step

Move on to the next step of this assignment.

[[Part 10: Check Your Submission|Homework-06-Part-10-Check-Your-Submission]]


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
