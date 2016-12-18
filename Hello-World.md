The following code creates a simple 'Hello World!' example:
```
define main: -> Int {
  printLn("Hello World!")
  0 
}
```
We define a 'main' method (Which is used as the entrypoint and is therefore always required in Expressions). We then print 'Hello World!' and a newline (Using printLn, which ends with a newline). Finally we return 0, as ```main``` is expected to return an integer, and 0 means that everything went well.

To compile this into intermediate code check [Compilation](https://github.com/Krillere/Expressions/wiki/Compiling-from-Expressions-to-Cpp)