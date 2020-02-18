## Background

In this part of the assignment, you will create the interface for the `Train` class. Just like we did for the `Car` class, we will define the interface first, create stubs in the next step, and worry about the implementation after we have a proper skeleton.

## Create the `Train` header file
### Setting up `train.hpp`
You should now create a file named `train.hpp`. Then: 

1. Add appropriate include guards to prevent the `Train` class from being included twice.

1. Include `iostream` and `ostream`.

1. Since your `Train` will be made up of `Car`s, you should include the header file for the `Car` class.

1. Create an `enum` type to distinguish different types of trains. An 'enumerated' type in C++ is declared using the keyword `enum`. It is used to create <!--This line of code creates--> a finite and ordered (enumerated) list of options that the programmer can use to distinguish different cases.
Recall that Quinn wants to explore two different ways of changing the size of the train when it becomes full and needs more space to hold packages or when there is a lot of empty space in the train and it makes sense to use a smaller train.
We are going to ask you to implement a simple algorithm and an improved algorithm, and so we will talk about `BASIC` trains and `SMART` trains.
After the including of the `car.hpp` file, add the following line to `train.hpp` to create the type `traintype`:

```
  enum traintype { BASIC, SMART };
```

### Create the Data Members 

Your train class should have the following **private** data members:

1. A `Car` pointer called `cars_` that will later be used to hold the memory address of a dynamically allocated array of `Car`s in the heap.

1. A `size_t` named  `numCars_` to keep track of how many cars are in the train.

1. A `size_t` named `usage_` to keep track of how much space is used by packages in the train.

1. A `size_t` named `revenue_` to keep track of how much money is accumulated .

1. A `size_t` named `operatingCost_` to keep track of how much money is spent moving boxes around.

1. A `static const size_t` named `HANDLING_COST` that is set to the value `1`, which indicates that moving packages around costs Quinn one dollar for each package.

1. A `static const size_t` named `SHIPPING_COST` that is set to the value `4`, to indicate that Quinn makes 4 dollars for every package that is shipped by a customer.

1. A `static const size_t` named `BASIC_SIZE_CHANGE` that is set to the value `1`. This indicates the *additive* increase/decrease in size for a `BASIC` train when it grows/shrinks.

1. A `static const size_t` named `SMART_SIZE_CHANGE` that is set to the value `2`. This indicates the *multiplicative* increase/decrease in size for a `SMART` train when it grows/shrinks.

1. A `static const size_t` named `SMART_DOWNSIZE_THRESHOLD` that is set to the value `4`. When a `SMART` train is at `capacity/SMART_DOWNSIZE_THRESHOLD`, we'll decide to remove some train cars.  

1. A `traintype` named `type_` to determine if the train is a `BASIC` train or a `SMART` train. It should look like this:

```
  traintype type_;
```

### Create the Member Functions

1. You should have these **private** member functions for the `Train` class.

    1. A `void` function `changeSize(size_t size)` for changing the size of a train.
    1. A `void` function `upsizeIfNeeded()` for checking if the train needs to increase in size and then doing so if necessary.
    1. A `void` function `downsizeIfNeeded()` for checking if the train needs to decrease in size and then doing so if necessary.
    1. A `void` helper function `loadPackage()` for helping move packages onto a train when shipped or moving packaged from train to train when changing train sizes. 


1. Your train class should have the following **public** functions. 

    1. A parameterized constructor `Train(traintype type)`.
    1. A destructor `~Train()`.
    1. You should explicitly prevent the compiler from generating a default constructor `Train()`.
    1. You should explicitly prevent the compiler from generating a copy constructor `Train(const Train& other)` .
    1. You should explicitly prevent the compiler from generating a copy assignment operator ` Train& operator=(const Train& other)` .
    1. A `void` function `addPackage()` that will add a single package to the train when a package is sent.
    1. A `void` function `removePackage()` that will remove a single package to the train when a package is received.
    1. You should also declare a function `operator<<` outside the class to print out a `Train` object, just like you did in `car.hpp`. You may want to refer back to your `Car` header file. Be sure to include the `operator<<` both in and outside your class declaration as you did in `car.hpp`!<!--This function will take in an object used for printing to the terminal, which is an `ostream` (output stream) object, and a reference to the object to be printed (in this case, a `Train&`). It will return a new output stream. You have been already been using these kinds of objects; `std::cout` is an `ostream` object. By including the following line inside your class, you will be able to use the `<<` operator for `Train` objects:-->
<!--
```
  friend std::ostream& operator<<(std::ostream& os, const Train& t);
```

`friend` is a special C++ keyword that allows a function (or class) to have access to a class's private data. We will learn more about `friend` later.

Now, outside of the class, after the closing curly brace, `}`, but before the the `#endif` of your include guard, add the following line:

```
std::ostream& operator<<(std::ostream& os, const Train& t);
```
-->


## To complete this part of the assignment

- Create the `train.hpp` file and fill it in as described above. 


## Next Step

Part 05: [[Create train.cpp|Homework-04-Part-05-Create-train.cpp]]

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
