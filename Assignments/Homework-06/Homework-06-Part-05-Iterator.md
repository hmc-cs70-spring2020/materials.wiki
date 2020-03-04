## Background

In this step, you will implement the `TreeStringSet::Iterator` class's member functions, as well as the iterator-related public member functions for the `TreeStringSet` class:

* The `TreeStringSet::Iterator` constructor(s), assignment operator, and destructor (either implemented by you or explicitly set to use the synthesized versions) 
* `TreeStringSet::Iterator::operator*()`
* `TreeStringSet::Iterator::operator++()`
* `TreeStringSet::Iterator::operator==(...)` and `TreeStringSet::Iterator::operator!=(...)`
* `TreeStringSet::Iterator::operator->()`

* `TreeStringSet::begin()`
* `TreeStringSet::end()`

While we're putting all of these functions into one step, we *strongly* encourage you to break the iterator into smaller pieces, and to step through planning, test writing, implementation, and verification for each smaller set of functions. For example, you might break them down into: 

* Constructors, assignment operator, destructor
* `begin()`
* `operator*` and `operator++`
* `operator==` and `operator!=`
* `end()` (using your implementation of `operator++` to guide your implementation of `end`)
* `operator->`(be sure to see hint below when you get to this part)

## Planning for the encoding of your Iterator

Writing an iterator for a non-linear data structure is bit more complicated than writing an iterator for a linear data structure like a linked list. In Homework 4, your iterator only needed to know which Element it was "at" in the linked list to have all of the information it needed to know where it should go next. That meant it only needed one data member: An `Element*` that stored the location of the `Element` it was "at." 

Since your tree `Node`s don't have pointers back to their parents, it won't always be possible for an iterator to use just the current `Node` to get to the "next" spot in the tree. In addition to keeping track of which `Node` it is "at", the iterator will *also* need to store a [`queue`](http://www.cplusplus.com/reference/queue/queue/) of `Node`s that it has passed but should go back to. 

A [`queue`](http://www.cplusplus.com/reference/queue/queue/) is a linear data structure that is included in the C++ standard library. To be able to use a [`queue`](http://www.cplusplus.com/reference/queue/queue/), you should `#include` the `<queue>` header. Once you have access to queue, you can define a data member that is a queue of whatever type of value you want to hold. For example, to declare a queue of `Node` pointers, you might write: 

```
    std::queue<Node*> pending_;
```

You can then use the `queue`'s [`push(...)`](http://www.cplusplus.com/reference/queue/queue/push/) and [`pop()`](http://www.cplusplus.com/reference/queue/queue/pop/) member functions to add and remove values, as described below. 

## The begin() Iterator

`begin()` should return an `Iterator` that is "at" the root node of the tree, and whose queue is empty. 

## Using Your Iterator's Queue

Your `Iterator` should do a level-order (aka breadth-first) traversal of your tree. That means it will visit the root, then all of the root's children (from left to right), then all of the root's grandchildren (from left to right), and so forth until it reaches the last leaf of the tree.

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
* Two default constructed iterators should also be equal (in order to comply with the most recent C++ standard).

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
Remember that `this` is a *pointer* to the object, so `*this` is an `Iterator` and `**this` is the result of dereferencing that iterator (returning the string to which it points).  Thus, `&(**this)` is the *address* of the string to which the iterator points.

Since we are giving you the definition for `operator->`, you don't need to test it separately (your tests for `operator*` should cover it).

* See [[Part 2|Homework-06-Part-02-TreeStringSet-Constructors]] for a reminder of the 4 steps (planning, writing tests, implementing, verifying) that you should go through, and of what we're looking for in each.

* Remember to `git add` your new .jpg file so that we can see it!

* When writing tests, remember to add the appropriate `affirms` to the `main` function in `treestringset-test.cpp`. 

## Next Step

Move on to the next step of this assignment.

[[Part 6: Tree (In)equality|Homework-06-Part-06-Tree-Equality]]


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