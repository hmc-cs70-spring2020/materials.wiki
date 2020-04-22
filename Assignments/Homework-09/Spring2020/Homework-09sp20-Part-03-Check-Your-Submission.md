## Background

After all of the work you've done, it's important to make sure that your submission is in good shape, and that you won't lose points for silly things.

## To complete this part of the assignment

- **Run `cpplint chunkystring.cpp chunkystring.hpp iterator.cpp`.** Run `cpplint chunkystring.cpp chunkystring.hpp iterator.cpp` and ensure your code produces no warnings.

- **Compile and run.** Confirm that your code compiles *on docker* with no errors or warnings. (Remove all `.o` files and then `make ` to force everything to recompile, to make sure you see any warnings.) Re-run `cpplint` if you have to make changes to eliminate warnings (and then re-`make` to ensure you haven't broken the code when fixing style!).

- **Run `git status`.** Run `git status` in your source directory and review the output. Make sure that there aren't any modified files in your local working copy that haven't been committed/pushed.

- **Run `git ls-files`.** Run `git ls-files` in your source directory to confirm that the list of files being tracked by git look reasonable, i.e., that no superfluous files (compiled machine code, MacOS .DS_STORE files, etc.) have been accidentally added to the repository.

- **Submit to gradescope.** To turn in your assignment, submit your code on gradescope via GitHub Classroom. 

## Helpful Hints

* For more details on uploading files to Gradescope from GitHub, check out the tutorial on the course Wiki page, [Submitting GitHub Repositories via Gradescope](https://github.com/hmc-cs70-fall2019/Materials/wiki/Gradescope-GitHub)



## Table of Contents

[[Homework 9 Home Page|Homework-09-Writeup]]

1. [[Copy Files and Update Makefile|Homework-09-Part-01-Copy-Files-And-Update-Makefile]]
1. [[Finish ChunkyList|Homework-09-Part-02-Finish-ChunkyList]]
1. [[Check Your Submission|Homework-09-Part-03-Check-Your-Submission]]
