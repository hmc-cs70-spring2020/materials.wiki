Commenting is an important part of helping others understand and use our code.  On every assignment, you will be graded on how well your code is commented.  This page describes the commenting expectations in CS70. 

# Interface comments
Interface comments describe *what* a class or function does.  They always go in the `.hpp` and are intended to help other people who want to use our class or functions.  We should assume that someone reading our interface comments does not have access to our`.cpp` file, so they will rely on these comments to understand what every function and class does.  **A user of our class does not care about *how or why* our code works, so interface comments should only discuss behavior, not implementation**.

Before every single function declaration, you should place a multi line comment with the following format:

```C++
/**
 * \brief Returns the quotient of two numbers
 * \param numerator     The number being divided
 * \param denominator   The number to divide by
 * \returns The result of numerator divided by denominator
 * \warning denominator cannot be equal to zero
 */
double divide(double numerator, double denominator);
```

Once we type `/**` and press enter, VS Code will automatically align the following lines.  We organize this comment with the following tags, which will turn blue in VS Code.
* `\brief`: A one line description of what the function does.  **We must include this for every function**.
* `\param <parameter name>`: Describes what a user of the function needs to know about a particular parameter they will pass in.  **We must include one of these comments for every parameter**.
* `\returns`: Describes what the function returns.  **We must include this for every function that does not return `void`**.
* `\warning`: Warns the user of any potential dangers associated with the function.  This should include any requirements of the parameters or changes in iterator validity.  You can include multiple `\warning` comments, and each can span multiple lines.
* `\note`: Conveys any additional information that we think the user should know about our function, such as a strange edge case or the asymptotic runtime.  You can include multiple `\note` comments, and each can span multiple lines.

These tags allow `doxygen` to automatically generate well-organized documentation for our code.

We must also include an interface comment for each class declaration.  The first line of this comment should be `\class <class name>`, and the second should be a `\brief` comment.  We can also include `\note` comments.

```C++
/**
 * \class Sheep
 * \brief A simple sheep implementation with a hat
 */
class Sheep {
```

[`minheap.hpp`](https://github.com/MatthewCalligaro/CS70Textbook/blob/master/templates/minheap.hpp) from the CS70 textbook provides includes interface comments aligning with the expectations of this class.  

**In order to receive full points on a homework, you must include interface comments which abide by these rules for *every* class and public function in every `.hpp` file you turn in**.  You are encouraged, but not required, to include these comments for private functions. 



# Implementation comments
Unlike interface comments, 
