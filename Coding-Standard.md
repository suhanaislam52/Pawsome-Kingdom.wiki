# Coding Standard (Python)

## Variable name

Variable names should be in lower case. For multiple word variables they should be arranged like “lower_case_with_underscores”.

### Example
number_of_vehicle

type_of_vehicle

Boolean type variables that start with a “is/has/have” should also have its words separated using underscore with all letters in lowercase. We can use a general naming convention here.

Example:
is_accident_prone = True


## Constants Name
Constants should be written in all capital letters with underscores separating words. Constants should be defined on a module level. 
### Example
FLAG

CONSTANT

## Package and Module Names
Package or module name should be  short and in lower case. For multiple word variables it should be in “lower_case_with_underscores”. Use of neither Camel casing nor Pascal Casing is suggested. 


## Exception Names
Exceptions should be classes and so the class naming convention applies here. We should use the suffix “Error” on our exception names (if the exception actually is an error).


## Line Length
Each line should have a maximum of 100 characters. 


## Avoid Abbreviations
No unnecessary abbreviations should be used, unless it is widely known. This is to keep the code clear. 


## Method Name
Method names should in lower case. If there are multiple words, then use underscores to separate the words like this “lower_case_with_underscores”.
Use one leading underscore only for non-public methods and instance variables.
### Example

    def multiply_by_two(x):

	    return x * 2

 
## Class Name
Start each word with a capital letter. Do not separate words with underscores. This style is called Pascal case.
### Example

    class ClassWithMethods:

	    def first_method(self):

    	    return None
 
## Indentation
Use four consecutive spaces to indicate indentation. Do not use any tabs.
### Example 
Focus on the indented call to print()

    x = 3
    if x > 5:
	    print("x is larger than 5")
 
## Blank lines and White spaces
* Surround top-level functions and classes with two blank lines. 
* Surround method definitions inside classes with a single blank line. 
* Use blank lines sparingly inside functions to show clear steps. 
* Always surround these binary operators with a single space on either side: arithmetic operators (+, -, *, /), assignment operators (=), augmented assignment operators (+=, -=), comparisons operators (==, <, >, !=, <>, <=, >=), logical operators (and, or, not).
* Avoid whitespace 1) immediately inside parentheses, brackets or braces, 2) Immediately before a comma, semicolon, or colon, 3) immediately before the open parenthesis that starts the argument list of a function call, 4) Immediately before the open parenthesis that starts an indexing or slicing.


## Comments
* Use complete sentences for comments, starting with a capital letter.
* Indent block comments to the same level as the code that they describe.
* Separate paragraphs by a line containing a single #.
* Use inline comments sparingly.
* Write inline comments on the same line as the statement they refer to.
* Start inline comments with a # and a single space, like block comments.
* Make sure to update comments if you change your code.
### Example
### Block comment
     # Calculate the solution to a quadratic equation using the quadratic
     # formula.
     #
     # A quadratic equation has the following form:
     # ax**2 + bx + c = 0
     #
     # There are always two solutions to a quadratic equation, x_1 and x_2.
     x_1 = (-b + (b**2 - 4 * a * c) ** (1 / 2)) / (2 * a)
     x_2 = (-b - (b**2 - 4 * a * c) ** (1 / 2)) / (2 * a)
 
### Inline comment
     x = 5  # This is an inline comment   