

For our project we have decided to use the existing PEP 8 style guide for Python. We have chosen to follow a pre-made style guide for several reasons. First, none of us held any strong opinions on how our code should be written so following a guide would not be too uncomfortable. Second, working with an established and popular guide will allow us to develop an understanding of the style which can be used to better read and understand other Python projects in the future which may have been developed along similar lines to PEP 8. 

We will be using Python 3.9.0.

A link to the PEP 8 style guide can be found [here](https://www.python.org/dev/peps/pep-0008/).



## Lexical Conventions

The PEP 8 style guide allows for multiple options concerning several aspects of code convention. The options we have chosen and some examples are below with examples of how they should appear.

Spaces are to be used for indentation and blocks of code will be preceded by 4 spaces. 

No line of code should exceed 96 characters.

Strings are to be denoted using double quotes. ", not '

Naming conventions will generally be as follows. Variable names will follow a mixedCase format. Function names will be entirely lower case. Class names will be written in the CapWords style, exception classes should follow the name convention but with 'Error' at the beginning of its name. Attribute names should not have any leading underscores. Modules and package names should be entirely lowercase. Anything that is set to public or is visible in anyway to the user shall be named based on usage, not named based on its implementation.

In cases where the conditional of an if statement needs to be split into multiple lines, we will use the following format:

```python
if (thisLineIsToolong or
    thatLineIsTooLong):
    proceed()
```

Continuation lines in general will follow the same format and be aligned with the appropriate opening delimiter as in the following example:

```python
def toomanyarguments(argOne, argTwo,
                     argThree argFour):
    proceed()    #Code proceeds here with 4 space indentation
```

When necessary, binary operators will appear after a line break and never before:

```python
adding = (number
          + otherNumber
          - numbers)
```

In general binary operators will have one space on either side. If mixing multiple operators in a single line, operations with a higher priority will have no space:

```python
t = t - 5      #A normal line with a space on both sides of the operators
t = t*9 + 6*9  #Multiplication has a higher priority than addition so no space is used
t = (t-9) * (9-10) #Operations in the brackets now have a higher priority than multiplication so no space is used
```

Closing braces, parenthesis and brackets will be aligned with all the other elements if split across multiple lines as follows:

```python
list = [
    a, b, c,
    d, e, f
    ]
```

An example of how indentation and formatting may look with multiple blocks of code:

```python
def example(arg):
    if(this or that):      #4 spaces of indentation
        while(True):       #8 spaces
            print(arg)     #12 spaces
        print("Done")
    return 0
```


## Documentation Conventions

All comments are to be written in proper and complete sentences and begin with a capitalized letter. Docstrings will be written at the beginning of each method and class. Inline comments are to be used to explain functionality of basic lines of code when necessary.
Comments relating to a block of code must be indented to the same level the block in which it refers to. Lines of comments shall not exceed 72 characters.  

Doc strings should always use triple """. If the docstring is a single line the closing quotations should be included on the same line. If the docstring covers multiple lines the closing quotations should be on a newline at the bottom.

Example of a single line docstring:

```python
def singledoc():
    """This is a single line"""
```

Example of a multiline docstring:


```python
def multidoc():
    """This is a single line
    and this is where the second line starts
    """
```

An example of how a larger piece of code should be documented:

```python
def example(arg):
    """This is an example piece of code
    it does nothing but it is well documented
    """
    #This comment block describes this if
    #statement and code which is on the same level
    #indentation
    if(this or that):
        #Now this comment block describes what the
        #while loop is doing      
        while(True):       #This will always be true and the program never ends
            print(arg)
        #Comment block will continue here     
        print("Done")
    #And finally the block would
    #Come back to this indentation
    return 0
```

                          



