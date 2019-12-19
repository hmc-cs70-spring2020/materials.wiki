## Background

In this part of the assignment, we will create function stubs for the `Train` member functions. Again, our goal is to get a correct skeleton of what the implementation will eventually look like without worrying about the implementation details at the moment.

## Create the `Train` implementation file

You should now create a file named `train.cpp`. In this file, create stubs for each of the following functions. Notice that the only function that returns anything is the `operator<<` function. The rest of the functions should just do nothing for now. They don't even need to return anything!

1. `Train::Train(traintype type)` 

1. `Train::~Train()` 

1. `void Train::changeSize(size_t size)`

1. `void Train::upsizeIfNeeded()`

1. `void Train::downsizeIfNeeded()`

1. `void Train::addPackage()`

1. `void Train::removePackage()`

1. `void Train::loadPackage()`

1. For now, the `operator<<` function can do nothing and then return the `std::ostream` object that is passed in.

```C++
std::ostream& operator<<(std::ostream& os, const Train& t) {
    return os;
}
```

## Try compiling your skeleton `Train` class.

At this point, you should be able to compile your `Train` class, even though it doesn't do anything yet.

```
clang++ -g -Wall -Wextra -std=c++1z -c train.cpp -o train.o
```

You should receive some warnings about unused variables and unused private data members, but that is OK for now. If your code did not compile, fix the compiler errors before moving onto the next step. 

Since the `Train` class uses the `Car` class by including the `car.hpp` header file, you might need to go back and fix something with your `Car` class header file before everything compiles nicely. 

## To complete this part of the assignment

- Create the `train.cpp` file and fill it in as described above. After completing this step, everything you have should still compile.


## Next Step

Part 06: [[Write A Makefile|Homework-04-Part-06-Write-a-Makefile]]

### Table of Contents
[[Homework 4 Home Page|Homework-04-Writeup]]
1. [[Written Questions and Partner Contract|Homework-04-Part-01-Written-Questions-and-Partner-Contract]]
1. [[Create car.hpp|Homework-04-Part-02-Create-car.hpp]]
1. [[Create car.cpp|Homework-04-Part-03-Create-car.cpp]]
1. [[Create train.hpp|Homework-04-Part-04-Create-train.hpp]]
1. [[Create train.cpp|Homework-04-Part-05-Create-train.cpp]]
1. [[Write A Makefile|Homework-04-Part-06-Write-a-Makefile]]
1. [[Implement Car Member Functions|Homework-04-Part-07-Implement-Car-Member-Functions]]
1. [[Test Your Car Class|Homework-04-Part-08-Test-your-Car-class]]
1. [[Implement Train Member Functions|Homework-04-Part-09-Implement-Train-Member-Functions]]
1. [[Interactive Experiments|Homework-04-Part-10-Interactive-Experiments]]
1. [[Check Your Submission|Homework-04-Part-11-Check-Your-Submission]]
