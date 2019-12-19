## Background

In this part of the assignment, you will implement the functionality of the `Car` class by filling in the stubs in the `car.cpp` file that you created earlier. 

Because we are modeling the need to switch to trains of different sizes, and that can change over the course of a program run, `Car`s, and therefore `bins_`, will need to be dynamically allocated on the heap.

We will represent an empty car with capacity 4 using a picture like this:

```
[_][_][_][_]~
```

We will represent a car with capacity 4, holding 2 packages, using a picture like below. Bins should always be filled in from left to right.

```
[x][x][_][_]~
```

A full car with capacity 4 will look like this:

```
[x][x][x][x]~
```

## Implement the `Car` default constructor

Your `Car` constructor should allocate and initialize space for `bins_` if that's necessary for the type you gave `bins_` in your `car.hpp`. If applicable, should this happen in the body of the constructor or before the body of the constructor in the member initialization list?

Your constructor should also initialize the value of `binsInUse_` to be `0`.

Your `Car` constructor should then iterate over `bins_` and set them all to `false`, indicating that the car's bins are all empty.


## Implement the `Car` destructor

If necessary for the way you chose to represent `bins_`, you should implement your car destructor `Car::~Car()` so that it cleans up the memory that the constructor allocated for `bins_`. 

## Test that your code still compiles

Before continuing further, it is a good idea to check that your code still compiles with your Makefile.

## Implement the `Car::getUsage()` function

The `Car::getUsage()` function should return the current value of `binsInUse_`.

## Implement the `Car::isFull()` function

The `Car::isFull()` function should return `true` if and only if the number of bins in use is equal to the car capacity. Otherwise it should return `false`. Think about how to write this function so that you do not use unnecessary conditional statements.

## Implement the `Car::isEmpty()` function

The `Car::isEmpty()` function should return `true` if and only if the number of bins in use is equal to zero. Otherwise it should return `false`. Think about how to write this function so that you do not use unnecessary conditional statements.

## Test that your code still compiles

Before continuing further, it is a good idea to check that your code still compiles with your Makefile.

## Implement the `Car::addPackage()` function

The `Car::addPackage()` should first check if the car is not full, and then set the first `false` position of `bins_` to be `true`, simulating the addition of a package. 

This should also increment the value of `binsInUse_`.

To find the location of the first `false` value, do you need to write a loop, or can you use the value of `binsInUse_` to know where it is? 

## Implement the `Car::removePackage()` function

The `Car::removePackage()` should first check if the car is not empty, and then set the last `true` position of `bins_` to be `false`, simulating the removal of a package. 

This should also decrement the value of `binsInUse_`.

To find the location of the last `true` value, do you need to write a loop, or can you use the value of `binsInUse_` to know where it is? When doing so, does it make more sense to update `binsInUse_` before or after you update the `bins_` array?

## Test that your code still compiles

Before continuing further, it is a good idea to check that your code still compiles with your Makefile.

## Implement the `operator<<` function

By implementing the `operator<<` you can pass a car to any kind of `<<` output stream operator (like `cout` or an `fstream` object for writing to files). 

**Note**: the `operator<<` function is **not** a member function of the `Car` class, but the `Car` class did say that `operator<<` is a `friend`. This means that in the body of `operator<<`, you cannot simply refer to data members of the `Car` class. Since a reference to a `Car`, namely `c`, was passed in, you will need to use `c` to access the data members.

It should look something like:

```
std::ostream& operator<<(std::ostream& os, const Car& c){
//  loop over bins_
//    if a bin is occupied
//      output a representation of an occupied bin [x]
//      by sending it to the stream os. I.e. you can treat
//      os just like cout.
//    if a bin is not occupied
//      output a representation of an unoccupied bin [_]
//      by sending it to the stream os. I.e. you can treat
//      os just like cout.
//  output a tilde ~ to os to represent the connector to the next car
//  return the output stream os so that multiple streams can be connected
//  in a pipeline like cout << mycar << othercar << endl;
```

## Test that your code still compiles

Before continuing further, it is a good idea to check that your code still compiles with your Makefile.

## To complete this part of the assignment

- Implement all of the `Car` functionality inside of the `car.cpp` file.


## Next Step

Part 08: [[Test Your Car Class|Homework-04-Part-08-Test-your-Car-class]]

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