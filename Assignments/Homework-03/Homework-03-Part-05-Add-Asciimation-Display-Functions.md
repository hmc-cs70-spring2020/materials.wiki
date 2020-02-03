# Part 5: Asciimation Display Functions

## Background

Animation is a medium in which successive still images are rapidly presented in order to give viewers the impression of smooth movements. To understand how this works, imagine being presented with a still photograph of an object in motion. Then, a short while later, imagine you were shown another image of the same motion in progress (and then another, and another). As the delay between photographs decreased, the motion would begin to appear smooth: it would be as if you were watching the original motion itself rather than a series of snapshots. The point at which a viewer perceives smooth motion from successive still images is known as the *flicker fusion threshold*. It occurs for most humans when these images (known as *frames*) are presented at a rate of about 10-15 still images per second.

Frames may be drawn directly onto celuloid (cel animation), photographed (as in plasticine or clay animation) or drawn (i.e., *rendered*) with computers. Typical frame rates range from around 10 frames per second (fps) for claymation to 24 or higher for computer animation.


## Implementation Details

In this step, you will complete the methods needed to draw the individual frames of your ASCII animation. You'll do that by implementing the `generateMovie` and `addFrame` member functions of hte `Asciimation` class. 

### `generateMovie`

The `generateMovie` member function is in charge of creating a `VideoWriter` object, updating the position of the `sprite_` data member, and calling `addFrame` the right number of times. In particular, it will need to: 

* Create some variables that will be useful in the rest of the member function. 

When we create a `VideoWriter`, we will need to be ready to tell `opencv` how big we want our video to be. That gets passed to the `VideoWriter` as a `Size` object. 

**Create a Size object called movieSize** with the total width of the movie and the total height of the movie. Note that the width and height need to be passed in number of *pixels*, so you will need to calculate those values from the `Asciimation` object's private data members. The parameterized constructor for the `Size` class takes the width first, then the height, e.g. `Size(totalWidth, totalHeight)`. 

**Create an `int` variable called `codec`** whose value is `VideoWriter::fourcc('m','p','4','v')`, which we will use to tell `opencv` how to encode the video we create. 

* Create a `VideoWriter` object called `vw`, using the `VideoWriter` class's default constructor. 

* Call `vw`'s `open` member function. `open` takes four parameters: the name of the file to write to (which is one of the arguments to `generateMovie`, the codec to use to encode the video, the frame rate to use in generating the video (which is the other argument to `generateMovie`, and the `Size` of the movie. 

* Write code to repeatedly do the following: 
    * Call `addFrame` with your `VideoWriter` object,
    * Move the sprite to the right one column by updating the appropriate data member. 
Your loop should end when the `Sprite` has moved *completely* off the right side of the video frame. 

* Close the `VideoWriter` by calling its `release()` member function. 

### `addFrame`

The `addFrame` member function is in charge of creating a single frame of the animation video, then adding it to the `VideoWriter`. 
It takes one argument: a reference to the `VideoWriter` object that it should add to. In particular, it will need to:

* Create some variables that will be helpful later: 

```
    Scalar backgroundColor = Scalar(0,0,0);
    Scalar textColor = Scalar(255,255,255);
    float textScaling = 1.0;
```

The two colors are in `BGR` format: the first number represents the amount of blue, from 0 to 255. The second number gives the amount of green, and the third number gives the amout of red. The colors above will create a black background with white text. 

The `textScaling` variable says how much we want to change the text font from `opencv`'s default size. With a scaling factor of `1.0`, we won't change the font size at all. 


* Create a new blank image. The name of the type for an image in `opencv` is `Mat`, which is short for Matrix, since images are (possibly multi-dimensional) matrices in opencv. The `Mat` constructor takes 4 arguments: height, width, an integer that tells `opencv` how colors are being represented, and the background color. Just like in the `VideoWriter` configuration, you will want to be sure that you give the `height` and `width` in pixels, not in number of characters. The integer that tells opencv how colors are being stored is one of the private data members of the `Asciimation` class. 

* Go through each of the characters in the `sprite_` data member. For each, you'll need to: 
    * Get the character's value from the `Sprite` object
    * Calculate the right place in the frame to put the character. 
    * Create a `Point` object that holds the position on the screen. `Point` is another `opencv` class that has a parameterized constructor: `Point(xPosition, yPosition)`. 
    * Call the `opencv` function `putText`. `putText` takes six arguments: a `Mat` object, a string, a `Point`, a font, a text scaling value, and a color. The `Mat` object will be the one you created above. The string will be one character long, and should hold the appropriate character from the `Sprite` object. The `Point` will be the position on the screen you calculated above. The font is stored as a static data member of the `Asciimation` class. The text scaling and color values you defined above. 


* Add the frame to the `VideoWriter` object by calling its `write` member function. `write` takes one argument: a `Mat` object.  

 ## To complete this part of the assignment
- **Implement `generateMovie`** in `asciimation.cpp`. 
- **Implement `addFrame`** in `asciimation.cpp`. 

## Hints

* Careful planning in your `addFrame` method can make the code  simpler, particularly when dealing with boundary conditions (i.e., sprites that are partially off the screen). Drawing a diagram of what's happening at different steps in the animation may be helpful for understanding how to handle those boundary conditions. 
* The individual frames we are generating are images in `opencv` just like the ones you created in Homework 1. If you're running into problems with your animation, consider saving out individual frames as images so that you can see what is happening in them.  

## Next Step

Move on to the next step of this assignment.

[[Part 6: Make Your First Asciimation|Homework-03-Part-06-Make-Your-First-Asciimation]]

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