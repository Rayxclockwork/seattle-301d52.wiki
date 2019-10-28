Concepts of Functional Programming and Refactoring Javascript

Pure functions are used with the same parameters passed in them, no external objects, to keep the same answer every time.
Anything that relies on external information is no longer pure as those files can change. It is also not pure if it relies on a random number generator. 
Pure functions have no observable side effects such as changing a global variable.

Benefits to this include the code being easier to test and using variables without actually having to change them.
Keeping variables immutable and functions pure can be done with recursion.


Higher order functions return a function as a result or takes in multiple functions as an argument.

