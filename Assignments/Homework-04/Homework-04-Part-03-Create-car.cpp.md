## Background 

In this part of the assignment, you will create the `car.cpp` implementation file. We will not yet implement anything. We will only create **stubs** for all of the functions. A function stub is a function that has the correct signature but perhaps does not return the correct value, instead returning a temporary placeholder value. This helps us make sure that we have the skeleton of the code all in place and compiling before we start implementing the functionality.

## Create the `Car` implementation file with function stubs

Start by creating a file called `car.cpp`. We will fill it in with *stubs*.

The first thing your `car.cpp` file should do is to include `<iostream>`, `<ostream>`, and the `car.hpp` file that you created in the previous step. 

Each function that you declared in the header file should get a stub in the implementation file. That stub will return a placeholder value of the correct type. For instance, the function `isFull()` should return the value `false` for the time being.

```
bool Car::isFull() { 
    return false; 
}
```

### Write stubs for the remaining functions. 

As you do so, think about what a good temporary return value would be, depending on the return type of the function. Do all of the function stubs actually need to return something?

1. `Car::Car()`
1. `Car::~Car()`
1. `size_t Car::getUsage()` 
1. `bool Car::isEmpty()`
1. `bool Car::isFull()`
1. `void Car::addPackage()`
1. `void Car::removePackage()` 

### The `operator<<` function

The `operator<<` function may seem a little tricky at first. For now, this function can do nothing and then return the `std::ostream` object that is passed in.

```
std::ostream& operator<<(std::ostream& os, const Car& c) {
  return os;
}
```

## Try compiling your skeleton `Car` class.

At this point, you should be able to compile your `Car` class, even though it doesn't do anything yet.

```
clang++ -g -Wall -Wextra -std=c++1z -c car.cpp -o car.o
```

You should receive some warnings about unused variables, but that is OK for now. If your code did not compile, fix the compiler errors before moving onto the next step. 

## To complete this part of the assignment

- Create `car.cpp` as described above, with stubs for all of the functions. You should not actually implement any functionality in this step.

## Next Step

Part 04: [[Create train.hpp|Homework-04-Part-04-Create-train.hpp]]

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
