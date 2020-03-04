## Background

In this step, you will implement the following functions:

* `ostream& TreeStringSet::print(ostream& o)` 
* `ostream& operator<<(ostream& o, const TreeStringSet& t)`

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

See hint below. Please note: your print function should not print any newlines (or `std::endl`s)! Also, note that space after each comma.

Your `operator<<` function should call `print` on the given tree using the given `ostream`, then return that `ostream`.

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

* See [[Part 2|Homework-06-Part-02-TreeStringSet-Constructors]] for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through, and of what we're looking for in each.

* Remember to `git add` your new .jpg file so that we can see it!

* When writing tests, remember to add the appropriate `affirm`s to the `main` function in `treestringset-test.cpp`. 

## Next Step

Move on to the next step of this assignment.

[[Part 5: TreeStringSet::Iterator|Homework-06-Part-05-Iterator]]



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