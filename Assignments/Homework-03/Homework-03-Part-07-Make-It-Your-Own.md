## Background and Implementation

Now it's time to let your creativity run free! The code you submit should generate your own animation, with one or more of the variations suggested below.

You'll be implementing your variation in `makeYourMovie` in `our-movie.cpp`.

Suggested variations:

* Create a new ASCII image as a plain text file and add it to the `sprite-images` directory. Have `makeYourMovie` use that `Sprite` object instead of the CS70-provided one. The text files that Sprites are stored in contain a single line of 400 characters, which display the sprite when they're wrapped appropriately. 
* Use the CS70-provided `Sprite` in `makeYourMovie`, but instead of setting the font color, background color, and text scaling to be the same for every frame and for every character, make them dynamic. 
* Have another idea? Get the go-ahead from one of your instructors first, but we'll probably be excited to see what you come up with! 

## To complete this part of the assignment 

- **Choose an extension.** Fill in `makeYourMovie` with an Asciimation that generates a movie using one or more of the extensions above. Be sure that `main` calls *only* `makeYourMovie`.


## Helpful Hints

* If you add a new `Sprite` image file, remember to *add* your new file to your repository, so that we can see it! 
* The text files in which sprites are stored be a single a line that contains the (exactly 400) characters needed to draw the sprite (i.e., for 40 columns and 10 rows). You can take a look at the `mystery1.txt` sprite as a model.
* One way to build your ASCII character is to work in the text editor of your choice with a fixed-width font. Draw your character on 10 lines, making sure that each line has exactly 40 characters. When you're done, remove all of the newline characters. 
* While you can find tools online for generating ASCII art for you, for this assignment we ask that you draw your own. It's ok if they're simple (but if you want to get creative, we encourage that, too)! 
* Want to keep going? Explore the [opencv drawing functions](https://docs.opencv.org/2.4/modules/core/doc/drawing_functions.html) to see what else is possible! 

## Next Step

Move on to the next step of this assignment.

[[Part 8: Check Your Submission|Homework-03-Part-08-Check-Your-Submission]]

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