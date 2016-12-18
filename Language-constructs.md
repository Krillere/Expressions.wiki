```
define main: -> Int {
  printLn("This will be printed to the console!")
  0
}

# If test
define ifTest: Int a -> Int {
  if a == 1 { 1 } { 2 } # Returns 1 if input is 1, otherwise it returns 2.
}

# Switch test, returns 1 if input is 1, 2 if input is 2, otherwise returns 3.
define switchTest: Int a -> Int {
  switch a == 1 { 1 }
         a == 2 { 2 }
         else { 3 }
}

# Let test, returns 3
define letTest: -> Int {
  let Int a = 1, Int b = 2 {
    a + b 
  }
}

# Lambda test
define lambdaTest: Int a -> Int {
  let (Int -> Int) addFunc = lambda (Int inp -> Int) { inp + 1 } {
    addFunc(a) # Returns a+1
  }
}

```