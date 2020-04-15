## Background
In this step, you'll begin your implementation of `ChunkyList` (yay!). Remember that you've been given the encodings for `ChunyString`, `Chunk` and `Iterator`, as well as the function stubs for the public interface. You may decide to add other member functions or data members. 

## To complete this part of the assignment
- **Implement `ChunkyList` fuctionality.** Implement the following `ChunkyString` functionality:
  - `Chunk` constructors
  - `ChunkyList` constructor
  - `begin`
  - `end`
  - `push_back`
  - `size`

  You should not need to do any rebalancing / rearranging of chunks to support these functions. Note that there are both `const` and non-`const` versions of `begin` and `end`. 

- **Implement `ChunkyList::Iterator` functionality.** Implement all the `ChunkyList::Iterator` functionality. 

## Helpful Hints

* Test as you go! You can always write new tests, or small programs, to help you debug.

* **Use the** `dump` **function!** We have provided a helpful debugging function in the starter code. The `dump` function will attempt to print out your chunky string one chunk at a time with chunk separators, so that you can see the chunk structure. Note that if your chunks get into a _weird unexpected_ state, the dump function might not always correctly print your chunky string, but this is still a very useful debugging tool. The function is explained in the comments of `chunkylist-private.hpp`. It also might not work until you implement some of the other basic functionality (like constructing a chunky string in the first place.)

<!-- * Make sure that the value for `utilization` is computed using floating-point division (and not integer division followed by conversion-to-double.) -->


* In past assignments, we've asked you to *always* explicitly declare when you want the compiler to synthesize a constructor for you using the `=default;` syntax. An exception to that is your templated `Iterator`'s copy constructor this week. If you use the `=default` syntax, the compiler won't understand when to synthesize a copy constructor and when to use the copy/parameterized constructor you're writing. The easiest (though not only) solution is to not say anything about the copy constructor for `Iterator` and let the compiler implicitly figure out when it should synthesize one and when it shouldn't. 

* You can add private helper member functions if you wish.

* Remember that your implementation should not depend on a specific value of `CHUNKSIZE`. **You can assume, however, that `CHUNKSIZE` is even if it makes your implementation simpler**. 

* If you need to access `CHUNKSIZE` from outside the `ChunkList` class, you can use the "scope resolution operator" like so: `ChunkList<ELEMENT>::CHUNKSIZE`.

* You may find it helpful to consult the public interface of [STL lists](http://www.cplusplus.com/reference/list/list/).

<!--
* The following [STL algorithms](http://www.cplusplus.com/reference/algorithm/) _may_ be useful:
  * `copy`
  * `copy_backward`
  * `advance`
  * `equal`
  * `lexicographical_compare`
  * `char_traits<char>::lt`
  * `back_inserter`
-->

<!-- * In C++, `char` is an integer type. That means, briefly, that it is possible for `char`s to be `signed` or `unsigned`. By default, characters will not get compared the way you think they should, even if you use a built-in function like `lexicographic_compare`. But there's good news! You can pass a function as one of the arguments to `lexicographic_compare` that tells it how to compare two values. In `chunkystring.hpp`, we've provided a function called `my_compare` that compares characters in the right way. You should use `my_compare` in your implementation instead o comparing `char`s with `<` directly. Note that this means we're making the implicit assumption that any type you use to fill in the `ELEMENT` type in a `ChunkyList` has a `my_compare` function available for it, so you should document this requirement in a comment at the top of the `ChunkyList` class definition in `chunkylist.hpp`. 
 -->

* If you choose to use STL algorithms, take care to use them *correctly*. Ask yourself, what *exactly* does this algorithm do?  Does it work the way I think it does?

* The `ChunkyList` header file declares the constructor: `ConstIterator(const Iterator& i);` This constructor builds a `ConstIterator` (`const_iterator`) out of an `Iterator` (`iterator`), which is a safe conversion. Be sure to implement this constructor. (Hint: STL `list`s are implemented so that you can treat *their* `iterator`s as `const_iterator`s.)

## Next Step

Move on to the next step of this assignment.

[[Part 5: Check Your Submission|Homework-08sp20-Part-05-Check-Your-Submission]]

## Table of Contents

[[Homework 8 Home Page|Homework-08-Writeup]]

1. [[Team Contract|Homework-08sp20-Part-01-Team-Contract]]
1. [[Design Component|Homework-08sp20-Part-02-Design-Component]]
1. [[Testing and Building Component|Homework-08sp20-Part-03-Testing-And-Building-Component]]
1. [[Implementation Component|Homework-08sp20-Part-04-Implementation-Component]]
1. [[Check Your Submission|Homework-08sp20-Part-05-Check-Your-Submission]]