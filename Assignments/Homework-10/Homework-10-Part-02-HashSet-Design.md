## Background 

In this step, you will define the interface for a templated class `HashSet` (declared in `hashset.hpp`) such that `HashSet<string>` can store a hash table of `string`s. You will also think about the design of your implementation, and will define any data members you'll need for your implementation.

The `HashSet` class can assume that if a programmer creates an instance of the template `HashSet<Food>` (using `Food` as an example type) the programmer will have written a global function `size_t myhash(const Food& food)` that provides hash values for `Food`s using the full range of the `size_t` type. If a user were to create an instance of template `HashSet<string>`, they could use the `myhash` function from Issue 1.

You must write your code such that `#include "hashset.hpp"` will declare and define this class template.  You may not require that users of your class template include or link with any additional files. You may not require anything of the type stored in the hash table beyond the following: the type should have a copy constructor, assignment operator, and equality operator, and the user should have defined a `myhash` function for that type (as described above). 

In particular, this means that you may not assume that your hash table will only store `string`s.  As such, your header file should *not* automatically include `stringhash.hpp`.  If someone wants to build a  `HashSet<string>`, they should include `stringhash.hpp` and then `hashset.hpp` (*in that order*). For technical reasons (specifically because `myhash(string)` is in the top-level namespace and `string` is in the `std` namespace), the compiler will not find `myhash` if you order them the opposite way around.

An instance of `HashSet`, on some type `T` (i.e., `HashSet<T>`), will provide the following operations:
* A default constructor
* An appropriate destructor
* A member function `size_t size() const` that returns the number of items stored in the hash table
* A member function `void insert(const T&)`, where `h.insert(x)` adds `x` to the hash table, where the function's behavior is undefined if `x` has already been added to the table
* A member function `bool exists(const T&) const`, where `h.exists(x)` returns true if `x` is present in the hash table and false otherwise

In addition, `HashSet` should provide the following four member functions, which will provide statistics about the hash table:
* A member function `size_t buckets() const` that returns the number of buckets in the hash table
* A member function `size_t reallocations() const` that returns the number of times the hash table has resized itself
* A member function `size_t collisions() const` that the number of times an insert into the current hash table representation has found a non-empty bucket
* A member function `size_t maximal() const` that gives a lower bound on the length of the longest chain (in the case of separate chaining) or longest cluster (in the case of open addressing) discovered so far in the current hash table representation.
* A member function `std::ostream& showStatistics(std::ostream& out) const` that prints the above four statistics of the hash table in the format `n expansions, load factor f, c collisions, longest run l`  (where `n`, `c`, and `l` are integers, and `f` is a `double`), followed by a newline.

You are *not* required to provide a copy constructor, assignment operator, a function to print the hash table, a `swap` function, an iterator, or an `erase` function. **But if you do not support a working copy constructor or assignment operator, then you must explicitly disable them in the header.**

It is up to you to decide how to handle collisions: separate chaining, linear probing, quadratic probing, or double hashing.

## To complete this part of the assignment

- **Define class.** In `hashset.hpp`, define the `HashSet<T>` templated class. Be sure to think about what private data members you will need to support all of the member functions, including the ones related to statistics about the hash table's performance, as well as making sure that the encoding you choose makes sense for the collision resolution strategy you are using. 

- **Put placeholder implementations.** In `hashset-private.hpp`, put placeholder (empty) implementations of all of the member functions of the `HashSet<T>` class. 

- **Check `hashset.hpp`.** Make sure that `hashset.hpp` includes `hashset-private.hpp` in a logical way.

## Helpful Hints

* Remember, case matters in both filenames and C++ classes.  You need to use the right names for full credit.

* All the things your template needs (e.g., the `<iostream>` library) should be `#include`d before the template code is read by the compiler.  Confusingly, the compiler *won't* complain when it sees the template code, because it won't realize that there is a problem until you instantiate the template for a particular type.

* Your implementation may use data types from the STL if you like, including C++'s implementation of a singly-linked list (called `forward_list`). You are allowed to use the doubly-linked `std::list`, but that would definitely be less space-efficient. For obvious reasons, you may not use hash table implementations in the STL (e.g., `unordered_set` and `unordered_map`).

* If needed, the functions for prime numbers discussed in class are in `primes-sample.cpp`. Using this code is further discussed in Issue 4.

* If you define a constant for your desired load factor, know that only `const` value of integral type (e.g., `int`s or `size_t`s) can be
declared and defined at the same time inside the class declaration.
Constants of other types (e.g., `double`s) must be declared in the class
declaration:
```c++
class MyClass {
    static const double MY_CONSTANT;
    ...
};
```
and defined separately as part of the class implementation:

```c++
const double MyClass::MY_CONSTANT = 3.14;
```
Of course, in the case of a templated class, both the class and
the constant definition would need to be templated, e.g.,
```c++
template <typename T>
const double MyClass<T>::MY_CONSTANT = 3.14;
```

* You may be tempted to use the `vector` class from the library to manage your hash buckets. Although it is possible to do so effectively, doing so is trickier than it might first appear.  In particular, the `resize` function is *not* appropriate for resizing hash tables.  Many students find it easier to avoid using `vector`, and simply allocate and deallocate the array of hash buckets themselves.  If you do use `vector`, the most sensible approach is
to build the new hash table in a new vector and then `swap` it.

## Next Step

Move on to the next step of this assignment.

[[Part 3: Testing|Homework-10-Part-03-Testing]]
