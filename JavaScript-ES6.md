# JavaScript ES6

## Variable 

* `let` and `const`
  * Has block scope. Cannot be accessible from outside code block 
```
let name = "Mac"
if(name === "Mac") {
    let greeting = "Hello"
}
console.log(greeting) // ReferenceError: greeting is not defined
```

## Function
* Can have default variable
```
function hello(msg = "Hello") {
    return msg;
}
console.log(hello()) // Print out "Hello"
```