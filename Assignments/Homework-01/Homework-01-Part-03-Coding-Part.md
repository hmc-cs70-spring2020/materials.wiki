## Background

In this step, you will improve upon a simple meme-generating program written in C++.

### Simple Memes

The starter code, which you'll find in the file `meme.cpp`, contains a program that will do the following: 

* Ask the user for the name of an image file. 
* Open that image using the computer vision library `opencv`
* Add the text "CS70: COWS ALL THE WAY DOWN" to the image. 
* Save the edited image as `out.jpg`
* Print out the input file name, meme text, and output file name.

Verify that the provided code works as advertised:

- Open the VS Code terminal in the `memes` directory. You can do this by right-clicking the `memes` directory in the file explorer and clicking `Open in Terminal`. Or, if you already have a terminal window open to `Homework-01`, you can type `cd memes` to navigate to the `memes` directory.

- Compile the starter code. Remember, you must **always compile, link, and run your code inside of Docker!**. You should launch Docker from the top-level directory of your repository (not the `memes` directory). Compile with this command:

    ```text
    clang++ -c -g -Wall -Wextra -pedantic -std=c++1z meme.cpp
    ```
    (The flags say to **c**ompile to a `.o` file that includes debu**g** information, turn on the most important **W**arnings, use the modern c++17 [a.k.a. **c++1z**] version of the C++ language **st**andar**d**, and use the `opencv_imgcodecs`, `opencv_core`, and `opencv_imgproc` **l**ibraries.)

- Link the resulting machine code (in `meme.o`) with the standard
    library and the necessary parts of `opencv`:
    ```text
    clang++ -lopencv_imgcodecs -lopencv_core -lopencv_imgproc -o meme  meme.o
    ``` 
    (The flags say we want the compiler's **o**utput, an executable program, to be
    named `meme`)

- Run the starter code (by typing `./meme`) and enter `cow.jpg` as the input (source) image filename. If everything runs correctly then you should see a file named `out.jpg`.

    (If you have prior or experience or have answered the Written Questions already, you may be aware that for a trivial one-file program like
`meme.cpp`, it's possible to compile and link with a single command. When working on this coding part, please practice using the separate compiling and linking commands --- familiarity with the two commands will pay off in future assignments!)

**More user input**

You will now change the program so it can add any text to the meme and use any output file name. Change the `main()` function so that it gets input from the user representing the `text` to add to the image and the `outputFilename` to save the edited image to. 

The autograder is expecting a certain input / output format, in which user IO happens on a single line for each prompt to the user. An example of a successful user interaction with your program should look something like this:

```
./meme
Enter image file name: in.jpg
Enter meme text: this is some text
Enter output file name: out.jpg
Opening file: in.jpg
Adding text: tHiS Is sOmE TeXt
Writing file: out.jpg
```

**Improved Spongebob Mocking Capitalization**

The text you add to your meme is processed by a function called `spongebobMocking()`. Right now, the `spongebobMocking()` function capitalizes all of the letters in a string, using the `toupper` function. Fix it to generate true Spongebob Mocking text by implementing the following: 

* Every other character should be capitalized with `toupper()`. 
* The other characters should be lower-cased with `tolower()`. 
* The first character should always be lower-case. 
* Don't worry about non-alphabetic characters -- calls to `toupper` and `tolower` just won't change them at all. 
* Example: the string `hello world!` would end up as `hElLo wOrLd!`

**Modifying text properties**

Now it's time to customize the look of your meme! Find your own JPEG image that will serve as the base of your meme. Name this file `in.jpg` and add it to your repository.

The `makeMeme()` function has some variables that affect how text is displayed on the image: 

```c++
    int font = FONT_HERSHEY_PLAIN;
    float textScaling = 3.0;
    Scalar textColor = Scalar(255,255,255);
    Point textPosition = Point(100, 100);
```

The `font` variable is an `int` representing which one of the fonts that opencv understands. Somewhere else in the `opencv` library, each possible font name is associated with a unique integer value. As users of the `opencv` library, we shouldn't need to know *which* integer is associated with each name, but we do need to know what the possible names are. In our version of `opencv`, they are: 

```c++
    FONT_HERSHEY_SIMPLEX         FONT_HERSHEY_PLAIN
    FONT_HERSHEY_DUPLEX          FONT_HERSHEY_COMPLEX
    FONT_HERSHEY_TRIPLEX         FONT_HERSHEY_COMPLEX_SMALL
    FONT_HERSHEY_SCRIPT_SIMPLEX  FONT_HERSHEY_SCRIPT_COMPLEX
```

The `textScaling` variable is a float representing how big (relative to opencv's default) the font should be. 
A scaling value of `3.0` will make the text three times as big as the default. 

The `textColor` variable stores the color to draw the text, in `BGR` format. The first number represents the amount of blue, from 0 to 255. The second number gives the amount of green, and the third number gives the amount of red. The colors above will create white text. 

The `textPosition` variable stores the place to start drawing the text. The first number indicates how many pixels in from the left edge to start, and the second number indicates how many pixels down from the top edge. 

Modify these to make your own meme with whatever text style you want. Name your output file `out.jpg` and add it to your repository.

**Note:** if the name of your output file is not exactly **'out.jpg'**, the autograder will complain. Even files named 'out.jpeg', 'out.JPG', 'out.JPEG', 'oUt.JpEg', or any other variation will not be accepted. 

## To complete this part of the assignment

- **Enhance the `main` function** as described above.
- **Enhance the `spongebobMocking` function** as described above. 
- **Find a JPEG image** to use as the base for your meme, name it `in.jpg`, and add it to your repository. 
- **Adjust the text properties** in `makeMeme` to your liking. 
- **Create a meme**, and add the output file, named `out.jpg`, to your repository. 
- **Give the files the correct names**. The two images you add to your repository must be named exactly `in.jpg` and `out.jpg`.
- **Comment your code**. Add any necessary comments so that your code is easily readable. Make sure to change any provided comments if they are missing information or if they have become outdated.  Throughout this course, **you should never turn in code with any remaining `TODO` comments**.  To help you yourself keep track of what's going on, we recommend adding/changing comments while you write the code. This step is just asking you to go through and see if there's anything you missed along the way.
- **No compiler warnings**. Make sure that the compiler does not generate any warning messages when you compile your code; fix the code to eliminate any such warnings.
- **Check your style**. Run `cpplint meme.cpp` (to check that the layout of your code conforms to CS 70 standards), and fix any problems that are reported. **Note:** If cpplint is complaining about copyright statements, that means it can't find the config file we provided. Make sure you launched Docker from the top-level directory of your repository, not the `memes` directory.




## Hints

* If you want to share your meme outside of CS70, you should either use an image that you already own the rights to, or use [Google Image search](https://images.google.com) with "usage rights" set to "Allow for noncommercial use with modification." 

* Remember that *every time* you change `meme.cpp`, you need to recompile it *and* relink it before you can run it to test the results. (If you "fix" a bug in the code and the program doesn't behave differently, you probably forgot one or both of these steps.)

* We recommend you fix compiler warnings immediately, rather than waiting until the end. Even if most warnings are about issues that don't cause trouble in practice, sometimes warnings reflect very serious errors in your code!

* Similarly, `cpplint` is pretty picky about how you write your code, so your life will be better if you occasionally run it and correct the formatting as you go, rather than waiting until the end to fix dozens (or for larger programs, hundreds) of small annoying errors.

* If you are looking for VSCode on the lab machines, you can find it at Applications (Network) > Text > Visual Studio Code. Alternatively, you can type code in the terminal and it should open. 

## Next Step

Move on to the next step of this assignment.

[[Part 4: Check Your Submission|Homework-01-Part-04-Check-your-submission]]

## Contents

1. [[Team Contract|Homework-01-Part-01-Team-Contract]] 
1. [[Written Questions on Gradescope|Homework-01-Part-02-Written-Questions]] 
1. [[Coding Part|Homework-01-Part-03-Coding-Part]]
1. [[Check Your Submission|Homework-01-Part-04-Check-your-submission]]
1. [[Pre-Course Survey|Homework-01-Part-05-Questionnaire]]
1. [[Optional Extension|Homework-01-Part-06-Optional-Extension]]