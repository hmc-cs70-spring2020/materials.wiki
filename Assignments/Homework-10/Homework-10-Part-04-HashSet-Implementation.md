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
