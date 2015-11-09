The purpose of this lab is to:
- Create a Function
- Return a value from a function


### Setup
You have to create a function called isTeenager that takes in age and returns true if it is a teen number and false if not.

First - Lets look at the basic structure of a function. 
There are a few ways to write a function in JS.
```
var isTeenager = function(age){

};
```
```
function isTeenager(age){
 
};
```


###Lets add our logic to the function
Since the purpose of this function is to tell us if the age is a teenager we know exactly what to look for. Lets check if the age is greater than 12 AND the age is less than 20 and if it meets those conditions, you are a teenager otherwise false.

```
var isTeenager = function(age){
  if (age < 20 && age > 12){
    return true;
  } else {
    return false;
  };
};
```
The above function we check for the age fitting between 12 and 20. If the number is greater than 20 or less than 12 it will return FALSE. Otherwise you are a teenager and return TRUE.

#### Refactored
```
var isTeenager = function(age){
  return (12 < age && age < 20);
};
```
Since we have strict rules defined for what makes an age a Teenager we can extract out the If statement and simply check if our condition is true or false.
To do this we simply RETURN the answer of the question ``` (12 < age && age < 20) ```.



