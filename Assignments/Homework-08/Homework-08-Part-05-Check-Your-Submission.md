## Background

After all of the work you've done, it's important to make sure that your submission is in good shape, and that you won't lose points for silly things.

## To complete this part of the assignment

- **Run `cpplint chunkylist.hpp chunkystring.hpp chunkylist-private.hpp stringtest-ours.cpp`.** Ensure your code produces no warnings. Note that `clang-format` does some pretty terrible things to templated C++ code, so we don't recommend using it for this assignment. 

- **Compile and run.** Confirm that your code compiles *on docker* with no errors or warnings. (Remove all `.o` files and then `make ` to force everything to recompile, to make sure you see any warnings.) Re-run `cpplint` if you have to make changes to eliminate warnings (and then re-`make` to ensure you haven't broken the code when fixing style!).

- **Run `git status`.** Run `git status` in your source directory and review the output. Make sure that there aren't any modified files in your local working copy that haven't been committed/pushed.

- **Run `git ls-files`.** Run `git ls-files` in your source directory to confirm that the list of files being tracked by git look reasonable, i.e., that no superfluous files (compiled machine code, MacOS .DS_STORE files, etc.) have been accidentally added to the repository.

- **Submit to gradescope.** To turn in your assignment, submit your code on gradescope via GitHub Classroom. 

## Helpful Hints

* For more details on uploading files to Gradescope from GitHub, check out the tutorial on the course Wiki page, [Submitting GitHub Repositories via Gradescope](https://github.com/hmc-cs70-fall2019/Materials/wiki/Gradescope-GitHub)


## Table of Contents

[[Homework 8 Home Page|Homework-08-Writeup]]

1. [[Team Contract|Homework-08-Part-01-Team-Contract]]
1. [[Design Component|Homework-08-Part-02-Design-Component]]
1. [[Testing and Building Component|Homework-08-Part-03-Testing-And-Building-Component]]
1. [[Implementation Component|Homework-08-Part-04-Implementation-Component]]
1. [[Check Your Submission|Homework-08-Part-05-Check-Your-Submission]]
