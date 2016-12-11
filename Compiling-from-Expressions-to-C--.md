In order to compile Expressions code to C++ (Which is the intermediate language used in this compiler), the compiler itself will have to be compiled. This can be done in Xcode by 'Archiving' it, for example unto the Desktop.

When the compiler is compiled, it will be created as a folder containing the 'expressions' executable, along with 'std.expr' and 'std.cpp' files. The 'std.expr' and 'std.cpp' files contains standard functions that the compiler will always use. The 'expressions' file is the compiler itself.

If we want to compile a file, for example the 'helloworld.expr' file, we would use the following in the Terminal:
```
PATH/TO/expressions PATH/TO/helloworld.expr
```
This will run the compiler and input the 'helloworld.expr' file. If everything is successful, the compiler will print out how to compile and run the C++ code. If no output location is given to the compiler, it will save the C++ code as '~/Desktop/intermediate.cpp'. This can be compiled and run using:
```
g++ -std=c++11 ~/Desktop/intermediate.cpp -o exprIntermediate; ./exprIntermediate
```

If another output file is wanted, this can be given as the second argument to the compiler. If we want to save the output file in the home folder as 'helloworld.cpp', we can use the following:
```
PATH/TO/expressions PATH/TO/helloworld.expr ~/helloworld.cpp
```
