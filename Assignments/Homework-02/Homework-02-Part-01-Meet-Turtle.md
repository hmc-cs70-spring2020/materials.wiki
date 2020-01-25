## Background

In this step, you will familiarize yourself with the C++ `Turtle` class. 
You'll use this class in later steps to visualize a data set of your choosing with embroidery. 

### libembroidery and `Turtle`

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
* You do not need to set the direction first, but you may need to turn at the corners after the turtle starts drawing.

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

[[/Assignments/Homework-02/meet_turtle_example.png]]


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

## Next Step

Move on to the next step of this assignment.
[[Part 2: Plot Our Data|Homework-02-Part-02-Plot-our-data]]

## Contents

1. [[Meet Turtle|Homework-02-Part-01-Meet-Turtle]] 
1. [[Plot Our Data|Homework-02-Part-02-Plot-Our-Data]]
1. [[Plot Your Data|Homework-02-Part-03-Plot-Your-Data]]
1. [[Check Your Submission|Homework-02-Part-04-Check-your-submission]]