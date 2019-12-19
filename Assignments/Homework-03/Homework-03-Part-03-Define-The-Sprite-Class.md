## Background

[Sprites](https://en.wikipedia.org/wiki/Sprite_(computer_graphics)) are normally colorful little creatures, but for us they'll just be a simple ascii image.

In this step, we will define a new `Sprite` class. A sprite is a collection of characters which will be displayed in our asciimation. Together, this collection of characters forms an image which we will eventually move around the screen as it is displayed.

The `Sprite` class is, conceptually, a wrapper around one thing: a fixed-size image, where the width denotes the number of columns and the height denotes the number of rows.

The `Sprite` class should have the following public data members:

* A static, constant int `SPRITE_WIDTH` that stores the (fixed) width of Sprites we can support. 
* A static, constant int `SPRITE_HEIGHT` that stores the (fixed) height of Sprites we can support,

along with one private data member:

* An array of characters of length `SPRITE_WIDTH * SPRITE_HEIGHT` called `contents_` that holds the contents of the image.

To build our asciimations, non-Sprite objects will need to be able to read the contents of our sprites. That information is stored in a private data member, which is good—it means that other objects can't change it unless we let them! We will provide access to the contents through the public `getCharAt(int row, int col)` member function that returns the `cth` character in the `r th` row of the sprite’s character array.

We've given you the start of a parameterized constructor for a `Sprite`. It takes one parameter: a reference to a string that represents the filename containing the characters we should read into the `Sprite`'s contents.  This file will always contain three lines: the sprite width, the sprite height, and the characters of the sprites.  Since we assume a constant sprite size of `SPRITE_WIDTH` by `SPRITE_HEIGHT`, you can ignore the first two lines.  

The parameterized constructor is currently unfinished.  It is up to you to complete it so that it creates a valid `Sprite` object. 

## To complete this part of the assignment
- **Finish the parameterized constructor.**
- **Implement getCharAt.** Add the declaration and implementation of `getCharAt` function. 
- **Disable default constructor.** It won't make any sense to have default `Sprites`, so disable the default constructor. 


## Helpful Hints

* For the `getCharAt` function, a little array arithmetic should get you the right offset into the one-dimensional character array.
* You might think about what you want your `getCharAt` function to do if it's given an invalid row or column. From the standpoint of the assignment specification, that behavior is undefined. One option is to assume that you'll always get good inputs. But other choices might make debugging easier. For example, you might choose a deterministic character that you'll always return if you get bad inputs to the function. Or you might throw an error (take a look at the starter code for `asciimation.cpp`, which generates an error if it can't read from the Sprite file). Your choice here won't affect your grade, but might make your coding process smoother. 
* Once you disable the default constructor, note that you will not be able to compile `asciimation.o` until you finish step 4, since the starter code we gave you will try to call the default `Sprite` constructor. (Why and where do you think that is happening?)

## Next Step

Move on to the next step of this assignment.

[[Part 4: Define the Asciimation Class|Homework-03-Part-04-Define-The-Asciimation-Class]]

(Back to [[Homework 3 Homepage|Homework-03-Writeup]])