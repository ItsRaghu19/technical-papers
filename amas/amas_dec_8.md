# DEC 8 AMAS Questions and Answers

## 1. What is `Object.freeze()` in JavaScript?

`Object.freeze()` prevents changes to an object. You cannot add, remove,
or modify its properties. It is a shallow freeze, so nested objects can
still be changed.

``` javascript
const user = { name: "Rajesh" };
Object.freeze(user);

user.name = "Sam"; // No change in non-strict mode
console.log(user.name); // "Rajesh"
```

## 2. Difference between `find()` and `filter()`?

-   `find()` returns the **first element** that matches the condition.
-   `filter()` returns **all elements** that match the condition in a
    new array.
-   If no element matches, `find()` returns `undefined`, while
    `filter()` returns an empty array.

``` javascript
const numbers = [1, 2, 3, 4, 5];

numbers.find(n => n > 2);   // 3
numbers.filter(n => n > 2); // [3, 4, 5]
```

## 3. Are strings mutable or immutable in JavaScript?

Strings in JavaScript are **immutable**. Once a string is created, its
characters cannot be changed directly. String methods return a new
string instead of modifying the original.

``` javascript
let text = "hello";
text[0] = "H";

console.log(text); // "hello"
```

## 4. What is the use of GitHub?

GitHub is a platform for hosting and managing Git repositories. It helps
developers store code, track changes, collaborate with others, review
code, and manage projects.

## 5. What are pseudo-classes and pseudo-elements in CSS?

-   **Pseudo-class:** Selects an element based on its state or position.
    It uses a single colon (`:`).
-   **Pseudo-element:** Styles a specific part of an element. It
    generally uses a double colon (`::`).

``` css
button:hover {
  background: blue;
}

p::first-letter {
  font-size: 24px;
}
```

Examples: `:hover`, `:focus`, `:first-child`; `::before`, `::after`,
`::first-letter`.

## 6. Difference between `??` and `||` operators?

-   `||` returns the right-hand value when the left-hand value is
    **falsy**, such as `0`, `false`, `""`, `null`, or `undefined`.
-   `??` returns the right-hand value only when the left-hand value is
    `null` or `undefined`.

``` javascript
console.log(0 || 10); // 10
console.log(0 ?? 10); // 0
```

## 7. Difference between `find()` and `findIndex()`?

-   `find()` returns the first element that matches the condition.
-   `findIndex()` returns the index of the first matching element.
-   If no element matches, `find()` returns `undefined`, while
    `findIndex()` returns `-1`.

``` javascript
const numbers = [10, 20, 30];

numbers.find(n => n > 15);      // 20
numbers.findIndex(n => n > 15); // 1
```

## 8. What is the use of the `reduce()` function?

`reduce()` processes array elements one by one and combines them into a
single result, such as a sum, object, or string.

``` javascript
const numbers = [1, 2, 3, 4];

const total = numbers.reduce((acc, current) => {
  return acc + current;
}, 0);

console.log(total); // 10
```

## 9. Which method is used to sort an object by values in JavaScript?

There is no direct method to sort an object by its values. Use
`Object.entries()` to convert it into an array, `sort()` to sort the
entries, and `Object.fromEntries()` to convert it back into an object.

``` javascript
const marks = { Ravi: 80, Aman: 95, John: 70 };

const sorted = Object.fromEntries(
  Object.entries(marks).sort((a, b) => a[1] - b[1])
);

console.log(sorted);
// { John: 70, Ravi: 80, Aman: 95 }
```

This example sorts in ascending order. Use `b[1] - a[1]` for descending
order.

## 10. What is the call stack in JavaScript?

The call stack is a mechanism JavaScript uses to keep track of function
calls. It follows the **Last In, First Out (LIFO)** principle. When a
function is called, it is added to the stack; when it finishes, it is
removed.

``` javascript
function first() {
  second();
}

function second() {
  console.log("Hello");
}

first();
```

Here, `first()` calls `second()`, so `second()` runs and finishes before
`first()` finishes.

## 11. Difference between arrow functions and normal functions?

-   **Syntax:** Arrow functions use `=>`; normal functions use the
    `function` keyword.
-   **`this`:** Arrow functions inherit `this` from their surrounding
    scope; normal functions get `this` based on how they are called.
-   **Other differences:** Arrow functions cannot be used as
    constructors and do not have their own `arguments` object. Normal
    functions can be constructors when used with `new`.

``` javascript
function add(a, b) {
  return a + b;
}

const sum = (a, b) => a + b;
```

## 12. What happens if we do not provide an initial value to `reduce()`?

If no initial value is provided, `reduce()` uses the first array element
as the initial accumulator value and starts processing from the second
element. If the array is empty, it throws a `TypeError`.

``` javascript
const numbers = [1, 2, 3];

const total = numbers.reduce((acc, current) => acc + current);

console.log(total); // 6
```

## 13. What are the two parameters used in the `reduce()` method?

The two main callback parameters are:

1.  **Accumulator (`acc`):** Stores the result accumulated so far.
2.  **Current value (`currentValue`):** The current array element being
    processed.

``` javascript
const numbers = [1, 2, 3];

const total = numbers.reduce((acc, currentValue) => {
  return acc + currentValue;
}, 0);
```

The `reduce()` callback can also receive the current index and the
original array as its third and fourth parameters.

## 14. Explain synchronous and single-threaded execution in JavaScript.

-   **Synchronous:** Code runs one operation at a time, in order. Each
    operation normally finishes before the next one starts.
-   **Single-threaded:** JavaScript executes its main call stack on one
    thread, so only one piece of JavaScript runs on that stack at a
    time.

JavaScript also handles asynchronous tasks using the runtime
environment, callbacks, and the event loop. This allows tasks such as
timers and network requests to be handled without blocking the main
thread while they are waiting.

``` javascript
console.log("First");

setTimeout(() => {
  console.log("Third");
}, 0);

console.log("Second");

// Output:
// First
// Second
// Third
```
