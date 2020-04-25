## Background

In this step, you will finish the last part of your ChunkyList implementation (you won't be implementing `insert`, `erase`, or `print`).

IMPORTANT: you need to add an implementation of `print`. You can use this:
```c++
template <typename ELEMENT>
std::ostream& ChunkyList<ELEMENT>::print(std::ostream& out) const {
 for (const Chunk& chunk : chunks_) {
    for (size_t i = 0; i < chunk.length_; ++i) {
      out << chunk.elements_[i];
    }
 }
 return out;
}
```


## Tasks

- **Implement** each of

  - `operator==` and `operator!=`
  - `operator+=`
  - `operator<`

## Helpful Hints

* Hints from [[Homework 08|Homework-08sp20-Part-04-Implementation-Component#helpful-hints]] may still be useful.

* The following [STL algorithms](http://www.cplusplus.com/reference/algorithm/) _may_ be useful:
  * `equal`
  * `lexicographical_compare`
  * `char_traits<char>::lt`
<!--
  * `copy`
  * `copy_backward`
  * `advance`
  * `back_inserter`
-->

* In C++, `char` is an integer type. That means, briefly, that it is possible for `char`s to be `signed` or `unsigned`. By default, characters will not get compared the way you think they should, even if you use a built-in function like `lexicographical_compare`. But there's good news! You can pass a function as one of the arguments to `lexicographical_compare` that tells it how to compare two values. In `chunkystring.hpp`, we've provided a function called `my_compare` that compares characters in the right way. You should use `my_compare` in your implementation instead o comparing `char`s with `<` directly. Note that this means we're making the implicit assumption that any type you use to fill in the `ELEMENT` type in a `ChunkyList` has a `my_compare` function available for it, so you should document this requirement in a comment at the top of the `ChunkyList` class definition in `chunkylist.hpp`. 
 
* If you choose to use STL algorithms, take care to use them *correctly*. Ask yourself, what *exactly* does this algorithm do?  Does it work the way I think it does?

## Next Step

Move on to the next step of this assignment.

[[Part 3: Check Your Submission|Homework-09sp20-Part-03-Check-Your-Submission]]


## Table of Contents

[[Homework 9 Home Page|Homework-09-Writeup]]

1. [[Uncomment Tests|Homework-09sp20-Part-01-Uncomment-Tests]]
1. [[Finish ChunkyList|Homework-09sp20-Part-02-Finish-ChunkyList]]
1. [[Check Your Submission|Homework-09sp20-Part-03-Check-Your-Submission]]
