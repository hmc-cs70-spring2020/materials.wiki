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

## Contents

1. [[Team Contract|Homework-01-Part-01-Team-Contract]] 
1. [[Written Questions on Gradescope|Homework-01-Part-02-Written-Questions]] 
1. [[Coding Part|Homework-01-Part-03-Coding-Part]]
1. [[Check Your Submission|Homework-01-Part-04-Check-your-submission]]
1. [[Pre-Course Survey|Homework-01-Part-05-Questionnaire]]
1. [[Optional Extension|Homework-01-Part-06-Optional-Extension]]
