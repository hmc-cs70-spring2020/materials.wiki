## Background

Now it's time to let your creativity run free! The code you submit should generate your own animation, with one or more of the variations suggested below:

* Create a new ASCII image as a plain text file and add it to the `sprite-images` directory. Have `makeOurMovie` use that `Sprite` object instead of the CS70-provided one. The text files that Sprites are stored in contain a single line of 400 characters, which display the sprite when they're wrapped appropriately. 
* Instead of setting the font color, background color, and text scaling to be the same for every frame and for every character, make them dynamic. 
* Have another idea? Get the go-ahead from one of your instructors first, but we'll probably be excited to see what you come up with! 

## To complete this part of the assignment 

- **Choose an extension.** Make one or more of the changes above to generate a movie for your friendly grutoring team. 


## Helpful Hints

* If you add a new `Sprite` image file, remember to *add* your new file to your repository, so that we can see it! 
* The text files in which sprites are stored must start with a line that gives the number of columns (40), followed by a line that gives the number of rows (10), followed by a line that contains the (exactly 400) characters needed to draw the sprite. You can take a look at the `mystery1.txt` sprite as a model.
* One way to build your ASCII character is to work in the text editor of your choice with a fixed-width font. Draw your character on 10 lines, making sure that each line has exactly 40 characters. When you're done, remove all of the newline characters. 
* While you can find tools online for generating ASCII art for you, for this assignment we ask that you draw your own. It's ok if they're simple (but if you want to get creative, we encourage that, too)! 
* Want to keep going? Explore the [opencv drawing functions](https://docs.opencv.org/2.4/modules/core/doc/drawing_functions.html) to see what else is possible! 

## Next Step

Move on to the next step of this assignment.

[[Part 8: Check Your Submission|Homework-03-Part-08-Check-Your-Submission]]

(Back to [[Homework 3 Homepage|Homework-03-Writeup]])