## Background

In this part of the assignment, you will implement the functionality of the train in the file `train.cpp`.

## Implementation Steps

### Implement the constructor, destructor, and operator<<

#### The `Train::Train(traintype type)` parameterized constructor
You should now write code to fill in the stub that you previously wrote. The train constructor should do the following:

1. Initialize `cars_` to be the value of a `new` memory address on the heap containing an *array* with room for **exactly one** car. 
1. Set `numCars_` to be `1`.
1. Set `usage_` to be `0`.
1. Set `revenue_` to be `0`.
1. Set `operatingCost_` to be `0`.
1. Set `type_` to be the value of the input parameter `type` (which will be either `BASIC` or `SMART`).

#### The `Train::~Train()` destructor

The `~Train()` destructor should free up any dynamically memory that was created. 

#### The `train` `operator<<` function

By implementing the `operator<<` you can pass a `Train` to any kind of `<<` output stream operator (like `cout` or an `fstream` object for writing to files). 

Your code should look something like:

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

#### Check your code so far
1. Confirm that your code still compile using your `Makefile`
1. Uncomment the first two `Train` test functions in `main.cpp`: `testCreateTrain()` and `testOutputTrain_1()`.
1. Confirm that your code compiles with your Makefile and fix any compiler errors,
1. Run your code with `valgrind` and fix any memory errors and any problems with the correctness of the output you see.


### Implement functions for adding packages

#### Write `addPackage`

Adding a package to the train will include: adding more cars if necessary to add another package, loading the package, and updating `revenue` to reflect the charge to the customer. Your function for adding a package to a train should do the following:

1. Call `upsizeIfNeeded()`. Currently, `upsizeIfNeeded()` is a stub that does nothing, but for now assume it works correctly and adds more train cars if there isn't currently room. <!--so we won't yet be able to (a) check if the train is out of room and we need a larger train or (b) actually put packages on a larger train. That's OK. For starting off, we will just have trains with one car and we won't overfill them.--> We will implement `upsizeIfNeeded()` soon.
1. Call `loadPackage()`. For now, this won't do anything since it is just a stub. Again, don't worry about it yet!
1. We have done a lot of work, so let's make some money now. Increase `revenue` by `SHIPPING_COST` since we have accepted (and loaded onto a train!) a package, which is work we charge customers for.

#### Write `loadPackage`

The `loadPackage()` function will take care of loading a package onto the appropriate car and then update `usage_` and the `operatingCost_`. Train cars are always filled from left to right. In general, a train might end up with some cars toward the front full, a car in the middle with room in it, and the rest of the cars empty, e.g.:
```
(40, 12) [x][x][x][x]~[x][x][x][x]~[x][x][_][_]~[_][_][_][_]~
```

1. We'll leverage the function we wrote earlier for adding packages to a a `Car`.
First, figure out which car is the car closest to the front of the train that has room in it. Then, call **that** `Car`'s  `addPackage()`. <!--For now, we can only have one car in our train--> Think about how would you use the `Train` data members to determine the index of the front-most car with room in it.
1. Increment the `usage_` variable.
1. Since loading a package is some amount of work that Quinn's company need to perform, increment `operatingCost` by `HANDLING_COST`.

#### Check your code so far

Test that your function works by compiling and running with `valgrind`, using tests `testTrainAddAndOutput_01()`, `testTrainAddAndOutput_02()`, and `testTrainAddAndOutput_03()`.

### Implement functions for removing packages

#### Write `loadPackage`

Your function for removing a package from a train will remove a package from a **non-empty** train (otherwise do nothing!). update the `usage_` accordingly, and decrease the number of train cars if necessary. In particular, your function should:

1. Decrement the `usage_` variable.
1. Call the `Car` class's `removePackage()` function on the rear-most car that could have packages in it. <!--For now, we can only have one car in our train, but--> Think about how would you use the `Train` data members to figure out the index of that car.
1. Call `downsizeIfNeeded()`. Currently, `downsizeIfNeeded()` is a stub that does nothing, but assume it works correctly. <!--, so we won't actually be able to (a) check if the train has a lot of empty room and we can switch to a smaller train or (b) actually move packages to a smaller train. That's OK. For starting off, we will just have trains with one car and we won't try to shrink them.--> We will implement `downsizeIfNeeded()` soon.


#### Check your code so far
Test that your function works by compiling and running with `valgrind`, using tests `testTrainAddRemoveAndOutput_01()`, `testTrainAddRemoveAndOutput_02()`, `testTrainAddRemoveAndOutput_03()`, `testTrainRemoveEmpty_01()`.

### Implement functions for changing the size of the train

#### Write `upsizeIfNeeded()`
At this point, we are going to take into account our two different train size-changing strategies. Our goal is to figure out if we need more space, and if so, use the `changeSize()` function to move all of the packages to a larger train. We have not yet implemented the `changeSize()` function, so it will actually do nothing at this point, but that is OK! 

Your `upsizeIfNeeded()` function should determine if the last car on the train is full, and if so:
1. If the train is a `BASIC` train, and if so, call `changeSize` with the current number of cars in the train **plus `Train::BASIC_SIZE_CHANGE`**. I.e. switch to a train with `BASIC_SIZE_CHANGE` more cars.
1. Otherwise, if the train is a `SMART` train, call `changeSize` with the current number of cars **times `Train::SMART_SIZE_CHANGE`**! I.e. Switch to a train that is `SMART_SIZE_CHANGE` times the size. (We will investigate why this is the 'smart' thing to do after we get it all working.)

#### Write `downsizeIfNeeded()`

We are again going to take into account our two different train size-changing strategies. We want to switch to a smaller train to avoid using up too much unnecessary space (memory).

Your `downsizeIfNeeded()` function should **only downsize if there is more than one car**. To downsize:

1. If the train is a `BASIC` train and the last car is empty, let's remove cars by calling `changeSize()` with the current number of cars **minus `Train::BASIC_SIZE_CHANGE`**.
1. Otherwise, if the train is a `SMART` train and the number of packages on the train (`usage_`) is **less than or equal to `1/Train::SMART_DOWNSIZE_THRESHOLD`** of the total current package capacity of the train, let's call `changeSize()` with the current number of cars **divided by `Train::SMART_SIZE_CHANGE`**. E.g.,. switch to a train that is *half* the size when we are at *one quarter* train capacity.

#### Write `changeSize()`
Now we are finally going to be able to switch to larger or smaller trains. An important consequence of switching trains is that there is a *handling cost* for Quinn to transfer the packages from one train to another. To correctly capture this cost, you'll see below that you'll need to use `removePackage()` and `loadPackage().`<!-- At this point, think about the memory model of a `Train`, the `Car`s in a train, and the `bins_`.  We strongly encourage you to draw lots of pictures! This step is going to involve some pointer manipulating.--> This outlined approach is not the only solution, but it is one that works. Feel free to look for alternate solutions!

Your `changeSize(size_t size)` function should:

1. Create a temporary pointer, say `oldCars`, that points to the same place in the heap as `cars_`.
1. Figure out how many `Car`s you are going to need to iterate over in order to move all the packages on the current train to the new train, say, `numCarsToMove`. Depending on your approach, computing `numCarsToMove` *could* be tricky, see hints section below.

1. We are going to start with a fresh train, so:
    - Set `cars_` to a `new` memory location on the heap allocated to hold an array of `size` cars.
    - Set `numCars_` to be `size`.
    - Set `usage_` to `0`.
1. Iterate over the cars, (using `numCarsToMove` to keep track)  and for every car in `oldCars`
    - while the car is not empty
        - remove the package from the old car (call that car's `removePackage()` function)
        - load a package onto the new `cars_` of the train by calling `loadpackage()`

1. Clean up the old array pointed to by `oldCars` so no memory is leaked on the heap.

#### Check your code so far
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

## Helpful Hints
- Computing how many cars to move might not be so obvious. Specifically, if there are three packages on a train with two cars, and we are using a `SMART` train, and we remove a package: 

```
    [x][x][x][_]~[_][_][_][_]~
    // remove package ...
    [x][x][_][_]~[_][_][_][_]~
```

Then there should be a call to `changeSize()` occurring from `downsizeIfNeeded()`, because we are now at `1/4` capacity. The number of cars that will need to be copied during the downsizing is 1 and we end up with 1 car with two packages.

```
    [x][x][_][_]~
```


## Next Step

Part 10: [[Interactive Experiments|Homework-04-Part-10-Interactive-Experiments]]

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
