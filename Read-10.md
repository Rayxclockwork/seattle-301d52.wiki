A call stack is the order in which the code runs, keeping each function in order so one function will complete everything it needs to in order for the next section of code to run correctly.
At the end of each 'call' it gets removed from the stack and the code continues to the next function needed.
A call stack will only do one thing at a time and, as long as the code is written out correctly, will stay synchronous.


The best first step to debugging code is checking for error messages. Typically an error message (especially on a linter) will point out the line in which the error occurred.
They can point out type, range, syntax, and reference errors. 
There are also handling errors.
However, there are plenty of helpers to prevents bugs, such as linters and quokka (evaluates code as you type it up)

