# Unittest — Unit Testing Framework

[Python Unit Test Module](https://docs.python.org/3/library/unittest.html)

## Overview
The unit test unit testing framework was initially inspired by JUnit and had a similar flavor as powerful unit testing frameworks in other languages. It supports test automation, sharing setup and shutdown code for tests, aggregating tests into collections, and independence of the tests from the reporting framework.

To achieve this, unit test supports some essential concepts in an object-oriented way:
## Test Fixture
A test fixture represents the preparation needed to perform one or more tests and any associated cleanup actions. This may involve, for example, creating temporary or proxy databases, directories or starting a server process.
## Test Case
A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. A unit test provides a base class, TestCase, which may be used to create new test cases.
## Test runner
A test runner is a component that orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return an exceptional value to indicate executing the tests.
### Basic Example
The unit test module provides a rich set of tools for constructing and running tests. This section demonstrates that a small subset of the tools suffices to meet the needs of most users.
Here is a short script to test Arithmetic String methods:
![](https://github.com/Abrar-Shahrirar/CSE-327-Group-7/blob/master/static/images/Database%20Schema/1%20(2).png)

Output:

![](https://github.com/Abrar-Shahrirar/CSE-327-Group-7/blob/master/static/images/Database%20Schema/2.png)

## Usage
* Import unittest
* Test name must start with test_
* From terminal run command: python file_name.py

### Testing these methods:
![](https://github.com/Abrar-Shahrirar/CSE-327-Group-7/blob/master/static/images/Database%20Schema/3%20(2).png)

### Test Class
![](https://github.com/Abrar-Shahrirar/CSE-327-Group-7/blob/master/static/images/Database%20Schema/4%20(2).png)

### Button Testing:

![](https://github.com/Abrar-Shahrirar/CSE-327-Group-7/blob/master/static/images/Database%20Schema/5%20(2).png)

### Output:

![](https://github.com/Abrar-Shahrirar/CSE-327-Group-7/blob/master/static/images/Database%20Schema/6.png)

### Test Class 2:

![](https://github.com/Abrar-Shahrirar/CSE-327-Group-7/blob/master/static/images/Database%20Schema/7%20(2).png)

### Output

![](https://github.com/Abrar-Shahrirar/CSE-327-Group-7/blob/master/static/images/Database%20Schema/8.png)









