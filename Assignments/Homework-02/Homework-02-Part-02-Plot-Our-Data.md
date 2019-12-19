## Background

In this step, you will use a `Turtle` object to plot a small data set. 

The resulting plot will be added to a rectangular patch by using your `rect` function from the previous step. 
### Overview

Write a function `plotOurData()`. In addition to the constants you needed in the previous part, your function should start by declaring the following: 

```
    const int PLOT_STITCH_SIZE = 1;
    const int NUM_DATA_POINTS = 59;
    const string INPUT_NAME = "/home/student/data/hw2/us_population_growth.txt";
    const string OUTPUT_NAME = "our_data.dst";
```

Then it should do the following: 

* Create a statically-sized array of `float`s that is big enough to hold `NUM_DATA_POINTS` values. 
* Read `NUM_DATA_POINTS` values from the file `input_name` into your array of floats. 
* Find the *biggest* value in the array of floats. 
* *Normalize* the values in the array of floats to that all of the points will fit on your plot. 
* Create a `Turtle` object
* Draw a satin-stitched rectangle that is `PATCH_WIDTH` wide, `PATCH_HEIGHT` tall, and has a stitch thickness of `EDGE_STITCH_SIZE`. Be sure to use your `rect` function! 
* Generate a line plot with of the values from the normalized array of floats. Be sure to use a satin stitch of thickness `PLOT_STITCH_SIZE`.
* Add text to annotate an interesting data point on the plot. 
* Save the resulting embroidery pattern to `our_data.dst`. 
* Convert the pattern to `our_data.svg` and confirm that it looks right. 

Details for the pieces of this that are different from the previous part are below. 


### Reading values from a text file

The data set you will plot in this step is a text file with one floating point value per line. The values represent 59 years of U.S. population growth. 

To read values from the text file, you will need to create an `ifstream` (short for *input file stream*) object. You can use the *parameterized constructor* for the `ifstream` class that takes one argument: a string representing the name of the file to read from. 

Once you have your `ifstream` object, the `>>` operator will read one value at a time from the file. For example, if we have an `ifstream` called `inputFile` and a float called `myFloat`, the following line would read the first `float` from the file and store it in `myFloat`: 

```
      inputFile >> myFloat;
```

Once you have read all of the values from the file, you should call the `close` member function of your `ifstream` object to let the system know that you are done reading from the file. 

### Normalizing by the biggest value

You should implement a loop-based approach to finding the biggest `float` in your array.

Since the height of your patch is fixed, we want to make sure that all of the data points we plot will fit on the patch. To do that, we will *normalize* all of the values so that they fall between `0` and the biggest available y-axis value. 

First, calculate the `available_height` on the patch: the `PATCH_HEIGHT` minus the size of the edge stitching, `EDGE_STITCH_SIZE`.  

Create a new statically-sized array of floats to store the normalized data values. 

Then, *scale* each float in your array of data values so that it falls between `0` and `available_height`. 

### Plot points

First, calculate how much `width` is available for each data point, and store that number in a variable. You will use that value to calculate the `x` position for each point in your plot.

Get ready to plot: Lift the pen (so you can `jump` to the first plot point) and set the `Turtle`'s step size. 

Loop through the values in your normalized array of floats. For each, have the turtle `gotopoint(x, y)` where `x` is calculated from the available width and `y` comes from the array of scaled floats. 

Note: Be sure that after the `Turtle` goes to the location of the first data point, the pen is down. 
Otherwise, you won't see any of the points you plot!

### Annotate the plot

We can add labels to interesting points in our plots. For this step, label the peak in the middle of the plot with the year it corresponds to, `"1992"`. When you are done, your patch should look like: 

[[/Assignments/Homework-02/our_data_example.png]]

## To complete this part of the assignment

- **Write** the `plotOurData` function as described above.
- **Add** `our_data.dst` and `our_data.svg` to your Github repository. 
- **Comment your code**. Add any necessary comments so that your code is easily readable. Make sure to change any provided comments if they are missing information or if they have become outdated. To help you yourself keep track of what's going on, we recommend adding/changing comments while you write the code. This step is just asking you to go through and see if there's anything you missed along the way.
- **No compiler warnings**. Make sure that the compiler does not generate any warning messages when you compile your code; fix the code to eliminate any such warnings.
- **Check your style**. Run `cpplint embroidery.cpp` (to check that the layout of your code conforms to CS 70 standards), and fix any problems that are reported.




## Hints

* Remember that *every time* you change `embroidery.cpp`, you need to recompile it *and* relink it before you can run it to test the results. (If you "fix" a bug in the code and the program doesn't behave differently, you probably forgot one or both of these steps.)

* We recommend you fix compiler warnings immediately, rather than waiting until the end. Even if most warnings are about issues that don't cause trouble in practice, sometimes warnings reflect very serious errors in your code!

* Similarly, `cpplint` is pretty picky about how you write your code, so your life will be better if you occasionally run it and correct the formatting as you go, rather than waiting until the end to fix dozens (or for larger programs, hundreds) of small annoying errors.

* How to look at the provided data? The data is located in the Docker image in `/home/student/data/hw2/`. If you want to take a look at it to make sure you are correctly reading data, you can use the `cat` command which is short for 'con**cat**enate'. This command concatenates files and dumps them to the terminal. So, on the Docker command line you can try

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