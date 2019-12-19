[Doxygen](http://www.stack.nl/~dimitri/doxygen) is a commenting system compatible with several C like languages. 
Similar to [Javadoc](http://www.google.com/search?q=javadoc), it can extract specialized comments from source code and convert this plus other information such as method declarations into a human-readable, easily-navigable PDF (via the LaTeX typesetting system) or as HTML pages, viewable in a web browser. 

If you ever need more information, the [Doxygen Manual](http://www.stack.nl/~dimitri/doxygen/manual.html) will help you greatly in this quest.

## Using Doxygen on the CS Cluster

Doxygen is installed on the Lab Macs, on `knuth`, and in the provided Docker image. Doxygen has both command-line and GUI versions; for simplicity, we'll use the command-line version in this class.  

To run Doxygen on your CS 70 code, change directories until you are in your assignment folder where our provided `doxygen.config` file resides (e.g. `cd Homework-06_jeff_julie`), then run the command 

```bash
  doxygen doxygen.config
```

This will produce a `documentation` folder with `latex` and `html` subdirectories. 

Assuming you're on a Mac, you can view the HTML output in your web browser by running the command
```bash
  open documentation/html/index.html
```
(you can also navigate to the folder, find `index.html` and double-click on it if you prefer).

If you want PDF output, you'll be pleased to know that doxygen also produces output for the `LaTeX` typesetting system.  You can typeset this documentation as a PDF file by running
```bash
  cd documentation/latex
  make
```
and open the resulting PDF file by running
```bash
  open refman.pdf
```
(or by finding the PDF file and double clicking on it.)

*Don't* add the generated documentation to GitHub.  We use GitHub to hold our *source* files, not files generated from our sources by tools we run.

Also, *don't* put the documentation files on the Internet, since they'll often contain answers to assigned work.

The `open` command only works on Macs.  If you're logged into `knuth` from one of the Lab Macs, both machines access the same shared network filesystem, so simply open your generated documentation files directly the Mac rather than doing so on knuth (open a separate terminal window where you're not logged into `knuth`, navigate to the right directory, and use the `open` command; or find the files using the Finder).  If you're logged into `knuth` from your own machine, the easiest thing is probably to generate PDF documentation, and then copy the PDF file back to your own machine and view it there. For file copying, you may wish to investigate the `scp` command. 
<!-- Alternatively, if you logged in with X11 support (i.e., `ssh -X`) you could run `firefox documentation/index.html` to run a web browser on `knuth` and display on your machine's screen.
-->

## How to Write Nicely Formatted Doxygen Comments

As you know, C++ uses two types of comments: In-line and Block. You can tell Doxygen that it should look at your comment by using either an extra `/` symbol or a `!`. Doxygen assumes that comments are associated with the next declaration in the code (i.e. Top-Level Variable declaration, Class declaration, etc.) unless you use a `<` symbol, in which case it looks at the previous declaration. 

e.g.
```c++
// Constant Declarations.
// This comment and the above are ignored by Doxygen!

/// Number of organisms in colony (aka population)
const int COLONY_SIZE = 5000;

//! Number of generations
const int MAX_GENERATIONS = 50;

const double MUTATION_PROBABILITY = 0.05; ///< Probability of mutation

const double PERCENT_BREEDING = 25.0; //!< Percentage who survive to next generation
```

or

```c++
/**
 * \brief Environment constructor.
 * \details The colony of organisms "live" in an environment that
 *          provides the conditions under which natural selection
 *          occurs.  The environment is the judge of how fit each
 *          organism is.  The outer code always assumes that the
 *          smaller a fitness value is, the better. 
 */
NatSelEnv::NatSelEnv(bool cyclic /**< If True then we're solving TSP instead of finding a path*/, bool invert,
                     int size, const double* distances)
    : cyclic_(cyclic), invert_(invert), size_(size), distances_(distances)
{
    // Nothing (else) to do.
}

/*!
 * \brief Look up two nodes in the matrix and return the distance between them.
 * \returns Distance between two nodes.
 */
double NatSelEnv::distance(int x, int y) const
{
    return distances_[x * size_ + y];
}
```

Doxygen sees the two styles for each type of comment as completely equivalent. Obviously, it is greatly preferable for sanity purposes to pick one Doxygen comment style and to be consistent. 

Doxygen is for creating the type of high level comments that are useful for understanding when to use a function, but not necessarily its inner workings, and thus you should not try to use Doxygen-style comments within a function.

## How to Use Doxygen Tags

Tags are used similarly to other documenting systems as JavaDocs to provide meta-information useful for Doxygen to understand the comments. 

Tags are denoted with either a `\` or `@` (similarly to LaTeX formatting for the former and JavaDoc for the latter). Once again, they are equivalent.  In CS 70, we have chosen to standardize on `\`. 

The tags that you will find useful are
* *General tags*   
 * `\brief` tells Doxygen that all text until the next tag is a "brief" comment. This is typically used for the one-sentence description of something. If you are using a single-line comment, the `\brief` tag is implied.
 * `\details` tells Doxygen that all text until the next tag is a "detailed" comment. This is where information important to use of something should be stated, e.g. stating whether Copy Constructor and Assignment operator are disabled or not and why.
 * `\remarks` is another 'until next tag'. This will be used in given and solution code to denote information meant to help you learn. You might expect to see a justification for the method of something or a note about other possible solutions.
 * `\cond CONDITIONNAME` and `\endcond` are similar to `#IFNDEF CONDITIONNAME` and `#ENDIF`. You will typically see this used as `\cond NEVER` to mark information that we wish to hide from Doxygen such as function declarations.
* *File specific tags*
 * `\file filename.ext` tells Doxygen that comments in this block are related to the file `filename.ext`. If you don't use this, then Doxygen will ignore the file unless EXTRACT_ALL is set to true in your configurations! This is important!
 * `\authors Jeff Amelang, Julie Medero` when used in a `\file` block does exactly what you might think.
      * `\todo` denotes a list of todo items.
* *Class specific tags*
 * `\class ClassName` tells Doxygen that comments in this block are related to class `ClassName`. Useful for clarity.
* *Function specific tags*
 * `\pre` denotes Preconditions. This is mostly useful for method functions to denote the state of the object before this function is called.
 * `\param parameterName` denotes a description for parameterName. This is useful if a longer description of a parameter is necessary, otherwise simply use `///<comment` or `/**< comment */` after the parameter declaration.
 * `\post` denotes Postconditions. This is mostly useful when a method changes the object it belongs to.
 * `\return` or `\returns` denotes what the return value of a function means. 
* *Mainpage specific tags*
 * `\mainpage TITLE` tells Doxygen to use TITLE as the title for your main page. It also states that all following comments in this block are to be used as mainpage comments. See below for more.
 * `\tableofcontents` creates exactly what the name implies for the page that you're on. This tag similarly to `\section` only has meaning within a page definition. It also will do nothing for the LaTeX output, only showing up in the .html.
 * `\section sec_id SECTION NAME` creates a new section called SECTION NAME. Text following this tag will be placed in the section. There is a `\subsection` tag which works identically.

In addition to using Doxygen tags, you can use HTML tags as you might in a normal HTML file. If you do, Doxygen will attempt to use a LaTeX equivalent on the LaTeX output.

## Mainpage

Mainpage comments will create either the index page of the HTML documentation or the first section of the PDF file. Technically you can place mainpage sections in any file, but putting more than one in a C++ project will cause crazy undefined behavior. Because of this, it is strongly advised to place mainpage comments in a special `mainpage.dox` file (.dox is read by default by doxygen). The contents could look something like
```c++
/**
 * \mainpage HW1: Assignment Title here
 *
 * \tableofcontents
 *
 * \section intro_sec Introduction
 *
 * This program does cool stuff if you give it reasonable input.
 *
 * \section use_sec Usage  
 * 
 *  program [-d]
 * 
 * Switches can be used to modify the program behavior as follows:
 *
 *      -d      Produce debugging output
 *
 * \section goal_sec Goals
 *
 * The goal of this assignment was to write code that compiled.
 */
```

Notice that the `-d` switch description is indented four spaces from the last description, and has a blank line before it. Doing so separates it into a special code block. If you wish to use monospaced font (to look like code) inline, then you must use backticks (i.e., `/// This comment talks about a `variable` named variable.`)

If you want to create an additional page in your documentation (IE: to describe how an algorithm works), then use the `\page` command in place of `\newpage`. Because these documents do not directly relate to one .cpp or .hpp file over another, it is advised that they be placed in their own .dox files. You can make a link to a page from anywhere (mainpage, class details, etc.) by using the `\ref page_id "Some text that'll display as a link"` tag.

Make sure to add mainpage.dox and doxygen.config to the svn repository if they aren't already present.

### Gotchas

Doxygen uses the C Preprocessor to analyze code before generating its documentation. This means if you use an `#if 0` to hide your code from the C++ compiler, it'll also hide the code from Doxygen.

***
<!--
## Viewing Doxygen's output on a remote machine

If you're `ssh` ing into `knuth` (rather than using the lab Macs), you can still view Doxygen's output! Here's how:

1. Navigate to Doxygen's html output folder (e.g., by running `cd documentation/html` from your assignment directory).
2. Pick two numbers `n` and `m`.
3. Run the following command: `python -m SimpleHTTPServer 80nm` (where `n` and `m` are the numbers you chose). This command starts a webserver that runs in your documentation directory. If you get a Python error message whose last line says something like: `socket.error: [Errno 98] Address already in use`, then go back to step 2 and pick different numbers (because someone else is already using those number for _their_ webserver). 
4. Open a browser on your own machine and navigate to: `http://knuth.cs.hmc.edu:80nm`. Tada!
5. When you're all done, you should kill your webserver by typing `^C` (i.e., `control` + `C`) in the `knuth` terminal where you started the webserver.

## Experts: Using Doxygen on Your Own Machine

[Download](http://www.stack.nl/~dimitri/doxygen/download.html#latestsrc) the relevant version of Doxygen for your machine. Doing so will mean you can use the GUI front end, should you so desire.

On the Mac, the command-line tool is located in `Doxygen.app/Contents/Resources/doxygen`.  Copy it somewhere where you'll find it, symlink it, or arrange to put it on your `PATH`.  

If you are using the GUI, once it loads, open the configuration file (e.g. `cmd+o` or on the menubar `File -> Open`) which should be the doxygen.config file within your assignment directory. If you wish, use the Wizard or Expert tabs to make any changes to the configuration file (A useful one is Expert -> Build -> EXTRACT_ALL to print information about even undocumented code) then be sure to save your changes like any normal file editing. When you want to create the html and latex directories, go to the Run tab and click the =Run doxygen= button. 

The rest is identical to using Doxygen on CS Cluster, except obviously hosting the HTML documentation. 

-->