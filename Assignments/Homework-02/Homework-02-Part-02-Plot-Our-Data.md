## Background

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

[[/Assignments/Homework-02/our_data_example_width_adjusted.png]]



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


## Next Step

Move on to the next step of this assignment.

[[Part 3: Plot Your Data|Homework-02-Part-03-Plot-your-data]]

## Contents

1. [[Meet Turtle|Homework-02-Part-01-Meet-Turtle]] 
1. [[Plot Our Data|Homework-02-Part-02-Plot-Our-Data]]
1. [[Plot Your Data|Homework-02-Part-03-Plot-Your-Data]]
1. [[Check Your Submission|Homework-02-Part-04-Check-your-submission]]