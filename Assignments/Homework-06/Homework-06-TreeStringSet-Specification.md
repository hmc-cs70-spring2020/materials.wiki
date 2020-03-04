
# Overview

This file describes the interface and encodings for the `TreeStringSet` and `TreeStringSet::Iterator` classes. An instance of `TreeStringSet` will store `string` values in a binary search tree. Recall that the type `std::string` is included with `#include <string>`.

Your class will support three different types of BSTs, which will differ in the way that new values are inserted into the tree. As we did with the `Train` class in Homework 4, we define the different behaviors with an `enum` *declared before your class declaration*: 

```
enum treetype { LEAF, ROOT, RANDOMIZED };
```

A `LEAF` tree will always insert new values at a leaf. A `ROOT` tree will always insert new values at the root. A `RANDOMIZED` tree will simulate a random tree by sometimes inserting at the root, and sometimes inserting in a subtree. 

Each `TreeStringSet` object will keep track of its type as one of its data members. 

Your implementation must support all the elements of the interfaces, and they must have the specified complexity. You may not change the names of anything in the interfaces, nor may you change the encodings. However, you are free (and encouraged!) to add private, helper member functions.

# `TreeStringSet` Interface

Your tree class must be named `TreeStringSet` and must support the following operations:

* A parameterized constructor that takes one argument: a `treetype` (`LEAF`, `ROOT`, or `RANDOMIZED`)
* A parameterized constuctor that takes two arguments: a `treetype` (`LEAF`, `ROOT`, or `RANDOMIZED`) and a `size_t` that wll be used to seed a random number generator. 
* A destructor
* The default and copy constructors should be disabled. 
* The assignment operator should be disabled. 

* A `const`, O(1) `size` member function that returns the number of values in the `TreeStringSet` as a `size_t`. 
* An, O(height) `insert` member function that takes a `string` by **constant reference** and doesn't return anything. 
* A `const`, O(height) `exists` member function that takes a `string` by **constant reference** and returns a `bool`. 
* A `const` member function called `height` that returns an `int`. 
* An `const` member function called `averageDepth` member function that returns a `double`. 
* Definitions of the `const` `operator==` and `operator!=` that return `bools`. We'll use a simple definition of tree equality: two trees are equal if they contain the same values, regardless of order. 
* A `const` member function called `print` that takes an `ostream&` and returns an `ostream&`. 
* A `const` member function called `showStatistics` that takes an `ostream&` and returns an `ostream&`. 

* A `const` member function called `begin` that returns an `iterator` that is "at" the root of the tree. 
* A `const` member function called `end` that returns an `iterator` that is invalid/past-the-end of the tree. 

You will likely want to define additional private member functions (e.g., recursive helper functions that work on `Node*`s), but since those are not part of the interface, they are not included in this specification. 

# `TreeStringSet` encoding

We will not test the private encoding of your `TreeStringSet`, but we recommend the following data members: 

* A `Node*` that stores the location of the tree's root
* A `treetype` that stores the type of insert used by your tree: `LEAF`, `ROOT`, or `RANDOMIZED`.
* A `RandUInt32` that stores an instance of the Random Number Generator class we're providing for you. 

...where `RandUInt32` is a class we're providing to make it easier to work with random numbers in C++. It is available in the Docker image when you include `<cs70/randuint32.hpp>`. See the [[Random Numbers in CS70 Wiki Page|Random-Numbers-in-CS-70]] to learn more. 

## Node Class

Inside of your `TreeStringSet` class, we recommend that you define a `Node` class or struct with the following interface: 

* A parameterized constructor that takes one argument: a `string`. 
* The default constructor, copy constructor, and assignment operator should be disabled. 
* A destructor, either written by you or explicitly defined to be the `=default` destructor that is synthesized by the compiler. 

You will likely want to define additional private member functions, but since those are not part of the interface, they are not included in this specification. 

# `TreeStringSet::Iterator` interface

The `TreeStringSet`'s  `Iterator` class should provide at least the following operations: 

* A default constructor (either written or intentionally chosen as the synthesized default constructor).
* A copy constructor (either written or intentionally chosen as the synthesized copy constructor). 
* An assignment operator (either written or intentionally chosen as the synthesized assignment operator).
* A destructor (either written or intentionally chosen as the synthesized destructor)

* A `const` member function called `operator*` that returns a `string&`. 
* A pre-increment operator (`operator++`) that returns an `Iterator&`. 
* A `const` equality test (`operator==`) and an inequality test (`operator!=`) which each return a `bool`. When comparing two iterators, we can assume that the iterators refer to the same `TreeStringSet` object. We therefore only need to check that the iterators are also at the same point in their traversal of the tree. 
* A `const` member function called `operator->` that returns a `string*` (so that the `Iterator` class can use `->` arrow notation). 

Your `TreeStringSet` will hold `string`s, so your `Iterator` should define the following values to interface nicely with the Standard Template Library: 



```
using value_type = std::string;
using reference = value_type&;
using pointer = value_type*;
using iterator_category = std::forward_iterator_tag;
````

Be sure that you use these values appropriately in your Iterator interface.  For example, `Iterator::operator*` should return a `reference`, and `Iterator::operator->` should return a `pointer`. Update the return type for `Iterator` member functions to use these values.

You will likely want to define additional private member functions, but since those are not part of the interface, they are not included in this specification. 

# Top-Level Functions

You should also provide a top-level (not-member) `operator<<` that defines how to print a `TreeStringSet`. It takes as arguments an `ostream&` and a `const TreeStringSet&`; it returns an `ostream&`. That operator will call the public `print` member function of the `TreeStringSet` class. 