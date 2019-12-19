## Quick Start

* Due date: December 11, 2019 at 11:59pm
* Get the [starter code](https://classroom.github.com/g/Bxd516cE) from Github Classroom

## Overview

For Homework 6, you used a balanced binary search tree to implement the interface for a set. This week, you’ll use a hash table to implement the same interface.

## Learning Goals: 

In this assignment, you will practice...
* Writing a templated class
* Implementing a hash table
* Comparing empirical and theoretical performance
* Analyzing hash functions
* Explaining what makes a good hash function

## Grading

Your submission will be graded as follows:

* Repository status: 10 points
* Code style and elegance: 20 points
* HashSet Code: 70 points

## Instructions

1. [[Evaluate and Choose a Hash Function|Homework-10-Part-01-Evaluate-And-Choose-A-Hash-Function]]
1. [[HashSet Design|Homework-10-Part-02-HashSet-Design]]
1. [[Testing|Homework-10-Part-03-Testing]]
1. [[HashSet Implementation|Homework-10-Part-04-HashSet-Implementation]]
1. [[HashsetPerformance Implementation|Homework-10-Part-05-HashSet-Performance-Implementation]]
1. [[Survey|Homework-10-Part-06-Survey]]
1. [[Check Your Submission|Homework-10-Part-07-Check-Your-Submission]]
## Background

Although your hash table will store arbitrary elements, you'll ultimately use a hash table of strings to implement a
spell-checker. To do so, you'll need to provide a function to hash strings. Your hash function *must* have the following
signature:

```c++
size_t myhash(const std::string& s)
```

The function is already declared in the header `stringhash.hpp`. You will add code to define it in `stringhash.cpp`.

You are not expected to devise your own hashing strategy from scratch. Instead, you'll find and evaluate existing hash functions. 

## To complete this part of the assignment

- **Find hash functions.** Find (at least) three hash functions on strings and add their implementations to `stringhash.cpp` (replacing the three dummy functions currently there). Be sure to update the contents of the `hashInfo` list at the bottom of `stringhash.cpp`, as described in the comment above `hashInfo`.

    * You may copy code from any source for the hash functions _except_ for (1) the work of prior CS 70 students and (2) the STL's `std::hash` function. For example, the lecture notes describe one simple yet effective hash function for strings (and you can find many more examples in textbooks and online). However, if you do a web search for hash functions, you will need to be careful not to copy implementation code for hash *tables* themselves. 

    * Remember that whenever you use code that you have not written yourselves (such as your hash function or the `primes` functions), you must include proper attribution. Failing to do so is plagiarism and is an honor code violation.

- **Determine hash function properties.** Use the provided `stringhash-test` program to determine properties of your selected hash functions. You can build it using `make stringhash-test`.

    * The `stringhash-test` program takes two command-line arguments: (1) a desired number of hash table buckets to simulate, and (2) the file name of dictionary of words. We have provided three files of words: `smalldict.words` (about 350 words), `ispell.words` (about 35,000 words), and `web2` (about 250,000 words) in `/home/student/data`.  

    * The hash-function testing code gives some "avalanche" information about hash functions.  One of the properties we'd like hash functions to have is that they destroy patterns in the input. But if very similar keys produce very similar hash values, then in a situation where we're hashing values with only slight differences, we might not get a nice uniform distribution out. 
    
        The avalanche test is telling you: "if we hash a string of a specific length and then change one bit at random, how different is the new hash value from the original hash value (in terms of the average number of bits in the 64-bit number that change)?" 

        All other things being equal, we'd prefer small changes to the input to produce big changes in the hash value.  But hashing speed and the spread of hash values also impact the performance of a hash table.
        
    * To get useful information about the relative speed of your three hash functions, make sure you do your final testing with a reasonably large dictionary (e.g., `ispell.words`). Otherwise, you'll probably find that (because computers are fast) a small number of words can be hashed in 0 ms (rounded to the closest millisecond) regardless of the algorithm used.

- **Choose and Explain.** Using these results, select one of your hash functions to use in the rest of the assignment. Briefly document the rationale for your choice of hash function in `mainpage.dox`. 

## Next Step

Move on to the next step of this assignment.

[[Part 2: HashSet Design|Homework-10-Part-02-HashSet-Design]]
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
## Background

Your `HashSet` class template should be accompanied by a set of unit tests to assist the development process and ensure the correctness of the class.

To get you started, we provide a test file, `hashset-cow-test.cpp`. This test code is super simple, and does little more than test the *interface* of your `HashSet`. In other words, it is not at all thorough in testing your implementation's *correctness*. 

Even simple tests can be useful, though. The given test is more than enough to make sure that your `HashSet` template compiles without requiring any other headers, names the class correctly, doesn't depend on being instantiated with strings, and provides the required member functions. The tests can be compiled and run using `make test` (although `make` will produce errors until `HashSet` is complete).

## To complete this part of the assignment

- **Create tests.** Write a test program to check the *correctness* of your `HashSet` implementation.

    * Your repo comes with an empty file named `hashset-our-tests.cpp`. You should add tests for your HashSet in this file. 

    * You should use `hashset-cow-test.cpp` as inspiration for your testing file, but you will hash other types instead of cows. 

    * You will need to edit your Makefile to be able to compile `hashset-our-tests.cpp`. Again, look at the way it is done for `hashset-cow-test.cpp` to see how it is done.

    * Your tests should not be "fragile" by which we mean they should be able to handle any valid implementation (including our own sample solution). Therefore, avoid tests like "if I insert these seven strings, were there 2 resizes and 3 collisions?".
    
    * You should not spend a huge amount of time just designing tests, but do make sure your test code is making the hash table do actual work. (In past semesters we've seen too many test programs that would pass even if `exists()` always returned `true`; tests that never put more than 1 item in the table; tests that would pass if the hash table threw away everything but the single most-recently-added value, etc.)

- **Add to `Makefile`.** Add your new test program(s) to your `Makefile`. 

## Helpful Hints

* You should *not* expand `hashset-cow-test.cpp` to add correctness tests for `HashSet`. 

* Your test code doesn't need to use `std::string`. In fact, it may be easier to test with some other type (e.g., integers). If you do so, remember that you'll need to define a `myhash` function for whatever type(s) you test with.

* If you test with `std::string` or any of the built-in classes of C++ (which also live in the `std::` namespace), your `myhash` function must be defined *before* you include `hashset.hpp`.

* Remember that template instantiation is lazy, with the compiler only stamping out the versions of the code it actually needs. Often this is useful, but if you forget to test one of your functions, this feature can allow glaring errors to exist in your code, unnoticed, because the compiler is not even trying to compile that function. *Explicit instantiation* makes the compiler produce instances of **all** the member functions of a class in one go, which helps to confirm that **all** the member functions can be compiled. The provided test program `hashset-cow-test` includes an explicit instantiation, which looks like this:
```
template class HashSet<Cow>; // explicit instantiation of entire templated class
```

## Next Step

Move on to the next step of this assignment.

[[Part 4: HashSet Implementation|Homework-10-Part-04-HashSet-Implementation]]
## Background
In this step, you will implement the core functionality of your `HashSet` class. All of the functions implemented in this step must execute in O(1) expected amortized time. 

## To complete this part of the assignment

- **Implement `HashSet`.** Fill in the implementation of your `HashSet`'s constructor(s), destructor, `size()`, `insert`, and `exists` member functions

- **Justify load factor.** Choosing a good load factor is up to you, but you must justify your choice of load factor in a block comment in `hashset.hpp`.  

- **Document technique.** Part of the choice will be determined by whether your hash table uses separate chaining or open addressing techniques, so you should document your collision resolution technique in `hashset.hpp` as well. 

## Helpful Hints (please read)

* If you need prime numbers close to a power of two, add this it to your HashSet class as a private *static* member function (i.e., declared static in the header file that declares the HashSet class template). It is "static" because it does not need or use the "this" data for a HashSet object. 

```
#include <cassert>
#include <climits>
#include <cstddef>
#include <cstdint>
template <typename T>
size_t HashSet<T>::primeAbove(size_t power) {
  // Table of differences between nearest prime and power of two. We
  // use unsigned char (i.e., an 8-bit unsigned int) to make the
  // table tiny.
  static unsigned char offset[] = {
    0, 0, 1, 3, 1, 5, 3, 3, 1, 9, 7, 5, 3, 17, 27, 3, 1,
    29, 3, 21, 7, 17, 15, 9, 43, 35, 15, 29, 3, 11, 3, 11,
    15, 17, 25, 53, 31, 9, 7, 23, 15, 27, 15, 29, 7, 59, 15,
    5, 21, 69, 55, 21, 21, 5, 159, 3, 81, 9, 69, 131, 33, 15, 135, 29
  };
  assert(power > 0 && power < 64);
  return (static_cast<size_t>(1) << power) + offset[power];
}
```

* Template error messages can be pretty confusing. Do try to figure out what the compiler is saying (start from the first error message!), but if you have a hard time figuring out what the compiler is telling you, don't spend hours scratching your head: ask for help!

* As you work on your implementation, you should add to your test suite as necessary, and test to convince yourself that each of the above member functions is working correctly. 

* When you are developing a hash table, it is wise to start your debugging with a dummy hash function that always returns zero.  Once you are sure your collision handling works correctly, you can use a real hash function.

* Whichever representation you use, it is sensible to define a constant that will influence or control the load factor of your hash table, and then experiment with different values. You may want to use performance measures to determine an appropriate size, but remember that programs require space as well as time.

* Remember that the hash functions are supposed to be able to return a number larger than the table size. It is the hash table's responsibility to convert the hash value to a valid array index, not the hash function.

* You may only assume the existence of the single hash function `myhash`. If your implementation uses double hashing, you'll need to figure out a way to extract both a starting bucket index and a key-specific stride value from the single number that is the hash of the key.

* We will test your `HashSet` class in isolation from the rest of your code, so it is important that you check to make sure your class will work when tested on its own. Make sure you implement all the functions, using the correct signatures.

* Remember that when you expand your hash table, you must rehash everything in the current table, because the wrapping due to the modulus operator will change. 

* There are some subtleties about using nested classes with templates, as well as template classes that use template classes.  For example, suppose you had written the following templated top-level function to print out any list:

```c++
#include <iostream> 
#include <list> 
#include <string> 
using namespace std;

template <typename Element> 
void printAnyList(list<Element>& things)
{
    for (list<Element>::iterator} i = things.begin(); i != things.end(); ++i) {
            cout << *i << endl;
    }
}
```

This code should look clear and correct---to a human. But if you compile this code, you could be faced with the following weird error:

```
yuck.cpp:9:11: error: missing 'typename' prior to dependent type name
      'list<Element>::iterator'
     for (list<Element>::iterator i = things.begin(); i != things.end(); ++i)
          ^~~~~~~~~~~~~~~~~~~~~~~
          typename
1 error generated.
```

What you actually need to do is to promise that `list<Element>::iterator`
will be a type (once the `list` template is instantiated) by prefixing the
offending type with the keyword `typename`, as follows:

```c++
for (typename list<Element>::iterator i = things.begin(); i != things.end(); ++i) {
    cout << *i << endl;
}
```

This code works, but looks pretty ugly and longwinded.  Remember, though, if
you're doing this kind of thing with a class, then your class can have a
private type abbreviation (`using`) to avoid typing this kind of thing over and over. You could
also use `auto i = things.begin();` to say that `i` should be whatever type that can hold the result of `things.begin()`.

## Next Step

Move on to the next step of this assignment.

[[Part 5: HashSet Performance Implementation|Homework-10-Part-05-HashSet-Performance-Implementation]]
## Background

In this step, you will implement the `HashSet` member functions that give information about the performance of your class. All of the functions implemented in this step must execute in O(1) expected amortized time.

## To complete this part of the assignment

- **Implement functions.** Implement `buckets()`, `reallocations()`, `collisions()`, and `maximal()`.

    * Note that all four of these functions will change whenever the hash table expands. In particular, `collisions` and `maximal` are statistics relating to the *current* hash table representation. When a hash table is resized, throw away any data you were storing for these values and start over at zero. 

    * If you use an open addressing representation, `collisions` should only care about the first non-empty bucket.

    *  The required function `maximal` does not need to return the precise length of the longest chain (separate chaining) or the precise length of the longest cluster (linear probing) in the table.  

        It's too expensive to calculate the length of the actual longest `std::forward_list` in a separate chaining hash table (particularly since forward_lists save space by not having a size data member) or to calculate the size of the actual biggest cluster in an open-addressing table.

        But we can get a lower bound on chain length/cluster size by counting how many steps each insert/exists takes (walking down a list or probing buckets), keeping track of the maximum number of steps observed in any single operation, and returning that as the result of `maximal()`. More precisely, keep track of the maximal number of steps-observed-since-the-last-hash-table-resize.

- **Implement `showStatistics`.** Implement a `std::ostream& showStatistics(std::ostream& out) const` member function that prints information about the hash table in the format `n expansions, load factor f, c collisions, longest run l`  (where `n`, `c`, and `l` are integers, and `f` is a `double`), followed by a newline.

## Helpful Hints

* If you get excessive numbers of collisions, be sure your hash function is returning values that are well spread out.  Test it with "nearby" values such as *aaa*,  *aab*, *baa*, and so forth.

* You might wonder how a `const` method for searching your hash table can update the hash table statistics for `maximal`, since `const` methods aren't supposed to change their object.

     C++ has an escape hatch for exactly this purpose.  If you declare a data member as `mutable` in your header file, e.g.,  

    ```c++
    mutable size_t maximal_;
    ```
 
    then the compiler will let you update it even within a const method. This is very useful for cases like we have here, where calling `exists` shouldn't change the observable behavior of the set (in terms of what is or is not in the set), but we do want it to update private bookkeeping information. 
    
    (There's also a more general const_cast operator that lets you totally ignore constness whenever you want, but that's overkill here.)

## Next Step

Move on to the next step of this assignment.

[[Part 6: Survey|Homework-10-Part-06-Survey]]
## Background

This part of the assignment does *not* need to be done with a partner and can be done at any time. 

This week, we are asking for your responses to a brief questionnaire about
CS 70. These responses will be pooled and compared to your responses at the beginning of the term. This lets us know how we're doing! 


## To complete this part of the assignment

- **Complete questionnaire.** Complete the [CS 70 questionnaire](https://cs.hmc.edu/cs70/postsurvey) individually.

## Helpful Hints

* The questionnaire takes about 5 minutes to complete.
    
* Your participation is voluntary (and will not affect your grade on this homework).  

* Your responses to this questionnaire will be used for institutional purposes only and will be strictly confidential. Your responses will be reported in the aggregate rather than as individual cases. 

* While we're distributing the survey as the instructors of CS 70, you should contact Dr. Laura Palucki Blake, Director of Institutional Research and Effectiveness, at lpblake@hmc.edu if you have any questions or comments about this survey.

## Next Step

Move on to the next step of this assignment.

[[Part 7: Check Your Submission|Homework-10-Part-07-Check-Your-Submission]]
## Background

After all of the work you've done, it's important to make sure that your submission is in good shape, and that you won't lose points for silly things. 

## To complete this part of the assignment

- **Run `cpplint myspell.cpp hashset*.hpp`.** Run `cpplint myspell.cpp hashset*.hpp` and ensure your code produces no warnings.

- **Compile and run.** Confirm that your code compiles *on docker* with no errors or warnings. (Remove all `.o` files and then `make ` to force everything to recompile, to make sure you see any warnings.) Re-run `cpplint` if you have to make changes to eliminate warnings (and then re-`make` to ensure you haven't broken the code when fixing style!).

- **Run `git status`.** Run `git status` in your source directory and review the output. Make sure that there aren't any modified files in your local working copy that haven't been committed/pushed.

- **Run `git ls-files`.** Run `git ls-files` in your source directory to confirm that the list of files being tracked by git look reasonable, i.e., that no superfluous files (compiled machine code, MacOS .DS_STORE files, etc.) have been accidentally added to the repository.

- **Submit to gradescope.** To turn in your assignment, submit your code on gradescope via GitHub Classroom.

## Helpful Hints

* For more details on uploading files to Gradescope from GitHub, check out the tutorial on the course Wiki page, [Submitting GitHub Repositories via Gradescope](https://github.com/hmc-cs70-fall2019/Materials/wiki/Gradescope-GitHub)

* Remember that the documentation created by `doxygen` is automatically-generated, so it shouldn't be included in your repository!
