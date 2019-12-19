## Background

In this step, you will implement several member functions of the `TreeStringSet` class to analyze how balanced your trees are: 

* `showStatistics(...)`
* `averageDepth()`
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

* See [[Part 2|Homework-06-Part-02-TreeStringSet-Constructors]] for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through, and what we're looking for in each.

* Remember to `git add` your new .jpg file so that we can see it!

* When writing tests, remember to add the appropriate `affirm`s to the `main` function in `treestringset-test.cpp`. 

## Next Step

Move on to the next step of this assignment.

[[Part 8: Insert at Root|Homework-06-Part-08-Root-Insert]]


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