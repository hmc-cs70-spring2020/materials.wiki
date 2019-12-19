## Overview
This file describes the interfaces and encodings for the `IntList` and `IntList::Iterator` classes.
Your implementation must support all the elements of the interfaces, and they must have the specified complexity.
You may not change the names of anything in the interfaces, nor may you change the encodings.
However, you are free (and encouraged!) to add private, helper member functions.

The provided code already contains declarations for the interfaces and encodings.

## `IntList` Interface

Your linked-list class must be named `IntList` and must support the following operations:

- A default constructor that creates an empty list.
- A copy constructor that copies all the integer values into a new list.
- An assignment operator.†
- A destructor.
- A swap operation.†
- An O(1) `push_front` function that inserts a single integer at the head of the list.
- An O(1) `pop_front` function that removes and returns a single integer from the head of a non-empty list.
- An O(1) `push_back` function that inserts a single integer at the tail of the list.
- An O(1) `size` function returning the number of elements in the list. †
- An O(1) `empty` function returning `true` if the list is empty.
- An equality test (`operator==`).
- An inequality test (`operator!=`). †
- A `using` statement, defining the type `iterator`. †
- A `begin` function that returns an iterator that refers to the start of the list.
- An `end` function that returns an invalid/past-the-end
  iterator. Note: it is undefined behavior to dereference `end()`. We
  will make life easier for ourselves and the users of our `IntList`
  class by having a failed `affirm` if we try to dereference `end()`.
- A O(1) `insert_after` function that inserts a single integer after
  the position indicated by a given iterator. For this member
  function, you should have a failed `affirm` if the list is empty or
  the iterator is `end()`.

† These functions have been implemented for you; you don't need to modify them.

## `IntList::Iterator` Interface
The `IntList::Iterator` class must provide at least the following operations:

- A default constructor. The resulting iterator doesn't have to be valid (i.e., referring to anything), just overwritable via assignment. †
- A copy constructor (either written or intentionally chosen as the default copy constructor).  †
- An assignment operator (either written or intentionally chosen as the default copy constructor).  †
- A destructor (either written or intentionally chosen as the default copy constructor).  †
- An equality test (`operator==`) and an inequality test (`operator!=`). When comparing two iterators, we can assume that the iterators refer to the same `IntList` object. We therefore only need to check that the iterators are also refering to the same element.
- A preincrement operator (`operator++`)
- An `operator*` that returns an `int&` (so that the integer in the current position can be modified if necessary)
- An `operator->` that returns an `int*` (so that the `IntList` class can use `->` arrow notation). †

It should also be an STL-friendly iterator, which means the class must include appropriate type definitions (see the header file for details).

† These functions have been implemented for you; you don't need to modify them.

## `IntList` Encoding

The `IntList` data structure is similar to a linked list. The `IntList` object will be relatively small, and all the data will be in objects of class `IntList::Element` on the heap.
The `IntList` object will contain pointers to the first and last data element (if any), and a count of the object's size.
These extensions let the class provide efficient `push_back` and `size` operations.

(In the following images, the letter m refers to a **m**emory address. In the same way that we have been writing things like s2 for a stack address and h73 for a heap address, we will write m19 for an arbitrary memory address.)

An empty `IntList`:

[[/Assignments/Homework-05/emptyIntList.png]]

A nonempty `IntList`:

[[/Assignments/Homework-05/nonemptyIntList.png]]

## `IntList::Iterator` encoding

The list's iterator provides a way to access an element of a list, and it is encoded as a pointer to an Element.

An iterator that refers to the third element of a list:

[[/Assignments/Homework-05/iterator.png]]