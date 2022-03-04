# Front-end

## Scope
_Scope means that some parts of code could be out of sight when the code is being run. Scope is mostly defined by these { } brackets. For example, when a variable is defined or changed within a function this will only be seen **inside** the function. Here follows an example code._

```
let number = 12;

function calcNumber() {
    number = 14;
    console.log(number);
}

calcNumber();
console.log(number);
```

The result of this would be one console.log showing 12 while the other shows 14. This is because the console.log outside of the function does not see the changed variable inside the function. 

## Objects
__

## Hoisting

## Events

## Web API's
### Browser API's
### Third party API's 