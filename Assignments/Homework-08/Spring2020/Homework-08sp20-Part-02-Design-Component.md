## Background

In this step, you and your partner should discuss the pseudocode you wrote last week. What are the design differences and pros/cons of each? How will you use both sets of pseudocode in your implementation this week? For example, you may decide to mostly use one or the other, combine them, or even start with completely new ideas.


This week, we've given you several starter files: 

* `chunkylist.hpp`, which defines the elements you need so that the `ChunkyList` class and its iterator play nice with the functions in the Standard Template Library (STL). This file also defines both const and non-const flavors of iterators (`iterator`/`Iterator` and `const_iterator`/`ConstIterator`). 

* `chunkystring.hpp`, which defines `ChunkyString` to be a specific instantiation of `ChunkyList` where the `ELEMENT` is a `char`. This file also defined a `mycompare` function that you might find useful if you choose to use a STL function like `lexicographic_compare` in your implementation in the next assignment. Note the encoding for `ChunkyString::Iterator`. 

* `chunkylist-private.hpp`, which contains stubs of all of the required functions in the `ChunkyList` and `ChunkyList::Iterator` interfaces. 

* A `Makefile` that should let you compile against your tests in step 3. 


## To complete this part of the assignment

- **Discuss design** Discuss the design of the `ChunkyString` implementation you will work on this week.

- **Look over `ChunkyList`.** Look over the provided header files. Ask questions on Piazza if there is anything in the header file that is not clear. 



<!-- I don't think these hints are necessary for spring 2020 
## Helpful Hints

As you choose a design to start with, think about which approach(es) will make your implementation straightforward this week *and* next week. In particular:

* Follow the *simple and obviously correct* mantra. That means you should:
  * Solve problems in the general case where possible, even if there is a special case that could be done more efficiently.  If your code does a constant amount (or constant factor) of "needless work", you may decide that overhead isn't significant.  (Often human beings are *wrong* about these kinds of low-level efficiency anyway; "optimizing" some special case can actually make code run more *slowly*.)
  * Leverage your existing code (i.e., use an already-written member function in writing a related member function). [**Note:** If some part of your implementation depends on `insert` or `erase`, you'll unfortunately need to redesign that part. But hold on to the design for the next assignment!]
 
* Thinking before you code is a good idea.  You *can* come and talk to us about your ideas.  If you do, you'll probably be glad you did.
-->
## Next Step

Move on to the next step of this assignment.

[[Part 3: Testing and Building Component|Homework-08sp20-Part-03-Testing-And-Building-Component]]


## Table of Contents

[[Homework 8 Home Page|Homework-08-Writeup]]

1. [[Team Contract|Homework-08sp20-Part-01-Team-Contract]]
1. [[Design Component|Homework-08sp20-Part-02-Design-Component]]
1. [[Testing and Building Component|Homework-08sp20-Part-03-Testing-And-Building-Component]]
1. [[Implementation Component|Homework-08sp20-Part-04-Implementation-Component]]
1. [[Check Your Submission|Homework-08sp20-Part-05-Check-Your-Submission]]
