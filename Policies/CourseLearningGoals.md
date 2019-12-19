# Style, Elegance & Simplicity

You should be able to

* Discuss the value of good style, including
   * The impact (if any) of good style on program and programmer efficiency
   * The perils of "leaving style for later"
* Relate the following concepts to programming style
   * Elegance 
   * Organization 
   * Consistency 
   * Idiom 
   * Correctness 
   * Extensibility
* Name two C++ indentation styles and explain their differences 
* Determine what aspects of a program require comments
* Place comments appropriately so that they are highly readable 
* Devise appropriate variable names, based on context
* Apply strategies to reduce code complexity and amount of coding (“laziness”) 
* Convert code to use idiomatic looping constructs
* Specify key design decisions and implementation ideas using pseudocode

# C++

## C++ vs. Java

You should be able to

* Contrast C++ and Java with respect to 
   * Terminology
   * Program layout (decomposition into source files)
   * Program safety
   * Language features, such as
      * Member initializers
      * Code and data outside classes
      * C preprocessor
      * Enumerated types
      * Templates
      * Explicit pointers
      * Explicit memory management
   * User community
* Port simple text-based Java applications to C++

## C++ Memory Model

You should be able to

* Contrast member initialization against assignment
* Describe and appropriately use . and ->
* Express the memory layout of a program diagrammatically
* Describe and apply C++ scoping rules for local variables
* Determine when objects are allocated on the stack, and when on the heap 
* Compare and contrast the heap and the stack
* Give a rationale for providing a stack as well as a heap
* Describe and apply **new** and **delete** for
   * Single objects
   * Arrays of objects
* Contrast and explain the rationale for both kinds of **new** / **delete** 
* Explain the benefits and risks of aliasing via pointers
* Describe and detect the following coding errors
   * Double deletion
   * Memory leaks
   * Dangling pointers
   * Null-pointer dereferences 
   * Pointer-to-object/pointer-to-array-of-object confusion
* Describe and use the `&`, `*`, and `[]` operators 
* Describe and use references
* Explain and contrast when it is appropriate to use each of the following techniques, and the lifetimes of the names and objects involved
   * Pass by value
   * Pass by constant reference 
   * Pass by reference
* Apply and explain pointer arithmetic
* Use and explain primitive arrays
* Contrast primitive arrays with the STL's `vector` type

## Basic C++ Object Programming

You should be able to

* Avoid duplicating code between a class's copy constructor and its assignment operator, and explain how such techniques work and when they are applicable
* Explain and apply the technique used to disable copy constructors and/or assignment operators

## C++ Language Features

You should be able to

* Use the "Inside Out Rule" to determine the types of variables
* Use the C preprocessor to include source lines from other files 
* Describe and employ overloading
   * With operators implemented inside the class
   * With operators implemented outside the class
* Describe and employ type conversion
* Describe `friend`ship, and determine when `friend`ship is appropriate
* Determine and describe when and where `const` should be used
* Resolve problems that may occur when `const` is used
* Determine when member functions and data should be declared `static`
* Define and implement iterators
* Specify iterator invalidation semantics, and explain and abide by the iterator invalidation rules for standard STL types
* Define and use templated functions and classes
* Explain why a different file organization is usually needed for definitions of templated functions and classes as compared to non-templated code
* Explicitly instantiate a class template

## Designing Classes

You should be able to

* Describe and employ encapsulation
* Determine which operations should be placed in the public interface 
* Specify the behavior of a class from a user's (interface) perspective 
* List and contrast strategies for handling errors
* Employ nested classes
* Employ inheritance
* Describe and apply the rules for substitutability
* Define and use abstract base classes
* Determine when member functions should be declared virtual 

# Computational Complexity

You should be able to

* Determine the statement(s) executed most in a code fragment
* Informally analyze code to determine its asymptotic behavior
* Determine and express the performance of code involving loops using ∑-notation 
* Determine and express the performance of recursive code using recurrence relations 
* Apply transformations to make code easier to analyze
* Improve algorithms to remove obvious inefficiencies
* Distinguish between worst-case, expected and amortized time
* Perform simple amortized-time analyses

# Program Development with Standard Unix Tools 

## UNIX Tools

You should be able to

* Navigate using the UNIX command line 
* Use `GitHub` for version control

##  Compiling

You should be able to

* Enumerate and explain the stages of compilation
* Use GNU-style compiler tools (i.e., `clang++`, `g++`) to create
   * An executable program from a single source file
   * An object-code file from a single source file
   * An assembly-code file from a single source file
   * An executable program from multiple-object code files
   * A list of the files a source file depends on
* Explain and create Makefiles that include
   * Necessary and sufficient description(s) of file dependencies 
   * Standard macro names (e.g, CXX)
   * Standard targets
* Describe and apply the algorithm used by make to rebuild files based on dependencies

## Debugging

You should be able to

* Describe and employ strategies for reducing the amount and difficulty of debugging work 
* Develop testing strategies
* Employ assert statements to catch errors

# Data Structures

## Arrays

You should be able to

* Describe the performance properties of arrays
* Determine whether an array is an appropriate data structure for a given problem 
* Describe, implement, & analyze a dynamic array
* Implement and analyze common array based algorithms, in particular:
   * Binary Search 
   * Quicksort 
   * Heapsort

## Stacks, Queues, Steques and Deques

You should be able to

* List the operations fundamental to stacks, queues, steques and deques 
* Suggest appropriate asymptotic complexity for these operations
* Determine when each data structure is an appropriate choice
* Implement stacks, queues, steques and deques (including an iterator that can traverse the structure ) using
   * A static array
   * A dynamic array
   * A linked list (doubly-linked for deques, singly-linked for the others)
   * A circular linked list (queues and steques only)
   * A linked list of fixed-size chunks

## General Lists

You should be able to

* Suggest operations for generalized singly-linked and doubly-linked lists 
* Contrast singly-linked and doubly-linked lists
* Implement (including an iterator that can traverse the structure)
   * Singly-linked lists
   * Circular singly-linked lists 
   * Doubly-linked lists 
   * Circular doubly-linked lists

## Associative Containers: Sets & Maps

You should be able to

* Explain and contrast sets and maps
* Suggest operations that a set or map class should support
* Enumerate and contrast potential representations for sets and maps

## Hash Tables

You should be able to

* Explain and implement the following hash-table representations, including deletion and assuming no upper limit on the number of items inserted
   * Separate chaining 
   * Linear probing 
   * Quadratic probing 
   * Double hashing
* Analyze the complexity of the above techniques for a “lightly loaded” hash table 
* Explain perfect hashing and contrast it with the above techniques
* Discuss the desirable properties in a hash function
* Relate hash-table problems to classical problems in probability theory (e.g., the birthday problem, the coupon-collector problem)
* Describe when and where prime numbers may be useful in providing hash tables

## General Trees

You should be able to

* Define and explain the following tree concepts: 
   * Height
   * Depth
   * Ancestors
   * Descendants
   * Path length
   * Pre-order, post-order, in-order, and level-order traversals 
   * Perfect binary trees
   * Complete binary trees
* Represent trees and other graphs using the following representations:
   * Bit matrix 
   * Adjacency list 
   * Dominance drawing 
   * Linked data structure
* Represent an arbitrary n-ary tree using a binary tree 

## Binary Search Trees

You should be able to

* Describe the order condition for a BST
* Describe and implement insertion and deletion in a BST
* Describe and implement finding the min and max values in a BST
* Explain the rationale for balancing BSTs, including when doing so is unnecessary
* Explain, apply and implement left and right rotations
* Explain and contrast normal double rotations and splay double rotations
* Implement root insetion in a binary tree
* Provide and explain high-level pseudocode for
   * Randomized binary search trees 
   * Splay trees
   * AVL trees
   * 2-3-4 trees
* Describe the implementation issues that arise in at least one of these approaches 
* Contrast the trade-offs and performance differences of each of the above approaches
* Explain the parallels between Red–Black trees 2-3-4 trees

## Heaps

You should be able to

* Distinguish between the heap and heap-ordered data structures
* State the heap-order and heap-structure conditions
* Explain how heaps can be represented as an array
* Explain and implement `insert` and `deleteMin` for a heap-ordered array 
* Contrast a min heap with a max heap
* Implement a priority queue using a heap
* Sort an array, in place by transforming it into a heap
