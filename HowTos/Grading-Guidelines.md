# Clarity
<a name="clarity"/>
Work with excellent clarity has the following properties:

* *Written work*: Clear and easy to tell if the answer is correct or not.
* *Comments*: Consistently make the code clearer.
* *Code*: Clear and easy to believe correct or incorrect.

# Elegance
<a name="elegance"/>
Work with excellent elegance has the following properties: 

* *Design*: The code is modular and extensible, it uses helper functions where appropriate, it does not leak implementation details, and it uses library calls where appropriate.
* *Good practices*: The code does not employ techniques that would be hurtful in large projects.

# Style
<a name="style"/>
Work with excellent style has the following properties: 

* *Layout and indentation*: Consistent with [Google's C++ style guide](http://google.github.io/styleguide/cppguide.html); whitespace aids readability.
* No code files have lines longer than 80 characters.
* Indentation is added using space characters, and not tab characters.

    Note: In order to check that all code lines have at most 80 characters, as well as a few whitespace considerations, use the `cpplint` program within Docker.

    Example: 

    ```  
    cs70 DOCKER > cpplint *.cpp *.hpp
    ```
    
    If your directory doesn't have any `hpp` files, you can omit `*.hpp`. Also, note that markdown (`.md`) files and `Makefile`s do not need to be checked with `cpplint`.

* *Variable names*: Descriptive and adhere to CS 70 style.
* *Code*: Uses idioms where appropriate.

# Overall submission quality
<a name="submission_quality"/>
You are practicing how to maintain a repository, and part of your grade will take into consideration your homework repository's quality.
This includes the repository missing files, having weird extra files, not being in a compilable state, and other things that would put off experienced programmers when looking at or trying to use your repository.