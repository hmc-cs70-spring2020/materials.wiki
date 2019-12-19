## How to Read Input

Just as output is written to an `ostream` such as `cout` or
`cerr`, input is read from an `istream` such as `cin`.
Doing so for this assignment will require that you use several C++ I/O
features.  Most of these features are enabled when you `#include <iostream>`.

You read characters from a file to load your Sprites in the `asciimation` assignment, using code like this:
```c++
char nextCharacter;
while (cin.get(nextCharacter)) {
    // ... do stuff with nextCharacter
}
```

In this code, the loop will exit when there are no more characters available on `cin`, i.e., when `EOF` (end-of-file) was hit.  Note that `EOF` is not the same as the end of a line.

One way to get input to `cin` for your program is to do I/O redirection on the command line. For example, 

```
./program < my-input-file.txt
```

will redirect the contents of `my-input-file.txt` to the `cin` of `program`. `program` does not have to deal with (and will never see) the I/O redirection part of the command line.  All Unix shells handle I/O redirection for you automatically, before your program is executed.
 
## Reading Files

The dictionary must be read from a file whose name is given on the command line.  Before you can read a named file, you must `#include <fstream>`.  Then you must *open* the file, read it, and *close* it.  In C++, doing so is easy: you open a file by creating an `ifstream` (for reading) or `ofstream` (for writing).  The file is automatically closed when the associated `ifstream` or `ofstream` is destroyed.

Once you have created an `ifstream`, you can read from it just as if it were `cin`.

To make this explanation more concrete, suppose you want to read characters from a file named `myfile.txt`.  You could write some code like

```c++
ifstream inputStream("myfile.txt");
if (!inputStream) {
    // ... Oops, myfile.txt doesn't seem to be available!
}

char nextCharacter;
while (inputStream.get(nextCharacter)) {
    //... do stuff with nextCharacter
}
```

Of course, in most cases you won't want to hardwire the filename into your code.  (Even if you did, it counts as a *magic number*, so you should define it as a `const string` rather than sticking it into the middle of your program.)

Here is a very similar example:

```c++
bool readFile(const string& whichFile) 
{
    ifstream inputStream(whichFile);
    if (!inputStream) {
        return false; // Couldn't open file
    }
    char nextCharacter;
    while (inputStream.get(nextCharacter)) {
         // ...do stuff with nextCharacter
    }
    return true;
}
```

In this case, the filename is a `const string&` variable named `whichFile`, passed as a function
argument.  This function returns `true` if the file was successfully read.