## Background

In this step, we will fill in the definition for an `Asciimation` class. It will contain a single `Sprite` object that it'll draw to the screen. It will also keep track of where that sprite is on the screen. 

The class has the following private data members:

* An `int` called `numRows_` that stores the height (in rows of characters) of the animation video that will be generated. 
* An `int` called `numCols_` that stores the width (in columns of characters) of the animation video that will be generated. 
* An `int` called `rowHeight_` that stores the height (in pixels) of each row of characters in the animation video that will be generated.
* An `int` called `colWidth_` that stores the width (in pixels) of each row of characters in the animation video that will be generated. 
* A `Sprite` object called `sprite_` that will be displayed (our one and only "actor"!)
* An `int` called `spriteCurrentRow_` that stores the row where the top-left corner of the sprite should be drawn on the animation frame. 
* An `int` called `spriteCurrentCol_` that stores the column where the top-left corner of the sprite should be drawn on the animation frame.
* A `static const int` called `COLORTYPE` that will tell opencv how we are storing images: the (opencv-defined) constant `CV_8UC3`. 
* A `static const int` called `FONT` that will tell opencv which font to write characters with: the (opencv-defined) constant `cv::FONT_HERSHEY_PLAIN`.

Your `Asciimation` class should also have a parameterized constructor that takes in initial values for `numRows_`, `numCols_`, `rowHeight_`, and `colWidth_`, 
along with the name of a file with the content of a `Sprite` and then uses that file name to initialize its `Sprite` data member. 

The `Sprite` should begin centered vertically on the screen, and just off the left side of the screen horizontally so that initially no characters are shown. You will need to determine which row and column this corresponds to.

Finally, the `Asciimation` class has two public member functions: 

* `generateMovie`, which will handle the top-level process of creating an animation file, and
* `addFrame`, which will add one frame of animation at a time to the animation object. 

You will implement those member functions in the next step. 

## To complete this part of the assignment

- **Implement constructor.** Implement the parameterized `Asciimation` constructor in `asciimation.cpp`.


## Helpful Hints
* Remember that the default constructor for the `Sprite` class is
  disabled! When (and how) should we initialize the `Sprite` data
  member so that not having a default constructor won't cause us
  problems?
* Once you've finished this step, you should be able to compile and link everything again -- but you will still get warnings about unused variables, since you haven't implemented everything in the `Asciimation` class yet. 

## Next Step

Move on to the next step of this assignment.

[[Part 5: Add Asciimation Display Functions|Homework-03-Part-05-Add-Asciimation-Display-Functions]]

(Back to [[Homework 3 Homepage|Homework-03-Writeup]])