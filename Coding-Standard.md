# Coding Standards: Python

# Nameing Conventions:
##  Variable Name:
The name of the variable should be written in lower case. The ****"lower_case_with underscores****" style should be used for multiple word variables.

### Example:

my_id
my_address
my_name
for Boolean type variable start with “is/has/have”. (if it’s not necessary then you can use general naming convention).
Examples is_student = True

##   Constants Name:
Constants are normally written in all capital letters, with underscores between words, and are specified at the module level.

###  Example:

MAX_OVERFLOW
TOTAL

##   Method Name:
def my_function():
….print("Hello world!!")

##  Package and Module Names:
Package or module name should be in lower case and short. For multiple word variables, the should be in ****“lower_case_with_underscores”****.

##  Class Name:
Class names should normally use the Pascal Casing convention

###  Example:

class OurClass:
….x = 100

##  Exception Names:
Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix ****“Error”**** on your exception names (if the exception actually is an error).

##  Indentation:
Use 4 spaces per indentation level.

###  Example:
if (this_is_one_thing and
….that_is_another_thing):
….do_something()
