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
