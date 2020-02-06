## Background

Now it's time to make your own `Makefile`! The `Makefile` will contain all the compilation and linking steps to make an executable called `our-movie`. You and your partner (together or individually) should complete the written questions in Part 01 before working on this part.

In the `asciimation` directory, there's a file called `our-movie.cpp` that contains a `main` function. 
There are also two pairs of header/implementation files: 

* `sprite.cpp` and `sprite.hpp`, which you'll use to create ASCII art-based "characters",
* `asciimation.cpp` and `asciimation.hpp`, which you'll use to coordinate the "characters" on the screen

Also note that the `segfault-generator` directory contains an example `Makefile`, as well as the [compilation case study](https://github.com/MatthewCalligaro/CS70Textbook/tree/master/compilation).

## To complete this part of the assignment

- **Create Makefile.** Create a `Makefile` in the `asciimation` directory with all of the commands you'll need to compile the `our-movie` executable. You will be graded on how "well" the `Makefile` performs, such as _only_ compiling what's _necessary_ for any given change, and _actually_ compiling what's necessary for any given change. 

- **Include the `all` and `clean` targets**. You should have targets `all:` and `clean:` in your `Makefile`.  

You may find it helpful to refer to the [[CS70 Makefile wiki page|Makefiles]] or Chapter 1.3 of the [CS70 textbook](https://github.com/MatthewCalligaro/CS70Textbook).

## Helpful Hints

* You should be able to successfully run `make` to generate any of the `.o` files now, and to link the `.o` files together into the executable `our-movie`, though you will get some warnings about unused variables. Those should go away once you fill in the relevant blocks of code.
* Contrary to just about everywhere else in your repo, you will be using "tab"s in your Makefile.  Make requires that the line below the target and dependencies is a literal tab character followed by the command it should run.  Check the example Makefile you were given for examples. Note that in the bottom bar in VS Code there is a convenient way to switch between using tabs/spaces for a given file.
* Remember that a header file can include another header file. If a .cpp file includes a .hpp file that includes another .hpp file, it depends on *both* of them! That is, if either header file changes, the .cpp file should be recompiled to stay up-to-date.
* You don't have to use the fancy tricks described on the Makefile wiki page (or any of the terrifying shortcuts found on the internet) for now - if your `Makefile` doesn't use any fancier tricks than the one provided for `segfaultGenerator`, that's fine.
* Like Homework 1, ASCIImation uses `opencv`, this time to generate a video. The video parts of `opencv` need access to more parts of the library. If you give the name `OPENCV_LIBS` to all of those libraries at the top of your Makefile, like this: 

  ```
  OPENCV_LIBS=-lopencv_imgcodecs -lopencv_core -lopencv_imgproc -lopencv_video -lopencv_videoio
  ```

  then you can link all of the extra libraries in at once by adding all of those libraries with the name `OPENCV_LIBS`. If `generateSegfault` required `opencv` (which it doesn't, but just as a hypothetical), you'd do the following:
  ```
  clang++ -o generateSegfault -g -std=c++11 -pedantic -Wall -Wextra generateSegfault.o helloSayer.o $(OPENCV_LIBS)
  ```

## Next Step

Move on to the next step of this assignment.

[[Part 3: Define the Sprite Class|Homework-03-Part-03-Define-The-Sprite-Class]]

## Instructions

1. [[Written Questions|Homework-03-Part-01-Written-Questions]]
1. [[Make Your Makefile|Homework-03-Part-02-Make-Your-Makefile]]
1. [[Define the Sprite Class|Homework-03-Part-03-Define-The-Sprite-Class]]
1. [[Define the Asciimation Class|Homework-03-Part-04-Define-The-Asciimation-Class]]
1. [[Add Asciimation Display Functions|Homework-03-Part-05-Add-Asciimation-Display-Functions]]
1. [[Make Your First Asciimation|Homework-03-Part-06-Make-Your-First-Asciimation]]
1. [[Make It Your Own!|Homework-03-Part-07-Make-It-Your-Own]]
1. [[Check Your Submission|Homework-03-Part-08-Check-Your-Submission]]

(Back to [[Homework 3 Homepage|Homework-03-Writeup]])
