## Background

In this step, you will find a data set that you're interested in. 

Then, you will plot or visualize your data in a patch in any way that you like. 

### Plotting Your Data

Write a function `plotYourData()`. It should be modeled after `plotOurData`, so we recommend debugging that function before you start this one. 

You have a large degree of freedom in completing this part. The only constraints we are imposing are: 

* Your data set should have at least 50 values, and should be submitted as a plain text file with your code.
* Your data set should be saved in a file called `your_data.txt` . If you choose to use one of the provided data sets, make a copy in your embroidery/ directory called `your_data.txt`. 
* Your resulting visualization should fit in a patch that is no more than `50x50`. 
* You should have a satin-stitched edge around your patch. You can do a square or rectangle, but you might also consider another shape like a circle. 
* You should plot or in some other way visualize your data. You can do a line plot like we did for the previous part, but you might also consider an alteranative way of visualizing the numbers in your own data set. 

Your visualization should generate a file called `your_data.dst`, which you will convert to an image file called `your_data.svg`. 

## To complete this part

* **Generate** a data visualization patch as described above by writing the `plotYourData()` function. 
* **Add the files** `your_data.txt`, `your_data.dst`, and `your_data.svg` to your GitHub repository. 

## Hints

* We've provided a couple of data sets in the `/home/student/data/hw2/` directory. If you'd like to use one of those, be sure to do something new or creative for your visualization! 

* If you want to find your own data set, some places to look include [datahub](https://datahub.io), [the World Bank](https://data.worldbank.org), [climate.gov](https://www.climate.gov/maps-data/datasets), and [NOAA](https://www.ncdc.noaa.gov/). You shouldn't feel limited to those, however; we're excited to see what data *you* find and share! 

* Remember that *every time* you change `embroidery.cpp`, you need to recompile it *and* relink it before you can run it to test the results. (If you "fix" a bug in the code and the program doesn't behave differently, you probably forgot one or both of these steps.)

* We recommend you fix compiler warnings immediately, rather than waiting until the end. Even if most warnings are about issues that don't cause trouble in practice, sometimes warnings reflect very serious errors in your code!

* Similarly, `cpplint` is pretty picky about how you write your code, so your life will be better if you occasionally run it and correct the formatting as you go, rather than waiting until the end to fix dozens (or for larger programs, hundreds) of small annoying errors.

## Next Step

Move on to the next step of this assignment.

[[Part 4: Check Your Submission|Homework-02-Part-04-Check-your-Submission]]

## Contents

1. [[Meet Turtle|Homework-02-Part-01-Meet-Turtle]] 
1. [[Plot Our Data|Homework-02-Part-02-Plot-Our-Data]]
1. [[Plot Your Data|Homework-02-Part-03-Plot-Your-Data]]
1. [[Check Your Submission|Homework-02-Part-04-Check-your-submission]]
