# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response

According to MDN, a function is a set of statements that perform a task. It takes an input and returns an output 

You can think of a function as an employee and you are it's boss. You give it a role, a job do and it will complete it.

```js
const multiply = (num1, num2) => {
    return num1 * num2
}
console.log(multiply(5, 10))
//returns 50
```

This function (specifically an `arrow funcion`) named multiply takes in two `parameters`, num1 and num2. In the `code block` it takes the two numbers given and `returns` the value of those two numbers multiplied. You `call` or `invoke` the function by writing out the function name plus the values of its parameters in parentheses if any.

An `arrow function` is the shorter and the recommended way to write a function. The syntax looks like this:
```js
const functionName = (parameters) => {

}
```

A `parameter` is a placeholder for whatever values that are passed through the function. They allow functions to take in an input and use them.

`Code blocks` are the code that go inbetween the curly braces of your function. They allow for multiple statements to be treated like one big unit. 

A `return statement` ends the execution of the function and "returns" or gives back the value of your code to the function caller.

`Calling` or `invoking` are interchangeable terms refering to the action of executing the code inside of your function. An example is this:
```js
const func = (name) => [
    return name
]
//You have a function that takes in a parameter called name and returns the value of that parameter

func(yourName)
//You are calling this function, telling it to run this code, using 'yourName' as the value for name.

//In this senario you wont see anything in the console because console.log() is not being used.
