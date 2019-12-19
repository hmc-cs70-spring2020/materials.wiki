# Valgrind Basics

## What is `valgrind`?

`valgrind` is a tool installed in the CS70 Docker that helps detect memory errors, such as memory leaks or double deletes.  It watches your program while it runs, and monitors every memory access (both reads and writes), and every allocation and deallocation.

There are other tools that do essentially the same thing, but `valgrind` is free software and works reasonably well.

Note that *any* error-detection tool is prone to two issues:

* **False positives**: the system believes it has discovered an error, but the code is actually fine.  In the context of CS 70, false positives are unlikely and so you should view any error discovered by valgrind as indicative of a problem.  But, the place in the code where `valgrind` detects that things have gone awry may not be the origin point of the problem.

* **False negatives**: just because `valgrind` doesn't see any problems doesn't mean there are none, just that the errors that exist in your code aren't ones that it is capable of detecting. For example, `valgrind` does not detect memory errors that result from accessing an out-of-bounds index on a *static* array (e.g., an array allocated on the stack, instead of the the heap). No automated tool can detect all errors. 

What makes a tool like `valgrind` useful isn't that it is *perfect*; it is that it is *helpful*.

## Using `valgrind`

> First you need to compile your program. Valgrind works on the executable, not the source code.

If your compiled program is named `programName`, then normally you would run it with the command
```
./programName
```

If you want to run your program with `valgrind`'s monitoring turned on, you run your program with the command
```
 valgrind --leak-check=full ./programName
```

`Valgrind` will print a bunch of results to the screen. These results will be intermixed with the output of your program. If you want to redirect `valgrind`'s results to a file, you can run the command
```
 valgrind --leak-check=full ./programName 2> valgrind.out
```

This command redirects the *standard error* stream to a file called `valgrind.out`. You can then read that file after the program executes. (Note that, if your program also prints to the standard error stream, this output will also be redirected to `valgrind.out`).

On knuth, you'll probably get an error if you try to redirect standard error (or standard out) to a file that already exists. You can force the command to overwrite the file like so
```
 valgrind --leak-check=full ./programName 2>! valgrind.out
```

## How to Read and Use Valgrind's Results

`Valgrind`'s results look something like this:
```
==15087== Memcheck, a memory error detector
==15087== Copyright (C) 2002-2013, and GNU GPL'd, by Julian Seward et al.
==15087== Using Valgrind-3.9.0 and LibVEX; rerun with -h for copyright info
==15087== Command: ./programName
==15087==
==15087==
==15087== HEAP SUMMARY:
==15087==     in use at exit: 8 bytes in 1 blocks
==15087==   total heap usage: 1 allocs, 0 frees, 8 bytes allocated
==15087==
==15087== 8 bytes in 1 blocks are definitely lost in loss record 1 of 1
==15087==    at 0x4C2A6B0: operator new[](unsigned long) (vg_replace_malloc.c:384)
==15087==    by 0x400954: main (programName.cpp:8)
==15087==
==15087== LEAK SUMMARY:
==15087==    definitely lost: 8 bytes in 1 blocks
==15087==    indirectly lost: 0 bytes in 0 blocks
==15087==      possibly lost: 0 bytes in 0 blocks
==15087==    still reachable: 0 bytes in 0 blocks
==15087==         suppressed: 0 bytes in 0 blocks
==15087==
==15087== For counts of detected and suppressed errors, rerun with: -v
==15087== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 1 from 1)
```

To make sense of the results, first look at the `LEAK SUMMARY` portion. If it says that you have bytes that were "definitely lost", you almost certainly have a leak. If it says that 0 bytes were "definitely lost", you may not have a leak, but you should check the report for other errors.

Read through the middle of the report (after the `Command: ./programName` part). *Look for a filename that contains your code.* There may be lots of files from the standard library where valgrind reports an error. Because those files are part of the standard library, which has been extensively tested and used, they're probably not buggy. Instead, it's an error in the code that we wrote (e.g., an uninitialized value), which is being triggered by the standard library code.  If `valgrind` finds an error in your code, it identifies specific lines where the problem occurred (e.g., where the leaked memory was allocated, or where unallocated memory was written). Go to those lines and see if you can spot the error. Note that sometimes, the error is only *triggered* by the line of code that `valgrind` identifies; the true cause of the error may lie elsewhere.

The Valgrind Quick Start (below) includes explanations of some more sample error messages.

## Further Information

   * [Valgrind Quick Start](http://www.valgrind.org/docs/manual/quick-start.html)
   * [Official Valgrind Documentation](http://www.valgrind.org/docs/manual/index.html)
   * [A nice tutorial on Valgrind](http://pages.cs.wisc.edu/~bart/537/valgrind.html)
