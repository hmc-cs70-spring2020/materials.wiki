# Homework 2: Embroidery!

## Quick Start
* Due date: February 5, 2020 at 11:59pm
* Get the starter code from Github Classroom

## Overview

In this assignment, you'll use a C++ `Turtle` class to generate embroidery patterns that visualize data. At the end of the week, you'll have the opportunity to load one of your designs onto an embroidery machine to create a patch.

## Learning Goals: 

In this assignment, you will practice...
* Writing functions in C++
* Reading input from a file
* Working with statically-sized arrays of primitives
* Applying your CS skills to communicate information from other disciplines

## Reading
Before you begin, you should look at the following readings.

### C++ readings:

* Sections 1.5, 2.3.1, and 2.4 (up to but not including 2.4.1) of the *C++ Primer, 5th Edition*.

### Contextual Readings

The craft and technical practice of textile production has a long and interesting history in connection to computing. Read one of the following documents of your choosing (or both!) to gain some historical context for this assignment.

* Hilda Wove All Those Wires

* Jacquard's Web, Chapter 5 excerpt: From Weaving to Computing

## Grading
Your submission will be graded as follows:
* 95 points: Coding (completeness, correctness, clarity/style)
* 5 points: Correctly denoting all team members in Gradescope submission

It is particularly true this week that we reserve the right to give extra credit for particularly interesting or creative submissions. 

## Resources
* Help each other out! If you have resources or tips for other teams, add them to the appropriate Piazza tab for this assignment.

## Helpful Hints
* *Pair Programming:* Remember, you must work on coding and writing tests as a pair (two people physically present at a single computer.  You can (and probably should) read this assignment writeup and think about it before you meet, however.
* *Commit Early, Commit Often:* Remember to add and commit your files regularly!  In particular, don't forget to push them when you're finished.
* As a general rule (even outside CS 70!), *you should not add generated files* of any form (e.g., compiled machine code) to a repository when those files can be automatically produced from files already in the repository. This week, we will make an exception for the embroidery and image files you will create, since Gradescope makes it difficult for your grutors to view them otherwise. 



## libembroidery and `Turtle`

In this step, you will familiarize yourself with the C++ `Turtle` class. 
You'll use this class in later steps to visualize a data set of your choosing with embroidery. 


`libembroidery` is a C library that generates embroidery pattern files. 

The `Turtle` class is a CS70-specific wrapper to `libembroidery`. 
It provides an interface very similar to the [python](https://docs.python.org/3.3/library/turtle.html?highlight=turtle) `Turtle` that you may have used (e.g., in CS5). 

All of the functions you write this week will work with a `Turtle` object: 

```c++
Turtle t;
```

The full set of methods available for your `Turtle` object are outlined in the [Turtle Class Specification](Turtle-Specification). 

### Using CS70's Turtle in Your Code

All of the files in this week's assignment will need access to the `turtle` library, which can be included as: 

```
#include <cs70/turtle.hpp>
```


### Files in this Assignment

Your code for this week will be split into three files: 

* `embroidery.hpp` will *declare* all of the functions that you write. You will need to create this file; be sure to add include guards! 
* `embroidery.cpp` will *define* all of the functions that you write. You will need to create this file. Be sure to include `embroidery.hpp` at the top of this file. Since `embroidery.hpp` is a file that you are writing, you will include it with quotes instead of `<` and `>`: `#include "embroidery.hpp"`. 
* `homework2.cpp` will define the `main` function that *uses* the functions you write in `embroidery.cpp`. We've provided this file for you, but you will want to edit it to un-comment calls to each of the functions as you finish writing them.  Since `embroidery.hpp` is a file that you are writing, you will include it with quotes instead of `<` and `>`: `#include "embroidery.hpp"`. 

## Implementation Steps

### Create "stub" files

Before you do anything else, create `embroidery.hpp` and `embroidery.cpp` files with placeholders for writing all of your functions. Add ``#include <cs70/turtle.hpp>`` at the top of both of these files.

Your header file should *declare* all of the functions that you are going to write this week: 

```
void rect(Turtle& t, float width, float height);

void meetTurtle();

void plotOurData();

void plotYourData();
```

Your implementation file should *define* all of the functions you are going to write this week. For now, your implementations can be blank placeholders: 

```
void rect(Turtle& t, float width, float height) {

}

void meetTurtle() {

}

void plotOurData() {

}

void plotYourData() {

}
```

(The `&` after `Turtle` is very important in the two code snippets above. We don't know -- yet -- what it does, but be sure to include it when you write these lines in your own files!). Note that ``cpplint`` might complain about whitespace in these stubs; that's okay, we'll be filling them in later.

Eventually, your `embroidery.cpp` file will need to include the following additional headers.
 
```
#include <iostream>
#include <fstream>
#include <string>
#include <cstddef>
```

You should add them now so that you don't run into problems later. 

A useful concept in C++ is that of a `namespace`, which is a way for C++ to help avoid conflicts between variable and function names. For now, we will use the standard (`std`) namespace of C++ which includes many useful functions. If you do not tell C++ that you want to use that namespace, you would have to write things like `std::cout` and `std::endl`. If you add this line after your include statements

```
using namespace std;
```

you will be able to just write `cout` and `endl`, and save your fingers a little bit of typing.


### Compiling

At this point, your program doesn't really do anything, but it should still be possible to compile and link it all. Go ahead and try! You will also need to tell the *linker* that you are using functions from the `turtle`, `point`, and `libembroidery` libraries: 

```
clang++ -g -c -std=c++1z -Wall -Wextra -pedantic embroidery.cpp
clang++ -g -c -std=c++1z -Wall -Wextra -pedantic homework2.cpp
clang++ -lembroidery -lturtle -lpoint homework2.o embroidery.o -o homework2
```



### Your First Turtle functions

In `embroidery.cpp`, **write** a function called `rect` that takes three arguments: a `Turtle`, a width (as a float), and a height (as a float). Rect should use the `Turtle` to draw a rectangle. 

In order to write your `rect` function, you will need to consult the [Turtle Class Specification](Turtle-Specification) to decide which functions are useful for this task. For instance, to tell a turtle `t` to put the pen down, you would call `t.pendown()`. Some notes for drawing the rectangle:
* Assume the turtle starts positioned at the bottom-left corner of the rectangle it will be drawing.
* The position with coordinates ``(x+100, y+50)`` is ``100`` to the *right* and ``50`` *up* from ``(x,y)``
* Depending on which functions you use to move the turtle, you may not need to set direction or turn the turtle.

In `embroidery.cpp`, **write** a function `meetTurtle()`. Your function should start by declaring some constants: 

```
    const float PATCH_WIDTH = 50;
    const float PATCH_HEIGHT = 40;
    const int EDGE_STITCH_SIZE = 2;
    const int TEXT_STITCH_SIZE = 1;
    const float FONT_SIZE = 1.0;
    const float SATIN_DELTA = 0.3;
```

Then it should do the following: 

* Create a `Turtle` object
* Draw a satin-stitched rectangle that is `PATCH_WIDTH` wide, `PATCH_HEIGHT` tall, and has a stitch thickness of `EDGE_STITCH_SIZE`. Be sure to use your `rect` function! 
* Add three lines of satin-stitched text inside the rectangle that have a stitch thickness of `TEXT_STITCH_SIZE` and using ``FONT_SIZE`` for writing the lines: 
    * The initials of partner 1 in your group
    * A team name (choose something relatively short, so it will fit on your patch!)
    * The initials of partner 2 in your group
* Call the Turtle's `end()` method to finish the embroidery pattern
* Save the results to a file called `meet_turtle.dst`

### Converting file formats

The file format that our `Turtle` will create is a `.dst` file, which is readable by the department's embroidery machines. To make it easier to test your code as you work, the Docker image includes a tool called `convert` that will turn `.dst` files into `.svg` image files. 

To use `convert`, give the name of your embroidery file and the name of the output image file:

```
convert meet_turtle.dst meet_turtle.svg
```

The resulting file, `meet_turtle.svg`, should be viewable in your web browser. It's not a perfect replication of what your image will look like as an embroidery project, but it's close enough to be helpful. 

As you add to each of your functions this week, you should regularly write out your `Turtle`'s output to a `.dst` file, convert it to a `.svg` file, and view it in your browser. 

If it works, your resulting `meet_turtle.svg` file should look like: 

![Example of expected output](meet_turtle_example.png){width=200px height=200px}


... although the color on your image may be different than ours, since .dst files don't store color information. 

## To complete this part of the assignment

- **Create and add** the `embroidery.hpp` and `embroidery.cpp` files as described above.
- **Include** `embroidery.hpp` in `homework2.cpp`. 
- **Write** the `rect` function as described above.
- **Write** the `meetTurtle` function as described above. 
- **Add** `meet_turtle.dst` and `meet_turtle.svg` to your Github repository. 
- **Comment your code**. Add any necessary comments so that your code is easily readable. Make sure to change any provided comments if they are missing information or if they have become outdated. To help you yourself keep track of what's going on, we recommend adding/changing comments while you write the code. This step is just asking you to go through and see if there's anything you missed along the way.
- **No compiler warnings**. Make sure that the compiler does not generate any warning messages when you compile your code; fix the code to eliminate any such warnings.
- **Check your style**. Run `cpplint embroidery.cpp` (to check that the layout of your code conforms to CS 70 standards), and fix any problems that are reported.




## Hints

* Remember that *every time* you change `embroidery.cpp`, you need to recompile it *and* relink it before you can run it to test the results. (If you "fix" a bug in the code and the program doesn't behave differently, you probably forgot one or both of these steps.)

* We recommend you fix compiler warnings immediately, rather than waiting until the end. Even if most warnings are about issues that don't cause trouble in practice, sometimes warnings reflect very serious errors in your code!

* Similarly, `cpplint` is pretty picky about how you write your code, so your life will be better if you occasionally run it and correct the formatting as you go, rather than waiting until the end to fix dozens (or for larger programs, hundreds) of small annoying errors.

* When working on C++ code, sometimes your editor, like VS Code, will try to "help" you. For this assignment, it may complain to you that it does not find `<cs70/turtle.hpp>` on your system. This is OK, since VS Code does not really know what is inside of our special CS70 Docker image. When you compile inside of Docker, it will definitely be able to find `<cs70/turtle.hpp>`. 


\clearpage

## Part 2: Plot Our Data


In this step, you will use a `Turtle` object to plot a small data set. 

The resulting plot will be added to a rectangular patch by using your `rect` function from the previous step. 

## Implementation Steps

### Setup and reading in input data
You'll be writing the code for this part in the function `plotOurData()`. Your function should start by declaring the constants from the previous part as well as the following: 

```
    const int PLOT_STITCH_SIZE = 1;
    const int NUM_DATA_POINTS = 59;
    const string INPUT_NAME = "/home/student/data/hw2/us_population_growth.txt";
    const string OUTPUT_NAME = "our_data.dst";
```
Then create a statically-sized array of `float`s that is big enough to hold `NUM_DATA_POINTS` values. In this step you'll write code to read `NUM_DATA_POINTS` values from the file `INPUT_NAME` into your array of floats.

The data set you will plot in this part of the assignment is a text file with one floating point value per line. The values represent 59 years of U.S. population growth. 

To read values from the text file, you will need to create an `ifstream` (short for *input file stream*) object. You can use the *parameterized constructor* for the `ifstream` class that takes one argument: a string representing the name of the file to read from. 

Once you have your `ifstream` object, the `>>` operator will read one value at a time from the file. For example, if we have an `ifstream` called `inputFile` and a float called `myFloat`, the following line would read the first `float` from the file and store it in `myFloat`: 

```
      inputFile >> myFloat;
```
Once you have read all of the values from the file, you should call the `close` member function of your `ifstream` object to let the system know that you are done reading from the file. 

### Normalizing by the largest value

When you plot the data, you'll want it to be appropriately scaled when visualized in your patch. To accomplish this, you'll normalize the data by its largest value. You'll also be excluding the rectangular border for the patch from the available visualization space.  

You should implement a loop-based approach to finding the largest `float` in your array.

Since the height of your patch is fixed, we want to make sure that all of the data points we plot will fit on the patch. To do that, we will *normalize* all of the values so that they fall between `0` and the biggest available y-axis value. 

First, calculate the `available_height` on the patch: the `PATCH_HEIGHT` minus the size of the edge stitching, `EDGE_STITCH_SIZE`.  

Create a new statically-sized array of floats to store the normalized data values. 

Then, *scale* each float in your array of data values so that it falls between `0` and `available_height`.

### Plotting the points

Now you'll use the Turtle to draw a border for the plot and plot the data.

Create a `Turtle` object and draw a satin-stitched rectangle that is `PATCH_WIDTH` wide, `PATCH_HEIGHT` tall, and has a stitch thickness of `EDGE_STITCH_SIZE`. Be sure to use your `rect` function! 

Next you'll generate a line plot with the values from the normalized array of floats. To plot the data:
1. First, calculate how much `width` is available for each data point, and store that number in a variable. You will use that value to calculate the `x` position for each point in your plot. The total available width for *all* the points is `PATCH_WIDTH - EDGE_STITCH_SIZE`.
1. Get ready to plot: Lift the pen (so you can `jump` to the first plot point) and set the `Turtle`'s step size to  `PLOT_STITCH_SIZE`; satin stitch should still be on. 
1. Loop through the values in your normalized array of floats. For each, have the turtle `gotopoint(x, y)` where `x` is calculated from the available width for each point and `y` comes from the array of scaled floats. You'll likely want the points to start at a slight offset to the right so as not to overlap the rectangle border. It may take some trial and error to get the line plot roughly centered inside the rectangle.

Note: Be sure that after the `Turtle` goes to the location of the first data point, the pen is down. 
Otherwise, you won't see any of the points you plot! Also, these directions assume the `Turtle`'s position at the end of `rect()` is the bottom left corner of the rectangle. 

### Annotate the plot

We can add labels to interesting points in our plots. For this step, label the peak in the middle of the plot with the year it corresponds to, `"1992"`. You can achieve this by using `gotopoint()` and choosing a point to write the text. Aim to have the beginning of the first `9` of `1992` aligned vertically with the middle peak; again, this may take some trial and error. You can view our example patch below in the next step.
 

### Save the plot to a file

Save the resulting embroidery pattern to `our_data.dst`. Then convert the pattern to `our_data.svg` and confirm that it looks right. When you are done, your patch should look like: 

![Example Plot](our_data_example_width_adjusted.png){width=200px}



## To complete this part of the assignment

- **Write** the `plotOurData` function as described above.
- **Add** `our_data.dst` and `our_data.svg` to your Github repository. 
- **Comment your code**. Add any necessary comments so that your code is easily readable. Make sure to change any provided comments if they are missing information or if they have become outdated. To help you yourself keep track of what's going on, we recommend adding/changing comments while you write the code. This step is just asking you to go through and see if there's anything you missed along the way.
- **Fix compiler warnings**. Make sure that the compiler does not generate any warning messages when you compile your code; fix the code to eliminate any such warnings.
- **Check your style**. Run `cpplint embroidery.cpp` (to check that the layout of your code conforms to CS 70 standards), and fix any problems that are reported.


## Hints

* Remember that *every time* you change `embroidery.cpp`, you need to recompile it *and* relink it before you can run it to test the results. (If you "fix" a bug in the code and the program doesn't behave differently, you probably forgot one or both of these steps.)

* We recommend you fix compiler warnings immediately, rather than waiting until the end. Even if most warnings are about issues that don't cause trouble in practice, sometimes warnings reflect very serious errors in your code!

* Similarly, `cpplint` is pretty picky about how you write your code, so your life will be better if you occasionally run it and correct the formatting as you go, rather than waiting until the end to fix dozens (or for larger programs, hundreds) of small annoying errors.

* Want to look at the provided data? The data is located in the Docker image in `/home/student/data/hw2/`. If you want to take a look at it to make sure you are correctly reading data, you can use the `cat` command which is short for 'con**cat**enate'. This command concatenates files and dumps them to the terminal. So, on the Docker command line you can try

```
cat /home/student/data/hw2/us_population_growth.txt
```

* Some other useful Linux commands, similar to `cat`, for looking at files on the command line are `head`, `tail`, and `more`. Feel free to try them out:

```
head /home/student/data/hw2/us_population_growth.txt
tail /home/student/data/hw2/us_population_growth.txt
more /home/student/data/hw2/us_population_growth.txt
```


## Part 3: Plot Your Data


In this step, you will find a data set that you're interested in.  Then, you will plot or visualize your data in a patch in any way that you like. 

### Plotting Your Data

Write a function `plotYourData()`. It should be modeled after `plotOurData`, so we recommend debugging that function before you start this one. 

You have a large degree of freedom in completing this part. The only constraints we are imposing are: 

* Your data set should have at least 50 values, and should be submitted as a plain text file with your code.
* Your data set should be saved in a file called `your_data.txt` . If you choose to use one of the provided data sets, make a copy in your embroidery/ directory called `your_data.txt`. 
* Your resulting visualization should fit in a patch that is no more than `50x50`. 
* You should have a satin-stitched edge around your patch. You can do a square or rectangle, but you might also consider another shape like a circle. 
* You should plot or in some other way visualize your data. You can do a line plot like we did for the previous part, but you might also consider an alteranative way of visualizing the numbers in your own data set. 

Your visualization should generate a file called `your_data.dst`, which you will convert to an image file called `your_data.svg`. 

## To complete this part

* **Generate** a data visualization patch as described above by writing the `plotYourData()` function. 
* **Add the files** `your_data.txt`, `your_data.dst`, and `your_data.svg` to your GitHub repository. 

## Hints

* We've provided a couple of data sets in the `/home/student/data/hw2/` directory. If you'd like to use one of those, be sure to do something new or creative for your visualization! 

* If you want to find your own data set, some places to look include [datahub](https://datahub.io), [the World Bank](https://data.worldbank.org), [climate.gov](https://www.climate.gov/maps-data/datasets), and [NOAA](https://www.ncdc.noaa.gov/). You shouldn't feel limited to those, however; we're excited to see what data *you* find and share! 

* Remember that *every time* you change `embroidery.cpp`, you need to recompile it *and* relink it before you can run it to test the results. (If you "fix" a bug in the code and the program doesn't behave differently, you probably forgot one or both of these steps.)

* We recommend you fix compiler warnings immediately, rather than waiting until the end. Even if most warnings are about issues that don't cause trouble in practice, sometimes warnings reflect very serious errors in your code!

* Similarly, `cpplint` is pretty picky about how you write your code, so your life will be better if you occasionally run it and correct the formatting as you go, rather than waiting until the end to fix dozens (or for larger programs, hundreds) of small annoying errors.

## Part 4: Check Your Submission

After all of the work you've done, it's important to make sure that your submission is in good shape and that you won't lose points for silly things. 

## To complete this part of the assignment

- **Check your style**. Run `cpplint` on your .cpp file, and fix any remaining problems.

- **Check your idioms**.  Make sure that your code follows all of the [[CS70 idioms|CS70-Idioms]].

- **Turn in code that compiles**. Confirm that your code compiles in the docker image with no errors or warnings. (Re-run `cpplint` if you made changes.)

- **Submit all required files**. Run `git status` in your source directory and review the output. Make sure that there aren't any modified files in your local working copy that haven't been committed/pushed.

- **Don't submit unnecessary files**. Run `git ls-files` in your source directory to confirm that the list of files being tracked by git look reasonable, i.e., that no superfluous files (compiled machine code, MacOS .DS_STORE files, etc.) have been accidentally added to the repository.

- **Turn in your work**. Submit your code on [Gradescope](https://www.gradescope.com) by navigating to the submission page for this assignment and uploading files from your GitHub repository.


