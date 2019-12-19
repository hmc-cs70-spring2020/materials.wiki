# Homework 04: Dyanmic Trains

* Due date: October 9, 2019 at 11:59pm
* Get the starter code from Github Classroom

## Overview

Quinn is a train engineer whose company transports packages. The train visits stations and picks up or delivers packages as it travels. If Quinn's train gets completely full of packages, all of the packages need to be moved to a larger train in order to make room for more packages. If there is enough unused space in the train, Quinn might decide to move all of those packages to a smaller train.

In this scenario, Quinn must deal with the following financial concerns:

1. There is a shipping charge to a customer who sends a package.
1. Transporting a package has a handling cost, which Quinn pays for labor.
1. Moving packages to a new train also has a handling cost.

Quinn would like you to help design a simulation that takes these concerns into consideration so that the train company can assess financial trade-offs of different train resizing protocols.

## Learning Goals: 

In this assignment, you will model the changing of train sizes and movement of packages using dynamically allocated arrays. You will investigate two different approaches, namely, 

1. creating a new array (train) with an _added or subtracted_ constant amount of space, or 
1. creating a new array (train) by _multiplying or dividing_ the size of the train by a constant.

By completing this assignment, you will practice...
* Writing code with dynamically allocated arrays of both primitives and objects on the heap.
* Memory management using `new` and `delete`.
* Writing code from scratch.
* Code design by writing function 'stubs'.
* Writing a Makefile.
* Experimentally investigating the resource usage of your code.

## Reading

We suggest focusing specifically on the following sections of the textbook, [*C++ Primer, 5th Edition*](https://learning.oreilly.com/library/view/c-primer-fifth/9780133053043/),this week:

* Sections 12.2 and 12.2.1

In addition, please review our CS70 idioms that we expect you to use in your code.

* [CS70 C++ Idioms](https://github.com/hmc-cs70-fall2019/Materials/wiki/CS70-Idioms)

You should also check out our page on using `valgrind`

* [CS70 Valgrind Wiki](https://github.com/hmc-cs70-fall2019/Materials/wiki/ValgrindHowTo)

## Grading

Your submission will be graded as follows:

* 18 Points: Written Questions
* 6 Points: Partner Contract
* 5 Points: Makefile
* 10 Points: Repository Quality (code compiles without warnings, cpplint, no extra/missing files) 
* 32 Points: Code Correctness 
* 20 Points: Coding Style (clarity, elegance, style)
* 9 Points: Tests of Train Growth Strategies


# Part 1: Written Questions


## Background

# Written Questions

This assignment includes written questions that may be completed individually or with your partner. 

The written questions are on GradeScope. This step is here to remind you to complete those questions.  

# Partner Contract

You are now working with a new pair programming partner. You should complete the Homework 04 Partner Contract on Gradescope.


## To complete this part of the assignment

- Finish and submit [Homework 04 written questions on GradeScope](https://www.gradescope.com/). 


# Part 02: Create the Car header file

## Background

> "Creativity is always a leap of faith. You're faced with a blank page, blank easel, or an empty stage." -Julia Cameron

>No matter how many technologies might be developed to augment the operation of our bodies and mind, it is hard to imagine a better starting point for thought than a blank sheet of paper. Its honesty and reliability naturally provoke excitement for the next encounter. -John Maeda

In previous assignments, you have been given starter code; it is a great skill to be able to jump into existing code and add your own functionality. In this assignment you will get the opportunity to write a program _from scratch_. This is also an incredibly useful skill which you will practice in this part of the assignment.

We have provided you with `main.cpp`, which will use the code you write in `car.hpp`, `car.cpp`, `train.hpp`, and `train.cpp`.

## Modelling the train in C++

We are going to model the train as a C++ class called `Train`. A train will have an array of cars, which we will model as a class called `Car`. A car will have bins that can each store one package, which we will model as a Boolean array `bins_` with a constant size `CAPACITY`, where `bins[i]` is  `true` if there is a package stored in bin number `i` and `false` otherwise.

## Create the `Car` header file

You will need to create a header file which will contain the definition of the `Car` class and an implementation file that contains the code defining the functions that can be called by a Car. We will start with the header file.

First, create a new file named `car.hpp`. For now, we are only defining the data members and member functions that a Car has. We will worry about the implementation later! Currently, we are focusing on just the interface. 

Now, inside `car.hpp`, complete the following tasks:

1. You must use an include guard to prevent the Car class from being defined twice if it is included in multiple files.

1. You should include `iostream` and `ostream`.

1. Define a `Car` class that will specify all of the data members and functions. Don't forget the semicolon after the closing curly brace of the class definition.

1. Your `Car` class must contain a private data member named `bins_` of type `bool *`. This will be a pointer to an array of bins that will get dynamically allocated on the heap when the Car constructor is called (we will get to the constructor later, for now just define `bins_`).

1. Your `Car` class must have a private data member named `binsInUse_` of type `size_t` to keep track of how many bins are occupied in a given car.


1. Your `Car` class should have a public `static const size_t` named `CAPACITY` that is equal to 4. This says that a car will have space for 4 packages. A public `static const` data member is one that is shared by all objects. You can access this value later in your code by writing `Car::CAPACITY`.

1. Your `Car` class must contain these public member functions:
    1. A constructor `Car()` that takes no arguments
    1. A destructor `~Car()` that takes no arguments
    1. A `size_t` function `getUsage()` that takes no arguments
    1. A `bool` function `isEmpty()` that takes no arguments
    1. A `bool` function `isFull()` that takes no arguments
    1. A `void` function `addPackage()` that takes no arguments
    1. A `void` function `removePackage()` that takes no arguments.

1. Your `Car` class should explicitly disable the copy constructor `Car(const Car& other)`.

1. You should also declare a public function to print out a `Car` object. This function will take in an object used for printing to the terminal, which is an `ostream` (output stream) object, and a reference to the object to be printed (in this case, a `Car&`). It will return a new output stream. You have been already been using these kinds of objects; `std::cout` is an `ostream` object. By including the following line inside your class, you will be able to use the `<<` operator for `Car` objects:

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

# Part 03 Create the Car implementation file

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


# Part 04: Create the Train header file


## Background

In this part of the assignment, you will create the interface for the `Train` class. Just like we did for the `Car` class, we will define the interface first, create stubs in the next step, and worry about the implementation after we have a proper skeleton.

## Create the `Train` header file

You should now create a file named `train.hpp`. 

The first thing you need to do in this file is add appropriate include guards to prevent the `Train` class from being included twice.

You also need to include `iostream` and `ostream`.

Since your `Train` will be made up of `Car`s, you should include the header file for the `Car` class.

## Create an `enum` type to distinguish different types of trains

Quinn wants to explore two different ways of changing the size of the train when it becomes full and needs more space to hold packages or when there is a lot of empty space in the train and it makes sense to use a smaller train.

We are going to ask you to implement a simple algorithm and an improved algorithm, and so we will talk about `BASIC` trains and `SMART` trains.

After the including of the `car.hpp` file, add the following line to `train.hpp`:

```
enum traintype { BASIC, SMART };
```

An 'enumerated' type in C++ is declared using the keyword `enum`. This line of code creates a finite and ordered (enumerated) list of options that the programmer can use to distinguish different cases. 

## Create the private data members of the `Train` class. 

Your train class should have the following private data members:

1. A `Car` pointer called `cars_` that will later be used to hold the memory address of a dynamically allocated array of `Car`s in the heap.

1. A `size_t` named  `numCars_` to keep track of how many cars are in the train.

1. A `size_t` named `usage_` to keep track of how much space is used by packages in the train.

1. A `size_t` named `revenue_` to keep track of how much money is accumulated .

1. A `size_t` named `operatingCost_` to keep track of how much money is spent moving boxes around.

1. A `static const size_t` named `MOVE_COST` that is set to the value `1`, which indicates that moving packages around costs Quinn one dollar for each package.

1. A `static const size_t` named `SHIPPING_COST` that is set to the value `4`, to indicate that Quinn makes 4 dollars for every package that is shipped by a customer.

1. A `traintype` named `type_` to determine if the train is a `BASIC` train or a `SMART` train. It should look like this:

```
traintype type_;
```

# Create the private member functions

You should have these private member functions for the `Train` class.

1. A `void` function `changeSize(size_t size)` for changing the size of a train.

1. A `void` function `upsizeIfNeeded()` for checking if the train needs to increase in size and then doing so if necessary.

1. A `void` function `downsizeIfNeeded()` for checking if the train needs to decrease in size and then doing so if necessary.

1. A `void` helper function `loadPackage()` for helping move packages onto a train when shipped or moving packaged from train to train when changing train sizes. 


## Create the public member functions for the functionality of a `Train`

Your train class should have the following `public` functions. Don't worry about the implementation of their functionality yet!

1. A parameterized constructor `Train(traintype type)`.

1. A destructor `~Train()`.

1. You should explicitly prevent the compiler from generating a default constructor `Train()`.

1. You should explicitly prevent the compiler from generating a copy constructor `Train(const Train& other)` .

1. A `void` function `addPackage()` that will add a single package to the train when a package is sent.

1. A `void` function `removePackage()` that will remove a single package to the train when a package is received.

1. You should also declare a public function to print out a `Train` object. This function will take in an object used for printing to the terminal, which is an `ostream` (output stream) object, and a reference to the object to be printed (in this case, a `Train&`). It will return a new output stream. You have been already been using these kinds of objects; `std::cout` is an `ostream` object. By including the following line inside your class, you will be able to use the `<<` operator for `Train` objects:

```
  friend std::ostream& operator<<(std::ostream& os, const Train& t);
```

`friend` is a special C++ keyword that allows a function (or class) to have access to a class's private data. We will learn more about `friend` later.

Now, outside of the class, after the closing curly brace, `}`, but before the the `#endif` of your include guard, add the following line:

```
std::ostream& operator<<(std::ostream& os, const Train& t);
```

To clarify, the line **inside** the class tells the `Train` class that it is OK if the `<<` operator access the private data of the class. The line **outside** of the class defines the signature and existence of the `<<` operator, which will be implemented in the next step.


## To complete this part of the assignment

- Create the `train.hpp` file and fill it in as described above. 



# Part 05: Create the Train Implementation File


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
std::ostream& operator<<(std::ostream& os, const Car& c) {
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


# Part 06: Write a Makefile

## Background

We have provided you with a file `main.cpp` that uses the `Car` and `Train` classes by including `car.hpp` and `train.hpp`. This file contains several test functions that you can call to make sure that your `Car` and `Train` classes are working as desired. In this step, you will write a `Makefile` to compile and link everything.

## Planning your Makefile

This assignment does not make use of any special libraries that need to be linked against. 

Rather than typing the compiler and necessary flags several time, you should create two `Makefile` variables

```
CXX = clang++
CXXFLAGS = -g -Wall -Wextra -pedantic -std=c++1z
```

As you write the `Makefile`, keep in mind that 

1. `car.hpp` is a header file that does not include any other files that you are writing.
1. `car.cpp` includes `car.hpp`.
1. `train.hpp` includes `car.hpp` since a `Train` is made of `Cars`.
1. `train.cpp` includes `train.hpp`.
1. `main.cpp` includes `train.hpp` and `car.hpp`. Think about how this relates to the fact that `train.hpp` also includes `car.hpp`.

# Writing your Makefile

You are now ready to write the rules in your Makefile. You should have the following targets:

1. `main`. This will be the executable created by linking the object files that are generated by compiling the `.cpp` files. Fill out the dependencies for this target and write the appropriate linking command using `clang++`.

1. `main.o`. This is the object file created by compiling `main.cpp`. Fill out the dependencies for this target and write the appropriate compiling command using `clang++`.

1. `train.o`. This is the object file created by compiling `train.cpp`. Fill out the dependencies for this target and write the appropriate compiling command using `clang++`.

1. `car.o`. This is the object file created by compiling `car.cpp`. Fill out the dependencies for this target and write the appropriate compiling command using `clang++`.

1. `clean`. This should run a command which cleans out any generated files in your directory by removing (`rm -rf`) any object (`.o`) files and the `main` executable.

## Test your Makefile

You should now be able to run `make` in order to compile and link all of the code you have so far. Try experimenting with making different targets after editing files to make sure that your rules are doing what you want them to do.

Note that you will get some warnings about unused variables, but that is OK for now. If running `make` does not produce any compiler errors and is written correctly, you are good to move on to the next step.

## To complete this part of the assignment

- Create the `Makefile` and check that it actually does recompile and relink when you edit files.


# Part 07: Implement Car Member Functions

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

Your `Car` constructor should initialize `bins` to be a `new` heap address which points to a location in the heap that is reserved for a `bool` array of size `CAPACITY`. Should this happen in the body of the constructor or before the body of the constructor in the member initialization list?

Your constructor should also initialize the value of `binsInUse_` to be `0`.

Your `Car` constructor should then iterate over `bins_` and set them all to `false`, indicating that the car's bins are all empty.


## Implement the `Car` destructor

You should implement your car destructor `Car::~Car()` so that it cleans up the memory that the constructor allocated for `bins_`. 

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

This should also increment the value of `binInUse_`.

To find the location of the first `false` value, do you need to write a loop, or can you use the value of `binsInUse_` to know where it is? :)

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


# Part 08: Test Your Car Class


# Background

For this assignment, we gave you very little code to start with. We only provided a `main.cpp` file. In this part of the assignment, you are going to test out your car class using the `main.cpp` file.

Take a look at the `main.cpp` file. There are several test functions that increase in complexity. All of them are commented out in the `main()` function. In this step, you will uncomment each of them one at a time to make sure your code does what it is supposed to do.

`main()` takes in a command line parameter which can be an `S` or a `B` to indicate if you are using a `SMART` train or a `BASIC` train. For now, since we have not yet implemented any train functionality, we will be ignoring this parameter.

## Test `Car` constructor and destructor

The function `testDeclareCar()` declares a `Car` and does nothing else. This should cause the `Car` constructor and destructor to be called.

1. Uncomment `testDeclareCar();` in `main()`.
2. Compile using `make`.
3. Run your code using `valgrind` and make sure you do not have memory errors with your constructor or destructor. If you do, fix them before moving on.

```
valgrind --leak-check=full ./main B
```

(Note: we are passing the `B` parameter here because `main` expects it, but we are not doing anything with it yet!)


## Test `Car` output streaming, `operator<<`

Now is a good time to make sure you can print out a `Car` object before we start doing anything more interesting with it.

1. Uncomment `testOutputEmptyCar();` in `main()`.
2. Compile using `make`.
3. Run your code using `valgrind` and make sure you do not have memory or **correctness** errors with your `operator<<` function. If you do, fix them before moving on.

When you run with valgrind, you should see the output of your program mixed in with the valgrind output. Here is what a successful run might look like:

```
==95== Memcheck, a memory error detector
==95== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==95== Using Valgrind-3.13.0 and LibVEX; rerun with -h for copyright info
==95== Command: ./main B
==95== 
[_][_][_][_]~
==95== 
==95== HEAP SUMMARY:
==95==     in use at exit: 0 bytes in 0 blocks
==95==   total heap usage: 4 allocs, 4 frees, 73,736 bytes allocated
==95== 
==95== All heap blocks were freed -- no leaks are possible
==95== 
==95== For counts of detected and suppressed errors, rerun with: -v
==95== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

You can see that this code had correctly output an empty car:

```
[_][_][_][_]~
```

## Make sure you can run the remaining `Car` tests

There are several more test functions for `Car`s. They do various things like add packages to cars, add and remove packages, add and print then remove and print, and so on. Make sure your code does the right thing for each of the tests by uncommenting them one at a time, compiling, and running with valgrind. 

You may wish to comment out some tests while running others, but if you make a major change because you discover a bug, you may want to go back and retest some functionality!

## Optional: Write more tests!

There is no guarantee that this set of tests will find all possible correctness or memory errors in your code. We always suggest that you come up with tests of your own if you think it will help debug your program. 

## To complete this part of the assignment

- Confirm the functionality of the `Car` car interface by calling it using the tests inside of `main.cpp`.

# Part 09: Implement Train Member Functions

## Background

In this part of the assignment, you will implement the functionality of the train in the file `train.cpp`.

## Implement the `Train::Train(traintype type)` parameterized constructor

You should now write code to fill in the stub that you previously wrote. The train constructor should do the following:

1. Initialize the pointer `cars_` to be the value of a `new` memory address on the heap containing an *array* with room for **exactly one** car. 

1. Set `numCars_` to be `1`.

1. Set `usage_` to be `0`.

1. Set `revenue_` to be `0`.

1. Set `operatingCost_` to be `0`.

1. Set `type_` to be the value of the input parameter `type` (which will be either `BASIC` or `SMART`).

**At this point, make sure your code still compiles!**

## Implement the `Train::~Train()` destructor

The `~Train()` destructor should free up any dynamically memory that was created.

**At this point, make sure your code still compiles!**

## Implement the `train` `operator<<` function

By implementing the `operator<<` you can pass a `Train` to any kind of `<<` output stream operator (like `cout` or an `fstream` object for writing to files). 

It should look something like:

```
std::ostream& operator<<(std::ostream& os, const Train& t){
//  output (revenue_, operatingCost_) to the output stream os
//  loop over cars_
//    send each car to the output stream os (imagine that os is cout)
//  return the output stream os so that multiple streams can be connected
//  in a pipeline like cout << myTrain << endl;
```

At this point you can only have trains with a single car, zero revenue, and zero operating cost, since we have not added additional functionality. A correctly printed train would look like:

```
(0, 0) [_][_][_][_]~
```

## Check your code 

1. Uncomment the first two `Train` test functions in `main.cpp`: `testCreateTrain()` and `testOutputTrain_1()`.

1. Confirm that your code compiles with your Makefile and fix any compiler errors,

1. Run your code with `valgrind` and fix any memory errors and any problems with the correctness of the output you see.


## Implement remaining `Train` functionality

There are 6 remaining `Train` functions to implement and they are all related to each other, so we will step through their implementations carefully. These functions are

1. `addPackage()`
1. `removePackage()`
1. `loadPackage()`
1. `upsizeIfNeeded()`
1. `downsizeIfNeeded()`
1. `changeSize()`

## Implement `addPackage()`

Your function for adding a package to a train should do the following:

1. Call `upsizeIfNeeded()`. Currently, `upsizeIfNeeded()` is a stub that does nothing, so we won't actually be able to (a) check if the train is out of room and we need a larger train or (b) actually put packages on a larger train. That's OK. For starting off, we will just have trains with one car and we won't overfill them. We will implement `upsizeIfNeeded()` soon.

1. Call `loadPackage()`. For now, this won't do anything since it is just a stub. Again, don't worry about it yet!

1. We have done a lot of work, so let's make some money now. Increase `revenue` by `SHIPPING_COST` since we have accepted (and loaded onto a train!) a package, which is work we charge customers for.

## Implement `loadPackage()`

The `loadPackage()` function will take care of loading a package into the appropriate car and then update `usage_` and the `operatingCost_`.

1. Earlier, we wrote a function to add packages to `Car`s. Let's use it. 

In general, a train might end up with some cars toward the front full, a car in the middle with room in it, and the rest of the cars empty.

```
(40, 12) [x][x][x][x]~[x][x][x][x]~[x][x][_][_]~[_][_][_][_]~
```

First, figure out which car is the car closes to the front that has room in it. Then, call **that** `Car`'s  `addPackage()`. For now, we can only have one car in our train, but how would you use the existing `Train` data members to figure out the index of the front-most car with room in it in the general case?

1. Increment the `usage_` variable.

1. Since loading a package is some amount of work that Quinn's company need to perform, increment `operatingCost` by `HANDLING_COST`.

1. Test that your function works by compiling and running with `valgrind`, using tests `testTrainAddAndOutput_01()`, `testTrainAddAndOutput_02()`, and `testTrainAddAndOutput_03()`.

## Implement `removePackage()`

Your function for removing a package from a train should do the following. This is not the only way, but this is the suggested algorithm.

1. The following steps should only happen if there are packages on the train. If we try to remove a package from an empty train, we should do nothing.

1. Decrement the `usage_` variable.

1. Earlier, we wrote a function to remove packages from `Car`s. Let's use it. Call the `Car` class's `removePackage()` function on the rear-most car that could have packages in it. For now, we can only have one car in our train, but how would you use the existing `Train` data members to figure out the index of that car in the general case?

1. Call `downsizeIfNeeded()`. Currently, `downsizeIfNeeded()` is a stub that does nothing, so we won't actually be able to (a) check if the train has a lot of empty room and we can switch to a smaller train or (b) actually move packages to a smaller train. That's OK. For starting off, we will just have trains with one car and we won't try to shrink them. We will implement `downsizeIfNeeded()` soon.

1. Test that your function works by compiling and running with `valgrind`, using tests `testTrainAddRemoveAndOutput_01()`, `testTrainAddRemoveAndOutput_02()`, `testTrainAddRemoveAndOutput_03()`, `testTrainRemoveEmpty_01()`.

## Implement `upsizeIfNeeded()`

At this point, we are going to take into account our two different train size-changing strategies. Our goal is to figure out if we need more space, and if so, use the `changeSize()` function to move all of the packages to a larger train. We have not yet implemented the `changeSize()` function, so it will actually do nothing at this point, but that is OK! 

Your `upsizeIfNeeded()` function should:

1. Determine if the last car on the train is full, and if so:

1. Determine if the train is a `BASIC` train, and if so, call `changeSize` with the current number of cars in the train **plus 1**. I.e. switch to a train with one more car.

1. Otherwise, if the train is a `SMART` train, call `changeSize` with the current number of cars **times two**! I.e. Switch to a train that is twice the size. (We will investigate why this is the 'smart' thing to do after we get it all working.)

## Implement `downsizeIfNeeded()`

We are again going to take into account our two different train size-changing strategies. We want to switch to a smaller train to avoid using up too much unnecessary space (memory).

Your `downsizeIfNeeded()` function should:

1. Determine if there is at least 1 car in the train. We don't ever want a train to have zero cars! If there is only 1 car, we should not downsize. Otherwise, do the following:

1. If the train is a `BASIC` train and the last car is empty, let's remove a single car by calling `changeSize()` with the current number of cars minus 1.

1. If the train is a `SMART` train and the number of packages on the train (`usage_`) is **less than or equal to one fourth** of the total current package capacity of the train, let's call `changeSize()` with the current number of cars **divided by two**. I.e. switch to a train that is *half* the size when we are at *one quarter* train capacity.

## Implement the `changeSize()` function

Now, we are finally going to be able to switch to larger or smaller trains. At this point, think about the memory model of a `Train`, the `Car`s in a train, and the `bins_`.  We strongly encourage you to draw lots of pictures! This step is going to involve some pointer manipulating. This outlined approach is not the only solution, but it is one that works. Feel free to look for better solutions!

Your `changeSize(size_t size)` function should:

1. Create a temporary pointer, say `oldCars`, that points to the same place in the heap as `cars_`.

1. Figure out how many `Car`s you are going to need to iterate over in order to move all the packages on the current `Cars` to the `newCars`, say, `numCarsToCopy`.

**Note** that computing out how many cars to copy might not be so obvious. Specifically, if there are three packages on a train with two cars, and we are using a `SMART` train, and we remove a package: 

```
[x][x][x][_]~[_][_][_][_]~
// remove package ...
[x][x][_][_]~[_][_][_][_]~
```

Then there should be a call to `changeSize()` occurring from `downsizeIfNeeded()`, because we are now at `1/4` capacity. The number of cars that will need to be copied during the downsizing is 1 and we end up with 1 car with two packages.

```
[x][x][_][_]~
```

1. We are going to start with a fresh train, so set `cars_` to a `new` memory location on the heap allocated to hold an array of `size` cars.

1. Set `numCars_` to be `size`.

1. We are going to start with a fresh train, so set `usage_` to `0`.

1. Iterate over the cars, (using `numCarsToCopy` to keep track)  and for every car in `oldCars_`
    - while the car is not empty
        - remove the package from the old car (call that car's `removePackage()` function)
        - load a package onto the new `cars_` of the train by calling `loadpackage()`

1. Clean up the old array pointed to by `oldCars_` so no memory is leaked on the heap.

## Test it all out!

Compile and use valgrind with tests
`testBasicUpsize_01()`,
`testBasicUpsize_02()`,
`testSmartUpsize_01()`,
`testSmartUpsize_02()`,
`testBasicDownsize_01()`,
`testBasicDownsize_02()`,
`testSmartDownsize_01()`,
`testSmartDownsize_02()`.

## To complete this part of the assignment

- Implement all of the `Train` functionality inside of the `train.cpp` file.

# Part 10: Interactive Experiments


## Background

In this part of the assignment, you will experiment with your implementation to explore the differences between the two train resizing strategies.

## Running Interactively

We have provided a function `interact(traintype ttype)` that will allow you to simulate sending an receiving packages. You can comment out all of the tests for now and uncomment the `interact(ttype)` function.

When this function runs, you can 

- type `s` and hit `enter` to send a package
- type `r` and hit `enter` to receive a package
- type `;` to stop interaction

You can run your code from the command line using a flag for `main` which is either a `B` to interact with a basic train or an `S` to interact with a smart train. You can still interact with the program when running with valgrind, which we recommend.

```
valgrind --leak-check=full ./main B
==130== Memcheck, a memory error detector
==130== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==130== Using Valgrind-3.13.0 and LibVEX; rerun with -h for copyright info
==130== Command: ./main B
==130== 
s
(4, 0) [x][_][_][_]~
s
(8, 0) [x][x][_][_]~
s
(12, 0) [x][x][x][_]~
s
(16, 0) [x][x][x][x]~
s
(20, 4) [x][x][x][x]~[x][_][_][_]~
r
(20, 8) [x][x][x][x]~
r
(20, 8) [x][x][x][_]~
r
(20, 8) [x][x][_][_]~
r
(20, 8) [x][_][_][_]~
r
(20, 8) [_][_][_][_]~
;
==130== 
==130== HEAP SUMMARY:
==130==     in use at exit: 0 bytes in 0 blocks
==130==   total heap usage: 10 allocs, 10 frees, 74,856 bytes allocated
==130== 
==130== All heap blocks were freed -- no leaks are possible
==130== 
==130== For counts of detected and suppressed errors, rerun with: -v
==130== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

## Using file redirection

Rather than typing each send and receive instruction, you can also send input from a file. You can cause the input to come from a file by using the `<` character

```
somecommand < inputfile
```

We have given some test files for you to try out in a `tests` directory, which you can run like this

```
valgrind --leak-check=full ./main B < tests/test-02
==132== Memcheck, a memory error detector
==132== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==132== Using Valgrind-3.13.0 and LibVEX; rerun with -h for copyright info
==132== Command: ./main B
==132== 
(4, 0) [x][_][_][_]~
(8, 0) [x][x][_][_]~
(12, 0) [x][x][x][_]~
(16, 0) [x][x][x][x]~
(20, 4) [x][x][x][x]~[x][_][_][_]~
(24, 4) [x][x][x][x]~[x][x][_][_]~
(28, 4) [x][x][x][x]~[x][x][x][_]~
(28, 4) [x][x][x][x]~[x][x][_][_]~
==132== 
==132== HEAP SUMMARY:
==132==     in use at exit: 0 bytes in 0 blocks
==132==   total heap usage: 8 allocs, 8 frees, 77,900 bytes allocated
==132== 
==132== All heap blocks were freed -- no leaks are possible
==132== 
==132== For counts of detected and suppressed errors, rerun with: -v
==132== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

## Explore worst cases for the `BASIC` train

The `BASIC` train will resize whenever possible. Experiment with the `BASIC` train and find a sequence of inputs that causes Quinn to lose money. I.e. the operating cost exceeds the revenue.

Create two input files that cause Quinn's operating cost to exceed the revenue. 

- One input file named `basic_worst_case_01` that never uses more than two cars.
- One input file named `basic_worst_case_02` that uses at least three cars.

You should create these files in the `tests` directory.

## Explore the behavior of the `SMART` train.

Can you come up with a sequence of inputs that causes Quinn to lose money when using a `SMART` train? 

Create a file called `smart_train_behavior` and 

- if you came up with a money-losing sequence, include it here
- if you cannot come up with such a sequence, write at least three sentences explaining why

## To complete this part of the assignment

Experiment with finding behaviors of the `BASIC` and `SMART` train that correspond to worst case inputs. 


# Part 11 : Check Your Submission

## Background

After all of the work you've done, it's important to make sure that your submission is in good shape, and that you won't lose points for silly things.

## To complete this part of the assignment

- **Run cpplint.** Run `cpplint *.cpp` and fix any remaining problems.

- **Check idioms.** Confirm that you have followed all of the CS70 idioms

- **Check if code works.** Confirm that your code compiles *in Docker* with no errors or warnings. (Run `make clean` and then `make our-movie` to force everything to recompile.) Re-run `cpplint` if you have to make changes to eliminate warnings.

- **Run git status.** Run `git status` in your source directory and review the output. Make sure that there aren't any modified files in your local working copy that haven't been committed/pushed.

- **Run git ls-files.** Run `git ls-files` in your source directory to confirm that the list of files being tracked by git look reasonable, i.e., that no superfluous files (compiled machine code, MacOS .DS_STORE files, etc.) have been accidentally added to the repository. In particular, you should not have anything in your frames directory (i.e., individual text files) or any `.gif` files in the repository. We will generate the final animation by running your `our-movie` program ourselves.

- **Submit to gradescope.** To turn in your assignment, submit your code on gradescope via GitHub Classroom. 


