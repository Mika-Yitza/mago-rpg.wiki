Variable types: int
- when we want to use variables for mathematical calculations, we need to make sure that their type is int (integer)
- if we want to use a numerical value displayed as string (text), we will have to change the variable type
- example: const a = '42'; const b = parseInt(a);
- in the above example the variable 'b' can be used in mathematical calculations (sums, divisions, etc)

Functions
- a block of code that can be used anytime during the runtime
- optionally, the function can use parameters, that will let us generate different outcomes when using the same function
- optionally, the function can return a value that can be used when the function is called
- syntax:
           function myFunction(a, b) {
                const sum = a + b;
                return sum;
           }

Using functions
- when calling a function without parameters, it is enough to mention it's name: myFunction()
- when calling a function with parameters, the number of values used is the same as the number of parameters used when defining the function: myFunction(4, 5)
- in this example, we would call the function defined above, and the parameters will take the values we used (a=4, b=5)
- the function will then performed the defined actions, calculating the sum of the numbers and then returning it
- if necessary, the value returned by the function can saved as new variables: 

const mySum1 = myFunction(4, 5);
const mySum2 = myFunction(3, 9);
- resulting for the variable mySum1 to be initialised as 9 and mySum2 as 12 