IF/ELSE statements
- used so the application can run different outcomes based on predefined factors
- usually it interrogates one or more variables to determine which outcome will run
- syntax:
           if(condition){
               outcome1
           }
           else{
               outcome2
           }
- when the condition is true, the first outcome will run
- when the condition is false, the second outcome will run


FOR statements
- used to run the same code multiple times until a certain state is reached
- a different variable will be used for every time the code will run
- mostly used to loop through arrays of data
- syntax:
           for(variable, final state){
               code that uses the variable
           }


WHILE statements
- used to run the same code multiple times until a certain condition is false
- syntax:
           while(condition){
               code;
               update variables;
           }
- when the condition is true, the code will run and the variables used in the condition will be updated
- if the condition is still true after the variables are updated, the code will run again and the variables will be updated once more
- when the condition becomes false, the code will stop running and the application will move to the next section of the code
