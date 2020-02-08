# Homework 1: Memes!

## Quick Start
* Due date: January 29, 2019 at 11:59pm
* Get the [starter code](https://classroom.github.com/g/QB-y-yFP) from Github Classroom

## Overview

In this assignment, you'll get your first chance to look at (and use!) pieces of the C++ standard library. 
This assignment includes both written and coding parts.

When you are done, you will have a C++ program that can generate memes with Spongebob mocking text. 

## Learning Goals

In this assignment, you will practice...
* Writing C++ code
* Compiling C++ code

## Reading
Before you begin, you should look at the following readings:
* Chapter 1 (through Section 1.4) of the *C++ Primer, 5th Edition*. You can view the C++ Primer ebook online, see the directions on the CS70 wiki page. 
<!--[Chapter 1 (through Section 1.4) of the *C++ Primer, 5th Edition*](https://github.com/hmc-cs70-fall2019/Materials/blob/master/Readings/lippmanch1excerpt.pdf). -->

If you want, you may consult other on-line resources relating to C++ or programming tools (e.g., information on the C++ `std::string` class.) 
If you find something particularly useful, we recommend bookmarking it for future reference, and possibly even posting a link on Piazza.

## Grading
Your submission will be graded as follows:
* 8 points: Team Contract
* 48 points: Written Questions
* 45 points: Coding (completeness, correctness, clarity/style)
* 5 points: Correctly denoting all team members in Gradescope submission


## Resources
* You may want to refer back to the VS Code and Git How To page for details on how to set up this assignment.
* Help each other out! If you have resources or tips for other teams, add them to the appropriate Piazza tab for this assignment.

## Helpful Hints
* *Pair Programming:* Remember, you must work on coding and writing tests as a pair (two people physically present at a single computer.  You can (and probably should) read this assignment writeup and think about it before you meet, however.
* *Commit Early, Commit Often:* Remember to add and commit your files regularly!  In particular, don't forget to push them when you're finished.
* As a general rule (even outside CS 70!), *you should not add generated files* of any form (e.g., compiled machine code) to a repository when those files can be automatically produced from files already in the repository. We'll make one exception this week: we'll ask you to commit a generated meme to share with the grutors. 

# Part 1: Pair Programming Contract

## Background

Before you start working on your first assignment, you should take some time to
discuss your collaboration plans with your partner. 

Review the Pair Programming Guidelines on GitHub(https://cs.hmc.edu/cs70/wiki/PairProgrammingPolicy), then fill out the Pair Programming Contract together on Gradescope. 

## To complete this part of the assignment

- **Contract**: Complete the assignment called "Homework 01: Partner Contract" on Gradescope, and submit it with both partners' names listed as collaborators. 


# Part 2: Written Questions on Gradescope

## Background

This assignment includes written questions that can be completed individually or with your partner. If you submit together, you must answer all of the questions together, using the same rules as for pair programming on code. 

The written questions are on GradeScope.

## To complete this part of the assignment

- Finish and submit [Homework 01 Gradescope written questions](https://www.gradescope.com)

# Part 3: Writing C++ Meme-Generating Code


## Background

In this step, you will improve upon a simple meme-generating program written in C++.

### Simple Memes

The starter code, which you'll find in the file `meme.cpp`, contains a program that will do the following: 

* Ask the user for the name of an image file. 
* Open that image using the computer vision library `opencv`
* Add the text "CS70: Cows all the way down" to the image. 
* Save the edited image as "out.jpg"

**Note:** if the name of your output file is not exactly **'out.jpg'**, the autograder will complain. Even files named 'out.jpeg', 'out.JPG', 'out.JPEG', 'oUt.JpEg', or any other variation will not be accepted. 

Verify that the provided code works as advertised:

- Open the VS Code terminal in the `memes` directory. You can do this by right-clicking the `memes` directory in the file explorer and clicking `Open in Terminal`. Or, if you already have a terminal window open to `Homework-01`, you can type `cd memes` to navigate to the `memes` directory.

- Compile the starter code (remember, you must **always compile, link, and run your code inside of Docker!**):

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

You will need to change the `main()` function so that it gets input from the user representing the `text` to add to the image and the `outputFilename` to save the edited image to. 

**Modifying text properties**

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

You will have the chance to modify these to make your own meme with whatever text style you want. 


**Improved Spongebob Mocking Capitalization**

Right now, the `spongebobMocking()` function capitalizes all of the letters in a string, using the `toupper` function. You will fix it to generate true Spongebob Mocking text by implementing the following: 

* Every other character should be capitalized with `toupper()`. 
* The other characters should be lower-cased with `tolower()`. 
* The first character should always be lower-case. 
* Don't worry about non-alphabetic characters -- calls to `toupper` and `tolower` just won't change them at all. 
* Example: the string `hello world!` would end up as `hElLo wOrLd!`

## To complete this part of the assignment

- **Enhance the `main` function** as described above.
- **Enhance the `spongebobMocking` function** as described above. 
- **Find a JPEG image** to use as the base for your meme, and add it to your repository. 
- **Adjust the text properties** in `makeMeme` to your liking. 
- **Create a meme**, and add the output file to your repository. 
- **Give the file the correct name**. Your code must generate a file named exactly **out.jpg**.
- **Comment your code**. Add any necessary comments so that your code is easily readable. Make sure to change any provided comments if they are missing information or if they have become outdated. To help you yourself keep track of what's going on, we recommend adding/changing comments while you write the code. This step is just asking you to go through and see if there's anything you missed along the way.
- **No compiler warnings**. Make sure that the compiler does not generate any warning messages when you compile your code; fix the code to eliminate any such warnings.
- **Check your style**. Run `cpplint meme.cpp` (to check that the layout of your code conforms to CS 70 standards), and fix any problems that are reported.




## Hints

* If you want to share your meme outside of CS70, you should either use an image that you already own the rights to, or use [Google Image search](https://images.google.com) with "usage rights" set to "Allow for noncommercial use with modification." 

* Remember that *every time* you change `meme.cpp`, you need to recompile it *and* relink it before you can run it to test the results. (If you "fix" a bug in the code and the program doesn't behave differently, you probably forgot one or both of these steps.)

* We recommend you fix compiler warnings immediately, rather than waiting until the end. Even if most warnings are about issues that don't cause trouble in practice, sometimes warnings reflect very serious errors in your code!

* Similarly, `cpplint` is pretty picky about how you write your code, so your life will be better if you occasionally run it and correct the formatting as you go, rather than waiting until the end to fix dozens (or for larger programs, hundreds) of small annoying errors.

* If you are looking for VSCode on the lab machines, you can find it at Applications (Network) > Text > Visual Studio Code. Alternatively, you can type code in the terminal and it should open. 

# Part 4: Check Your Submission

After all of the work you've done, it's important to make sure that your submission is in good shape and that you won't lose points for silly things. 

## To complete this part of the assignment

- **Check your style**. Run `cpplint` on your .cpp file, and fix any remaining problems.

- **Turn in code that compiles**. Confirm that your code compiles in the docker image with no errors or warnings. (Re-run `cpplint` if you made changes.)

- **Submit all required files**. Make sure that all of the required files show in the VS Code interface as being under version control, and that there aren't any modified files in your local working copy that haven't been committed/pushed.

- **Don't submit unneccessary files**. Make sure the list of files that show in the VS Code interface as being under version control looks reasonable, i.e., that no superfluous files (compiled machine code, MacOS .DS_STORE files, etc.) have been accidentally added to the repository.

- **Turn in your work**. Submit your code on [Gradescope](https://www.gradescope.com) by navigating to the submission page for this assignment and uploading files from your GitHub repository.

- **Associate all team members with submission**. After one person uploades your files on Gradescope, click "Add Group Member" on the right-hand side to make sure all team members are associated with the submission.

- **Check your results**. Gradescope will provide feedback on your code. If there are any errors indicated, you are encouraged to fix your code and resubmit. You may submit as many times as you like. 

## Helpful Hints

* For more details on uploading files to Gradescope from GitHub, check out the tutorial on the course Wiki page, Submitting GitHub Repositories via Gradescope.

# Part 5: The CS70 Questionnaire

This part of the assignment does *not* need to be done with a partner and can be done at any time. 

This week, we are asking for your responses to a brief questionnaire about CS70. At the end of the semester, you will receive another similar questionnaire following up on this one. 


## To complete this part of the assignment

**Partner 1 Survey**
- Complete the CS70 Survey individually.

**Partner 2 Survey**
- Complete the CS70 Survey individually.

## Helpful Hints

* The questionnaire takes about 5 minutes to complete.  

* Your participation is voluntary (and will not affect your grade on Homework 1).  

* Your responses to this questionnaire will be used for institutional purposes only and will be strictly confidential. Your responses will be reported in the aggregate rather than as individual cases. 

* While we're distributing the survey as the instructors of CS70, you should contact Dr. Laura Palucki Blake, Director of Institutional Research and Effectiveness, at lpblake@hmc.edu if you have any questions or comments about this survey.


# Part 6: Optional Extension

## Background

Our current meme program only works for ASCII characters. What if we want to make memes in other languages? 

* A `std::string` is a sequence of `char` values, but if you move to non-English writing systems, there are many more possible characters than can fit into a (1-byte) `char`.
* `toupper` and `tolower` aren't intended for non-ASCII characters; `Ž` might not turn into `ž` -- or even be recognized as a lettter.

## To complete this part of the assignment

**Nothing!** This is just something totally optional to think about (and possibly play around with).

Since there's nothing to turn in, you can do this one part alone or with your partner.

## Guidance

* You will want to read about [locales](http://www.cplusplus.com/reference/locale/) in C++. You will probably also need to search the internet or find other references as well.
* Could you explain (say, to another CS 70 student)
    * What *is* a locale?
    * What is the default locale for a C++ program?
    * How would you find out what other locales are available on a system?
    * How could you change locales in a C++ program?
* If you'd like to try modifying your code to handle non-English memes,
  first create and checkout a new branch called `extension` to do this work,
  so that you don't accidentally break the code we're trying to grade.

## Hints

* You can review how to make new branches on Github [here](https://help.github.com/articles/creating-and-deleting-branches-within-your-repository/).
* This part is entirely optional; we'll never ask you about locales, and we won't look at your `extension` branch, and it's not worth any points. Feel free to skip it unless you are curious about the topic and have the time to spare.
