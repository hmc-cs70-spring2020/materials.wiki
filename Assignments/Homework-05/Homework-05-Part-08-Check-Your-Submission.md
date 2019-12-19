## Background

After all of the work you've done, it's important to make sure that your submission is in good shape and that you won't lose points for silly things.

## To complete this part of the assignment

- **Check your style**. Run `cpplint` on your .cpp file, and fix any remaining problems.

- **Check your idioms**.  Make sure that your code follows all of the [[CS70 idioms|CS70-Idioms]].

- **Turn in code that compiles**. Confirm that your code compiles in the docker image with no errors or warnings. (Re-run `cpplint` if you made changes.)

- **Submit all required files**. Run `git status` or check the status of your code in the VS Code interface. Review the output to make sure that there aren't any modified files in your local working copy that haven't been committed/pushed.

- **Don't submit unneccessary files**. Run `git ls-files` or check the status of your code in the VS Code Interface. Confirm that the list of files being tracked by git look reasonable, i.e., that no superfluous files (compiled machine code, MacOS .DS_STORE files, etc.) have been accidentally added to the repository.

- **Turn in your work**. Submit your code on [Gradescope](https://www.gradescope.com) by navigating to the submission page for this assignment and uploading files from your GitHub repository.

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