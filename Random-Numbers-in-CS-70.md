# Random Numbers

It is often useful to generate a random number. Perhaps you want to simulate a stochastic process, or maybe you need to randomly decide where you should insert an item into a data structure. There are many ways generate random numbers in C++. 

## Do not use `rand()` in CS70.

The most obvious option is to use the `rand()` function that is part of the standard library, but this is known to be a pretty bad random number generator for reasons we won't go into here. Don't use it. 

In addition, running `cpplint` on code that does use `rand()` will generate an error to remind you not to use it.

## The CS70 Random Number Library

For CS70, we have provided a simple library for generating random numbers. Our library is a wrapper for a very robust pseudorandom number generator. It is included in the CS70 student Docker image.

Our library generates **rand**om **u**nsigned **int**egers with **32** bits. Hence, it is named `randuint32`.

In order to use `randuint32`, you need to include the header in the file where you want to use it:

```C++
#include <cs70/randuint32.hpp>
```

## The CS70 Random Number Library Interface

We provide the following functionality:

* `RandUInt32()`: a default constructor. A default constructed `RandUInt32` object will generate a **different random sequence** of numbers every time it is used.

* `RandUInt32(size_t seedval)`: a parameterized constructor. A `RandUInt32` constructed with a given `seedval` will generate **the same random sequence** every time it is used. This is very useful for debugging purposes. 

* `get()`: calling a `RandUInt32` object's `.get()` function with no parameters will return the next pseudo-random unsigned int in the range [0, 2^32 - 1].

* `get(size_t max)`: calling a `RandUInt32` object's `.get(max)` function with the `max` parameter will return the next pseudo-random unsigned int in the range [0, max - 1].

## Compiling

In order to compile, you will need to link with the library by adding `-lranduint32` to your linking step. For example, this is the Makefile for the following two examples.

```
all: rand-test dice

rand-test: rand-test.o
        clang++ -lranduint32 rand-test.o -o rand-test

rand-test.o: rand-test.cpp
        clang++ -c -o rand-test.o rand-test.cpp

dice: dice.o
        clang++ -lranduint32 dice.o -o dice

dice.o: dice.cpp
        clang++ -c -o dice.o dice.cpp

clean:
        rm -rf dice.o rand-test.o
```

## Example 1: Generating repeatable or non-repeatable pseudo-random sequences

This example shows how to use `RandUInt32` in two different ways to generate random sequences. 

```C++
#include <iostream>
#include <cs70/randuint32.hpp>

int main() {
  // We are going to generate some number of random samples
  const size_t NUM_TO_GENERATE = 10;

  // Let's generate numbers between 0 and 99
  const size_t RAND_RANGE = 100;

  // Using a specified seed, we can create a pseudorandom
  // number generator that always produces the same
  // random-seeming sequence on every run of the program
  //
  // This is good for debugging programs that need to use
  // random numbers so that you get the same 'random'
  // sequence while you test your code
  size_t SEED = 17;

  // pass the seed to to construct a CS70random object
  RandUInt32 rng_repeatable{SEED};

  // We can now generate the same sequence each time we run the program
  std::cout << "Reproducible pseudorandom sequence:" << std::endl;
  for (size_t i = 0; i < NUM_TO_GENERATE; ++i) {
    std::cout << rng_repeatable.get(RAND_RANGE) << " ";
  }
  std::cout << std::endl;

  // If we do not pass a seed to the constructor, we will get
  // a different random sequence every time we run the program
  RandUInt32 rng_nonrepeatable;

  // We can now generate a different sequence each time we run the program
  std::cout << "Different pseudorandom sequence for every run:" << std::endl;
  for (size_t i = 0; i < NUM_TO_GENERATE; ++i) {
    std::cout << rng_nonrepeatable.get(RAND_RANGE) << " ";
  }
  std::cout << std::endl;



  return 0;
}
```

Running the code two times gives these results. Notice the reproducibility of the first method each time the program is run.

```
cs70 DOCKER > ./rand-test
Reproducible pseudorandom sequence:
59 85 51 42 10 69 8 13 22 55 
Different pseudorandom sequence for every run:
98 44 69 70 76 6 85 30 58 96 
cs70 DOCKER > ./rand-test
Reproducible pseudorandom sequence:
59 85 51 42 10 69 8 13 22 55 
Different pseudorandom sequence for every run:
78 58 82 34 97 25 92 35 58 88 
```

## Example 2: Simulating a dice rolling game

In this example, we simulate rolling a die many times, trying to get a winning number. We count the number of times we win and get a point, and then estimate the winning probability. 

```C++
#include <iostream>
#include <cs70/randuint32.hpp>

int main() {

  // Let's simulate a game where we are trying to roll
  // a die and get the winning number 
  const size_t NUM_OF_DICE_ROLLS = 1000;
  const size_t DICE_SIDES = 6;
  const size_t WINNING_NUMBER = 2;

  // create a random number generator with no seed
  RandUInt32 rng_nonrepeatable;

  size_t num_wins = 0;

  for (size_t i = 0; i < NUM_OF_DICE_ROLLS; ++i){
    unsigned int dice_roll = rng_nonrepeatable.get(DICE_SIDES);
    if (dice_roll == WINNING_NUMBER){
      // you get 1 point for rolling the winning number
      std::cout << 1;
      ++num_wins;
    }
    else{
      // you get 0 points for rolling anything else
      std::cout << 0;
    }
  }

  std::cout << std::endl << std::endl;

  std::cout << "You won " << num_wins << " points out of ";
  std::cout << NUM_OF_DICE_ROLLS << " trials." << std::endl << std::endl;

  std::cout << "Hence, this simulation estimates the winning probability as" << std::endl;
  std::cout << num_wins << " / " << NUM_OF_DICE_ROLLS << " = ";
  // notice that we cast the numerator to a double (instead of size_t)
  // by multiplying num_wins by 1.0. Otherwise, we would get
  // integer division and have a value of 0 for the result!
  std::cout << (1.0 * num_wins / NUM_OF_DICE_ROLLS) << std::endl;
  return 0;

}
```

Running this program gives the following output:

```
cs70 DOCKER > ./dice     
0000001000001000000001000000001010000000100000100010000000000111000100000000000000000000000100010010000000000000111000101000000010010000000011000000010000000000000010000010000001010000010000001010010010000000000001001001010000000000001000100000000000000000000001010000100100001010010100000100011000100010000000010000000000101000000000000000000000000010010001001001100110101000001000000100010010000000001000000000101000000000100000000011000110000000110000000100000010110000100100100000010000000000000011000000000010010001100000000000001000000000000001011100000010000010000100000010000100000000000100000000001010000100000000000000000110000000000000000000000010000000000010000000100000001001101100011011000000000000111010000000000000100000001000000000000010110000001100000010000000000010010000000010001000010001010000100001110000001000000000000100000000000010000000100001011000000000001000000000001101110000000100010000000100000110001010000000000000100000100000000000000010000000000000000001100010000000

You won 171 points out of 1000 trials.

Hence, this simulation estimates the winning probability as
171 / 1000 = 0.171
```


## More details

You do not need to know this in order to use the library, but in case you are curious you can keep reading.

Our library is a wrapper for the Mersenne Twister pseudo-random generator of 32-bit numbers with a state size of 19937 bits. It is part of the standard library as `std::mt19937`. It a much better random number generator than the `rand()` function, but has a somewhat more complicated interface. We have created the CS70-specific `RandUInt32` library in order to expose a simpler interface to the `mt19937` generator. If you would like to learn more, you can check out the details on the 
[C++ mt19937 Documentation Reference Page](http://www.cplusplus.com/reference/random/mt19937/).