# Part 11: Check Your Submission

## Background

After all of the work you've done, it's important to make sure that your submission is in good shape, and that you won't lose points for silly things.

## To complete this part of the assignment

- **Run cpplint.** Run `cpplint *.cpp` and fix any remaining problems.

- **Check idioms.** Confirm that you have followed all of the [CS70 idioms](https://github.com/hmc-cs70-fall2019/Materials/wiki/CS70-Idioms).

- **Check if code works.** Confirm that your code compiles *in Docker* with no errors or warnings. (Run `make clean` and then `make main` to force everything to recompile.) Re-run `cpplint` if you have to make changes to eliminate warnings.

- **Run git status.** Run `git status` in your source directory and review the output. Make sure that there aren't any modified files in your local working copy that haven't been committed/pushed.

- **Run git ls-files.** Run `git ls-files` in your source directory to confirm that the list of files being tracked by git look reasonable, i.e., that no superfluous files (compiled machine code, MacOS .DS_STORE files, etc.) have been accidentally added to the repository. In particular, you should not have anything in your frames directory (i.e., individual text files) or any `.gif` files in the repository. We will generate the final animation by running your `our-movie` program ourselves.

- **Submit to gradescope.** To turn in your assignment, submit your code on gradescope via GitHub Classroom. 

## Helpful Hints

* For more details on uploading files to Gradescope from GitHub, check out the tutorial on the course Wiki page, [Submitting GitHub Repositories via Gradescope](https://github.com/hmc-cs70-fall2019/Materials/wiki/Gradescope-GitHub)

## Table of Contents

1. [[Written Questions and Partner Contract|Homework-04-Part-01-Written-Questions-and-Partner-Contract]]
1. [[Create car.hpp|Homework-04-Part-02-Create-car.hpp]]
1. [[Create car.cpp|Homework-04-Part-03-Create-car.cpp]]
1. [[Create train.hpp|Homework-04-Part-04-Create-train.hpp]]
1. [[Create train.cpp|Homework-04-Part-05-Create-train.cpp]]
1. [[Write A Makefile|Homework-04-Part-06-Write-a-Makefile]]
1. [[Implement Car Member Functions|Homework-04-Part-07-Implement-Car-Member-Functions]]
1. [[Test Your Car Class|Homework-04-Part-08-Test-your-Car-class]]
1. [[Implement Train Member Functions|Homework-04-Part-09-Implement-Train-Member-Functions]]
1. [[Interactive Experiments|Homework-04-Part-10-Interactive-Experiments]]
1. [[Check Your Submission|Homework-04-Part-11-Check-Your-Submission]]