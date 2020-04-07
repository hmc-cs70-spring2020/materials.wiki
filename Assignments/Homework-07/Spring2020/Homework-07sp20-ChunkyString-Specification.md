# The `ChunkyString` Class

This section contains the specification for the `ChunkyString` class. We will
provide the interface and the encoding (i.e., private data members) for the
class and its iterator; it will ultimately be up to you to use the private data members to
implement the interface. A good
understanding of the specification is required for this assignment, in order to
write good tests and pseudocode.

## ChunkyString's design: balancing space and time overheads
For any data structure, we can describe the _space overhead_ needed to
store information in the structure. The space overhead is any space in memory
that's used by the data structure but is not directly used to hold data. For
example, in your `IntList` encodings, the `next` pointer of each `Element` was
part of the space overhead, since it wasn't directly part of storing the
`int`s. In addition to comparing two data structures based on the *time* they
require for different operations, we can compare them based on the amount of
extra *space* that they require. The `ChunkyString` representation is a
compromise between storing the string as an array or vector (which makes
inserting characters in the middle expensive) and storing it as a linked list
of single characters (which requires a lot of space overhead).

## Encoding

`ChunkyString` represents a string (i.e., a sequence of characters) as a linked
list of fixed-size "chunks". Each chunk is a static array of `CHUNKSIZE`
characters. `CHUNKSIZE` is a number that we, the implementors, determine before
we compile the program. It lets us determine the balance of space and time
overhead: the bigger `CHUNKSIZE`, the smaller the space overhead, but the more
expensive it is to insert in the middle of the string.

A chunk may be empty (in which case it contains no valid characters), or full
(in which case it contains `CHUNKSIZE` valid characters), or anywhere in
between.

The following image is a _conceptual_ picture of a `ChunkyString` with its list
of chunks and a `CHUNKSIZE` of 4; in memory, the chunks aren't inside the list
object, but stored separately on the heap (in a doubly-linked list of nodes).

![chunky_string](https://cloud.githubusercontent.com/assets/2831333/23344154/3d057956-fc2c-11e6-90d6-1bd235d96423.png)

In C++, `ChunkyString` is a class that defines two private data members. The
first data member is an integer that holds the number of characters in the
entire string. The second data member is of type `list<Chunk>`, where `list` is
the templated linked-list data structure from the C++ standard library
(specified in the `<list>` header file), and `Chunk` is a class that you'll
implement in future assignments.

The `ChunkyString` iterator iterates over the characters in the string. Its encoding will capture the iterator's current position using two pieces of information: (1) what is the current `Chunk` within the linked list of `Chunk`s and (2) given the current `Chunk`, what is the current index into its array of characters.

In this assignment, you won't write C++ code for the private data members of
the `ChunkyString` class, but you'll need to know their structure so that you
can write pseudocode for the data structure's operations, and so that you can
write code for the private data members of the `Iterator` class.

We have a choice for how to define chunks. We can define them as classes, like so:

```
class Chunk {
...
private:
  size_t length_;
  char chars_[CHUNKSIZE];
};
```

If we just want to combine data without protecting access to the data, we might use the following:

```
struct Chunk {
  size_t length_;
  char chars_[CHUNKSIZE];
};
```

(Note: data members of a C++ `struct` are `public` by default.) You can decide
which you prefer when you work on the ChunkyString implementation in the next
assignment.

The Iterator's data members will look like this, where the "current `Chunk`" part of the information is captured by an iterator _for the linked-list of `Chunk`'s_:
```
class Iterator {
...
private:
  std::list<Chunk>::iterator chunkIter_;
  size_t elementIndex_;
};
```
__Note__: As you'll see in the next assignment, your `ChunkyString` iterator will actually be templated to achieve an `iterator` and a `const_iterator`, so the C++ code won't look _exactly_ like above.

### Utilization

Part of the challenge of implementing `ChunkyString` is maintaining a good
_utilization_, i.e., a good ratio of used space to unused space. If a
`ChunkyString` object has only been used by *adding* characters to it, it
should always be in a state where at least 1/2 of the space in the character
arrays of its `Chunks` is being used to hold characters in the string. If it
has been used for any combination of *adding* and *removing* characters, at
least 1/4 of the space should be used to hold characters in the string. Note
that this means that after a `ChunkyString` experiences its first character
removal, the utilization constraint is 1/4 for subsequent character additions
and removals. Naturally, exceptions are made for very small strings; depending
on the number of characters in each `Chunk`, it might not be possible to have
utilization of 1/2 for a single-character string!


## Interface

To the outside world, your class will just be a restricted version of the C++
`string` class. (C++'s specification for the `string` type includes a myriad of
useful member functions—thankfully, you won't be implementing all of them.)
With one exception (the `utilization` operation) a user should not be able to
deduce from the public interface that you are using chunks.

Your class supports the following operations, many of which you will implement in the upcoming assignments:
* A default constructor
* Operations that provide information about `ChunkyString`s
  * A Theta(1) `size()` function
  * A Theta(n) `operator==` function
  * A corresponding `operator!=` function
  * A Theta(n) `operator<` that compares two `ChunkyStrings` using dictionary order. 
  * A Theta(1) `utilization` function that returns a `double`
* Operations that modify `ChunkyString`s
  * A Theta(1) `push_back` function that takes a `char` and has no return value. 
  * A Theta(1) `insert` function that takes an `iterator` and a `char` and returns an iterator to the newly inserted character. 
  * A Theta(1) `erase` function that takes an `iterator` and returns an iterator to the character *after* the erased character. 
  * A `operator+=` function that takes a constant reference to a `ChunkyString` and returns a reference to a `ChunkyString`. 
* A _nonmember_ function `operator<<` for displaying a `ChunkyString` on an output stream.
* A type, `iterator`, whose interface is described below.
* Operations that provide iterators
  * `begin`
  * `end`
* An `iterator` type with that supports at least the following operations: 
  * equality (`==`) and inequality (`!=`)
  * preincrement (`++`) and predecrement (`--`)
  * dereferencing (`*`)
  * the necessary type definitions to make the iterator compatible with the C++ standard library (We will provide these type definitions in homework 8; they should not be changed.)

In Homework 8, you will get a header file that declares ChunkyString as a specific instantiation of a templated class called `ChunkyList`. 