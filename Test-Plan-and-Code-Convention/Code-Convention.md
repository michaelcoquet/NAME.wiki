# Code Convention

Work in Progress. These are mostly just notes for next version.

For our project we have decided to use the existing [PEP 8 style guide](https://www.python.org/dev/peps/pep-0008/) for Python. We decided to go with this style guide as no one in our group had any strong feelings about how we should style our code, and by picking an existing style guide we can get experience working in a style we may differ in aspects to the code we have individually been writing. A summary of PEP 8 and relevant conventions are below.

## Lexical Conventions
- Spaces only for indentation
- 4 spaces indentation for a block
- Every line of code must not exceed 79 characters ( Can bump up to 99 characters if group agrees)
- Linebreaks will precede binary operators (+, -, *, etc) 
- Classes and top level functions will be preceded and followed by two blank lines
- Methods within a class will be preceded and followed by one blank line
- Double quotes will be used to denote Strings: ", not ' (Can be changed if we want)
- never use =, !=, with None. Use is, is not
```markdown
```python
def NoTabsAllowed():
    #4 spaces precede this line
    
```
```                          
## Code Documentation Conventions
- Comments are to be complete sentences, starting with a capitalized character
- Write docstrings for all public modules, functions, classes, and methods.
- Non-public methods will not have docstrings but will have a comment to describe what it does
(will post examples here)

## Naming
- anything public or visible to the user will reflect usage rather than how it is implemented
- variable names will be written in mixedCase (add more examples or show in code examples)
- class names will use CapWords convention
- function names should be lower case
- attributes: no leading underscores, 
- Modules should have short, all-lowercase names. Underscores can be used in the module name if it improves  readability. Python packages should also have short, all-lowercase names

## Errors and Exception
- Derive exceptions from Exception rather than BaseException
- Class naming conventions apply here, although you should add the suffix "Error" to your exception classes if the exception is an error. 
- make an example. Refer to documentation for more rules.

