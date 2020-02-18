## Background

> "Creativity is always a leap of faith. You're faced with a blank page, blank easel, or an empty stage." -Julia Cameron

>No matter how many technologies might be developed to augment the operation of our bodies and mind, it is hard to imagine a better starting point for thought than a blank sheet of paper. Its honesty and reliability naturally provoke excitement for the next encounter. -John Maeda

In some previous assignments, you have been given starter code; it is a great skill to be able to jump into existing code and add your own functionality. In this assignment you will get another opportunity to write a program _completely from scratch_. This is also an incredibly useful skill which you will practice in this part of the assignment.

We have provided you with `main.cpp`, which will use the code you write in `car.hpp`, `car.cpp`, `train.hpp`, and `train.cpp`. In this part, you will begin by working on `car.hpp`.

## Overview of Modelling the train in C++

We are going to model the train as a C++ class called `Train`. A train will have a dynamically allocated array of cars, which we will model as a class called `Car`. A car will have bins that can each store one package, which we will model as a Boolean array `bins_` with a constant size `CAPACITY`, where `bins[i]` is  `true` if there is a package stored in bin number `i` and `false` otherwise.

## Create the `Car` header file

First you will create the header file that contains the definition of the `Car` class. In the next part you will write an implementation file that contains the code defining the functions that can be called by a Car. 

### Setting up `car.hpp`

Create a new file named `car.hpp`. For now, we are only defining the data members and member functions that a Car has; i.e.,  we are focusing on just the interface. Inside `car.hpp`, complete the following tasks:

1. You must use an include guard to prevent the Car class from being defined twice if it is included in multiple files.

1. You should include `iostream` and `ostream`.

1. Declare the class `Car`. Don't forget the semicolon after the closing curly brace of the class definition. Next you'll specify all the data members and functions. 

### Create the Data members

1. Your `Car` class should have a **public** `static const size_t` named `CAPACITY` that is equal to 4. This says that a car will have space for 4 packages. A public `static const` data member is one that is shared by all objects. You can access this value later in your code by writing `Car::CAPACITY`.

1. Your `Car` class must contain a **private** data member named `bins_` that will store the array of `bool`s. It should be of size `CAPACITY`. It does not need to be dynamically allocated. <!--Since the `bins_` data member is part of the private encoding of the `Car` class, you might store this array in multiple ways. You can choose whether to make `bins_` a statically-sized array of `bools` or a `bool*` that will keep track of the location of a dynamically allocated array of `bools` on the heap. Either way, the array will get initialized when the Car constructor is called. We will get to the constructor later; for now, just define `bins_`.-->

1. Your `Car` class must have a **private** data member named `binsInUse_` of type `size_t` to keep track of how many bins are *occupied* in a given car.




### Create the Member functions

1. Your `Car` class should explicitly disable:
    - The copy constructor `Car(const Car& other)`
    - The assignment operator `Car& operator=(const Car& other)`

1. Your `Car` class should state that it is using the default destructor `~Car()`.

1. Your `Car` class must contain these **public** member functions:
    1. A constructor `Car()` that takes no arguments
    1. A `size_t` function `getUsage()` that takes no arguments
    1. A `bool` function `isEmpty()` that takes no arguments
    1. A `bool` function `isFull()` that takes no arguments
    1. A `void` function `addPackage()` that takes no arguments
    1. A `void` function `removePackage()` that takes no arguments.

1. You should also declare a function **outside** of the class to print out a `Car` object. This function will take in an object used for printing to the terminal, which is an `ostream` (output stream) object, and a reference to the object to be printed (in this case, a `Car&`). It will return a new output stream. You have been already been using these kinds of objects; `std::cout` is an `ostream` object. By including the following line inside your class, you will be able to use the `<<` operator for `Car` objects:

  ```
  friend std::ostream& operator<<(std::ostream& os, const Car& c);
  ```

  `friend` is a special C++ keyword that allows a function (or class) to have access to a class's private data. We will learn more about `friend` later.

  Now, outside of the class, after the closing curly brace, `}`, but before the the `#endif` of your include guard, add the following line:

  ```
  std::ostream& operator<<(std::ostream& os, const Car& c);
  ```

  To clarify, the line **inside** the class tells the `Car` class that it is OK if the `<<` operator access the private data of the class. The line **outside** of the class defines the signature and existence of the `<<` operator, which will be implemented in the next step.

## To complete this part of the assignment

* Create `car.hpp` as described above

## Next Step

Part 03: [[Create car.cpp|Homework-04-Part-03-Create-car.cpp]]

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