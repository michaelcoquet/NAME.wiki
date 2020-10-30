

For our project we have decided to use the existing PEP 8 style guide for Python. We have chosen to follow a pre-made style guide for several reasons. First, none of us held any strong opinions on how our code should be written so following a guide would not be too uncomfortable. Second, working with an established and popular guide will allow us to develop an understanding of the style which can be used to better read and understand other Python projects in the future which may have been developed along similar lines to PEP 8. 
Python 3.9.0
A link to the PEP 8 style guide can be found [here](https://www.python.org/dev/peps/pep-0008/).



## Lexical Conventions

Spaces are to be used for indentation and blocks of code will be preceded by 4 spaces. 

No line of code should exceed 92 characters.

Strings are to be denoted using double quotes. ", not '

Naming conventions will generally be as follows. Variable names will follow a mixedCase format. Functions names will be entirely lower case. Class names will be written in the CapWords style, exception classes should follow the name convention but with 'Error' at the beginning of its name. Attribute names should not have any leading underscores. Modules and package names should be entirely lowercase. Anything that is set to public or is visible in anyway to the user shall be named based on usage, not named based on its implementation.


## Documentation Conventions

All comments are to be written in proper and complete sentences and begin with a capitalized letter. Docstrings should be written for all public modules, functions, classes and methods while non-public methods will just have a comment to describe what it does. 
Comments relating to a block of code must be indented to the same level the block in which it refers to. We should try to avoid using inline comments unless we deem them to be absolutely necessary. Lines of comments shall not exceed 72 characters.  

Doc strings should always use triple """. If the docstring is a single line the closing quotations should be included on the same line. If the docstring covers multiple lines the closing quotations should be on a newline at the bottom.


## Code Examples of Convention

More will be added later today


```python
def NoTabsAllowed():
    #4 spaces precede this line
    
```
                          



