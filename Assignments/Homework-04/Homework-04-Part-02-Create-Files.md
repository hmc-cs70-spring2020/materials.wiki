## Background

> "Creativity is always a leap of faith. You're faced with a blank page, blank easel, or an empty stage." -Julia Cameron

>No matter how many technologies might be developed to augment the operation of our bodies and mind, it is hard to imagine a better starting point for thought than a blank sheet of paper. Its honesty and reliability naturally provoke excitement for the next encounter. -John Maeda

In previous assignments, you have been given starter code; it is a great skill to be able to jump into existing code and add your own functionality. In this assignment you will get the opportunity to write a program _from scratch_. This is also an incredibly useful skill which you will practice in this part of the assignment.

We have provided you with `main.cpp`, which will use the code you write in `car.hpp`, `car.cpp`, `train.hpp`, and `train.cpp`.

## Modelling the train in C++

We are going to model the train as a C++ class called `Train`. A train will have an array of cars, which we will model as a class called `Car`. A car will have bins that can each store one package, which we will model as a Boolean array `bins_` with a constant size `capacity`, where `bins[i]` is  `true` if there is a package stored in bin number `i` and `false` otherwise.

## Create the `Car` files

You will need to create a header file which will contain the definition of the `Car` class and an implementation file that contains the code defining the functions that can be called by a Car. We will start with the header file.

First, create a new file named `car.hpp`. For now, we are only defining the data members and member functions that a Car has. We will worry about the implementation later! Currently, we are focusing on just the interface. 

Now, inside `car.hpp`, complete the following tasks:

1. You must use an include guard to prevent the Car class from being defined twice if it is included in multiple files.

1. Define a `Car` class that will specify all of the data members and functions. Don't forget the semicolon at after the closing curly brace of the class definition.

1. Your `Car` class must contain a private data member named `bins_` of type `bool *`. This will be a pointer to an array of bins that will get dynamically allocated on the heap when the Car constructor is called (we will get to the constructor later, for now just define `bins_`).

1. Your `Car` class must have a private data member named `bins_in_use_` of type `size_t` to keep track of how many bins are occupied in a given car.

1. Your `Car` class must contain these public member functions:
    1. A constructor `Car()` that takes no arguments
    1. A `void` function `addPackage()` that takes no arguments
    1. A `void` function `removePackage()` that takes no arguments
    1. A `bool` function `isEmpty()` that takes no arguments
    1. A `bool` function `isFull()` that takes no arguments
    1. A `size_t` function `getUsage()` that takes no arguments.

1. Your `Car` class should explicitly state that it is using the default destructor.

1. Your `Car` class should explicitly disable the copy constructor `Car(const Car& car)`.



1. You should also declare a public function to print out a `Car` object. This function will take in an object used for printing to the terminal, which is an `ostream` (output stream) object and a reference to the object to be printed (in this case, a `Car`), and returns a new output stream. You have been already been using these kinds of objects; `std::cout` is an `ostream` object. By including the following line, we will define the `<<` operator for `Car` objects:

```
  friend std::ostream& operator<<(std::ostream& os, const Car& c);
```
`friend` is a special C++ keyword that allows a function (or class) to have access to a class's private data. We will learn more about `friend` later.


## To complete this part of the assignment

* Create `car.hpp` as described above1. [[Check Your Submission|Homework-04-Part-11-Check-Your-Submission]]
