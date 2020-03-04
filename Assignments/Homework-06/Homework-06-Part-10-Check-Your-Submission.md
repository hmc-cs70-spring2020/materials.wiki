## Background

After all of the work you've done, it's important to make sure that your submission is in good shape and that you won't lose points for silly things.

## To complete this part of the assignment

- **Check your style**. Run `cpplint *.*pp` to check all `cpp` and `hpp` files and fix any remaining problems.

- **Check your idioms**.  Make sure that your code follows all of the [[CS70 idioms|CS70-Idioms]].

- **Check if code works.**. Confirm that your code compiles in the docker image with no errors or warnings or memory errors from `valgrind`. (Re-run `cpplint` if you made changes.)

- **Check if you've committed and pushed**. Make sure that there aren't any modified files in your local repository that haven't been committed/pushed.  Also make sure that you do *not* include any superfluous files (compiled machine code, MacOS .DS_STORE files, etc.) that may have been accidentally added to the repository.

- **Submit to gradescope.** To turn in your assignment, submit your code on Gradescope. **Make sure you add your partner** to the assignment; remember that you are graded on this!

- **Check your results**. Gradescope will provide feedback on your code. If there are any errors indicated, you are encouraged to fix your code and resubmit. You may submit as many times as you like (remember to add your partner on your final submission!).


## Helpful Hints

* For more details on uploading files to Gradescope from GitHub, check out the tutorial on the course Wiki page, [[Submitting GitHub Repositories via Gradescope|Submit-Github-Assignments-on-Gradescope]]


* We've been asking you to format your code according to the Google style guidelines as interpreted by the cpplint tool, because we want believe it is valuable to practice writing code in a particular (known, readable) convention.

By now you should all have a pretty good idea how to lay our your code in that convention, so it's time to mention that there is a shortcut that you can use to fix many minor errors in a single step. Specifically, the clang-format command:

`clang-format -i -style=Google *.cpp *.hpp`

will try to change your .cpp and .hpp files to better match the Google coding style convention. 

clang-format won't fix all cpplint errors. If you need to `#include` another header, or need to add the `explicit` keyword in front of the declaration of a single-argument constructor, you'll have to do that manually. But it does handle lots of common cases such as curly braces or too much/not enough whitespace.

Note: Don't take this as an excuse to write ugly code, and then hope that `clang-format` will make it readable!  But nobody writes perfect code even when trying to match a particular convention; this is just to catch the small oversights that inevitably arise.


## Table of Contents

[[Homework 6 Home Page|Homework-06-Writeup]]
1. [[Stubs and Interface|Homework-06-Part-01-Stubs-and-Interface]]
1. [[TreeStringSet Constructors|Homework-06-Part-02-TreeStringSet-Constructors]]
1. [[Insert at Leaf and Exists|Homework-06-Part-03-InsertLeaf-Exists]]
1. [[Print|Homework-06-Part-04-Print]]
1. [[TreeStringSet::Iterator|Homework-06-Part-05-Iterator]]
1. [[Tree (In)equality|Homework-06-Part-06-Tree-Equality]]
1. [[Tree Statistics|Homework-06-Part-07-Tree-Statistics]]
1. [[Insert at Root|Homework-06-Part-08-Root-Insert]]
1. [[Randomized Insert|Homework-06-Part-09-Randomized-Insert]]
1. [[Check Your Submission|Homework-06-Part-10-Check-Your-Submission]]