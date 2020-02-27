## Background

After all of the work you've done, it's important to make sure that your submission is in good shape and that you won't lose points for silly things.

## To complete this part of the assignment

- **Run cpplint.** Run `cpplint *.*pp` to check all `cpp` and `hpp` files and fix any remaining problems.

- **Check your idioms**.  Make sure that your code follows all of the [[CS70 idioms|CS70-Idioms]].  In particular, pay close attention to idioms 4.4, 5.1, and 5.2, which just became relevant this week.  We have seen a lot of people comparing bools to `true` and `false` (which is considered bad practice) so we added idiom 2.6 and will begin taking points off for that from now on.

- **Check your comments**.  Make sure that your code contains both implementation and interface comments which abide by the requirements in the [[commenting wiki page|Commenting]].

- **Check if code works.** Confirm that your code compiles *in Docker* with no errors or warnings. (Run `make clean` and then `make main` to force everything to recompile.) Re-run `cpplint` if you have to make changes to eliminate warnings.

- **Check if you've committed and pushed**. Make sure that there aren't any modified files in your local repository that haven't been committed/pushed.  Also make sure that you do *not* include any superfluous files (compiled machine code, MacOS .DS_STORE files, etc.) that may have been accidentally added to the repository.

- **Submit to gradescope.** To turn in your assignment, submit your code on Gradescope. **Make sure you add your partner** to the assignment; remember that you are graded on this!

- **Check your results**. Gradescope will provide feedback on your code. If there are any errors indicated, you are encouraged to fix your code and resubmit. You may submit as many times as you like. 

## Helpful Hints

* For more details on uploading files to Gradescope from GitHub, check out the tutorial on the course Wiki page, [[Submitting GitHub Repositories via Gradescope|Submit-Github-Assignments-on-Gradescope]]


* We've been asking you to format your code according to the Google style guidelines as interpreted by the cpplint tool, because we want believe it is valuable to practice writing code in a particular (known, readable) convention.

By now you should all have a pretty good idea how to lay our your code in that convention, so it's time to mention that there is a shortcut that you can use to fix many minor errors in a single step. Specifically, the clang-format command:

`clang-format -i -style=Google *.cpp *.hpp`

will try to change your .cpp and .hpp files to better match the Google coding style convention. 

clang-format won't fix all cpplint errors. If you need to `#include` another header, or need to add the `explicit` keyword in front of the declaration of a single-argument constructor, you'll have to do that manually. But it does handle lots of common cases such as curly braces or too much/not enough whitespace.

Note: Don't take this as an excuse to write ugly code, and then hope that `clang-format` will make it readable!  But nobody writes perfect code even when trying to match a particular convention; this is just to catch the small oversights that inevitably arise.


## Table of Contents

[[Homework 5 Home Page|Homework-05-Writeup]]
1. [[IntList Default Constructor|Homework-05-Part-01-IntList-Default-Constructor]]
1. [[Add Empty PushFront PopFront|Homework-05-Part-02-Add-Empty-PushFront-PopFront]]
1. [[~Intlist|Homework-05-Part-03-~IntList]]
1. [[Iterator Operations|Homework-05-Part-04-Iterator-Operations]]
1. [[Intlist ==|Homework-05-Part-05-IntList-==]]
1. [[PushBack and InsertAfter|Homework-05-Part-06-PushBack-And-InsertAfter]]
1. [[Copy Constructor and Assignment Operator|Homework-05-Part-07-Copy-Constructor-And-Assignment-Operator]]
1. [[Check Your Submission|Homework-05-Part-08-Check-Your-Submission]]