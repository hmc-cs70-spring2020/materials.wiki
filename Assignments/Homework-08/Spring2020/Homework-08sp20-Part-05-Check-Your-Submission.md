## Background

After all of the work you've done, it's important to make sure that your submission is in good shape, and that you won't lose points for silly things.

## To complete this part of the assignment

- **Run `cpplint chunkylist.hpp chunkystring.hpp chunkylist-private.hpp stringtest-ours.cpp`.** Ensure your code produces no warnings. Note that `clang-format` does some pretty terrible things to templated C++ code, so we don't recommend using it for this assignment. 

- **Compile and run.** Confirm that your code compiles *on docker* with no errors or warnings. (Remove all `.o` files and then `make ` to force everything to recompile, to make sure you see any warnings.) Re-run `cpplint` if you have to make changes to eliminate warnings (and then re-`make` to ensure you haven't broken the code when fixing style!).

- **Check idioms.** Make sure that your code follows the [[CS70 Idioms|CS70 Idioms]].

- **Check commenting.** Make sure that `chunkylist.hpp` contains interface comments and `chunkylist-private.hpp` contains implementation comments which comply with the [[CS70 commenting requirements|Commenting]].

- **Check if you've committed and pushed**. Make sure that there aren't any modified files in your local repository that haven't been committed/pushed.  Also make sure that you do *not* include any superfluous files (compiled machine code, MacOS .DS_STORE files, etc.) that may have been accidentally added to the repository.

- **Submit to gradescope.** To turn in your assignment, submit your code on Gradescope. **Make sure you add your partner** to the assignment; remember that you are graded on this!

## Helpful Hints

* For more details on uploading files to Gradescope from GitHub, check out the tutorial on the course Wiki page, [[Submitting GitHub Repositories via Gradescope|Submit-Github-Assignments-on-Gradescope]]


## Table of Contents

[[Homework 8 Home Page|Homework-08-Writeup]]

1. [[Team Contract|Homework-08sp20-Part-01-Team-Contract]]
1. [[Design Component|Homework-08sp20-Part-02-Design-Component]]
1. [[Testing and Building Component|Homework-08sp20-Part-03-Testing-And-Building-Component]]
1. [[Implementation Component|Homework-08sp20-Part-04-Implementation-Component]]
1. [[Check Your Submission|Homework-08sp20-Part-05-Check-Your-Submission]]
