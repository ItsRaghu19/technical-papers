# JavaScript Array Methods, Mutability, and Error Handling

## 1. When to Use `forEach` vs. Array Utility Methods

JavaScript provides several array methods to work with collections of data. Some commonly used methods are `forEach()`, `map()`, `filter()`, and `reduce()`.

Although they can all iterate over an array, each method serves a different purpose.

### `forEach()`

- Used to execute a function for every element in an array.
- Does not return a new array.
- Best suited for performing actions such as printing values or updating external data.

```javascript
const characters = ["Jon", "Tyrion", "Daemon"];

characters.forEach((character) => {
  console.log(character);
});
```

### `map()`

- Used to transform every element in an array.
- Returns a new array containing the transformed elements.
- Does not modify the original array.

```javascript
const ages = [20, 30, 40];

const updatedAges = ages.map((age) => age + 5);

console.log(updatedAges);
// [25, 35, 45]
```

### `filter()`

- Used to select elements based on a condition.
- Returns a new array containing only the elements that satisfy the condition.
- Does not modify the original array.

```javascript
const ages = [18, 25, 16, 30];

const adults = ages.filter((age) => age >= 18);

console.log(adults);
// [18, 25, 30]
```

### `reduce()`

- Used to combine all array elements into a single value.
- Returns an accumulated result.
- Useful for calculating totals, counting values, and building objects.

```javascript
const gold = [100, 200, 300];

const totalGold = gold.reduce((total, amount) => {
  return total + amount;
}, 0);

console.log(totalGold);
// 600
```

### Comparison

| Method | Purpose | Return value |
|---|---|---|
| `forEach()` | Perform an action on each element | `undefined` |
| `map()` | Transform elements | New array |
| `filter()` | Select elements | New array |
| `reduce()` | Combine elements | Accumulated value |

**When should we use them?**

- Use `forEach()` when we only need to perform an action for each element.
- Use `map()` when we need to transform every element.
- Use `filter()` when we need to select specific elements.
- Use `reduce()` when we need to calculate or combine values.

Choosing the correct method makes code easier to read and maintain.

---

## 2. Mutable vs. Immutable Methods

In JavaScript, mutability describes whether an operation changes the original value or object.

### Mutable Methods

Mutable methods modify the original array instead of creating a new one.

Examples include:

- `push()`
- `pop()`
- `shift()`
- `unshift()`
- `splice()`
- `sort()`
- `reverse()`

Example:

```javascript
const characters = ["Jon", "Tyrion", "Daemon"];

characters.push("Ned");

console.log(characters);
// ["Jon", "Tyrion", "Daemon", "Ned"]
```

Here, `push()` modifies the original array by adding a new element.

### Immutable Methods

Immutable methods do not modify the original array. Instead, they return a new array or another result.

Examples include:

- `map()`
- `filter()`
- `slice()`
- `concat()`
- `toSorted()`
- `toReversed()`
- `toSpliced()`

Example:

```javascript
const characters = ["Jon", "Tyrion", "Daemon"];

const updatedCharacters = characters.concat("Ned");

console.log(updatedCharacters);
// ["Jon", "Tyrion", "Daemon", "Ned"]

console.log(characters);
// ["Jon", "Tyrion", "Daemon"]
```

The original array remains unchanged.

### Comparison

| Mutable methods | Immutable methods |
|---|---|
| Modify the original array | Preserve the original array |
| Change existing data | Return a new array or result |
| Examples: `push()`, `splice()` | Examples: `map()`, `filter()` |

**Why is immutability important?**

- Prevents unexpected changes to original data.
- Makes debugging easier.
- Helps maintain predictable application behavior.
- Makes state management easier in frameworks such as React.

**Important:** Some methods, such as `forEach()` and `reduce()`, do not modify the original array by themselves, but their callbacks can still modify external data or objects.

---

## 3. Error Handling Using `try...catch`

Errors can occur while executing JavaScript code. For example, we might access an undefined property, parse invalid JSON, or encounter an unexpected condition.

JavaScript provides `try...catch` to handle runtime errors without allowing the program to terminate unexpectedly.

### Syntax

```javascript
try {
  // Code that might produce an error
} catch (error) {
  // Code that handles the error
}
```

- `try`: Contains code that might throw an error.
- `catch`: Executes when an error is thrown inside the corresponding `try` block.

### Example

```javascript
try {
  const character = undefined;

  console.log(character.name);
} catch (error) {
  console.log("Something went wrong!");
}
```

Output:

```text
Something went wrong!
```

The error occurs because we are trying to access the `name` property of `undefined`.

Instead of stopping the program immediately, JavaScript transfers control to the `catch` block.

---

## 4. Throwing Errors

JavaScript allows developers to create and throw their own errors using the `throw` statement.

This is useful when a program encounters an invalid condition that should not be allowed to continue.

### Example

```javascript
function checkAge(age) {
  if (age < 18) {
    throw new Error("Age must be at least 18");
  }

  return "Access granted";
}

console.log(checkAge(25));
```

Output:

```text
Access granted
```

If we call the function with an age below 18:

```javascript
checkAge(15);
```

The function throws an error:

```text
Error: Age must be at least 18
```

The `throw` statement stops the current function's execution and passes the error to the nearest matching error handler.

---

## 5. Difference Between `throw new Error()` and `throw "Error message"`

JavaScript allows us to throw different types of values. However, throwing an `Error` object is considered the recommended practice.

### Using `throw new Error()`

```javascript
throw new Error("Character not found");
```

This creates an `Error` object containing:

- An error message.
- A stack trace.
- Information about the error.

### Using `throw` with a String

```javascript
throw "Character not found";
```

This throws a simple string instead of an Error object.

It does not automatically provide the standard Error object's stack trace and other useful error information.

### Comparison

| `throw new Error()` | `throw "message"` |
|---|---|
| Creates an Error object | Throws a string |
| Provides a stack trace | No standard Error stack trace |
| Contains an error message | Contains only the string |
| Recommended approach | Generally discouraged |

**Best Practice:**

Always prefer:

```javascript
throw new Error("Something went wrong");
```

Instead of:

```javascript
throw "Something went wrong";
```

Using Error objects makes debugging and error handling more consistent.

---

## 6. Reading Error Messages and Tracing Issues Using Stack Traces

Understanding error messages and stack traces is an important debugging skill for JavaScript developers.

When an error occurs, JavaScript provides information that helps identify where and why the problem happened.

### What is an Error Message?

An error message describes the problem that occurred during execution.

Example:

```javascript
const character = undefined;

console.log(character.name);
```

Possible error:

```text
TypeError: Cannot read properties of undefined (reading 'name')
```

This tells us that we are trying to access a property on an undefined value.

### What is a Stack Trace?

A stack trace shows the sequence of function calls that led to an error.

Example:

```javascript
function getCharacter() {
  return findCharacter();
}

function findCharacter() {
  return accessCharacter();
}

function accessCharacter() {
  const character = undefined;
  return character.name;
}

getCharacter();
```

The stack trace helps us identify:

- The error type.
- The error message.
- The file and line number where the error occurred.
- The sequence of function calls that led to the error.

**Example terminal output:**

```text
/home/user/stackTrace.js:12
  console.log(character.name);
                        ^

TypeError: Cannot read properties of undefined (reading 'name')
    at accessCharacter (/home/user/stackTrace.js:12:27)
    at findCharacter (/home/user/stackTrace.js:8:3)
    at getCharacter (/home/user/stackTrace.js:4:3)
    at Object.<anonymous> (/home/user/stackTrace.js:15:1)
    at Module._compile (...)
    at Object..js (...)
```



### How to Read a Stack Trace

When debugging an error:

1. Read the error type and message first.
2. Identify the file and line number.
3. Locate the line of code causing the error.
4. Follow the function calls in the stack trace.
5. Understand why the unexpected value occurred.
6. Fix the actual cause instead of only hiding the error.

### Daily Practice for Two Weeks

Reading stack traces requires regular practice. Developers should become comfortable identifying errors and tracing their causes.

The goal is to understand the error message, locate the source, and fix the issue independently.

---

## 7. Importance of the `catch` Block

The `catch` block is an important part of error handling because it allows developers to respond to errors instead of letting them go unhandled.

Without proper error handling, an error can interrupt the normal execution of a program.

### Example Without `catch`

```javascript
function getCharacter() {
  throw new Error("Character not found");
}

getCharacter();

console.log("Program completed");
```

The error is not handled, so the final statement is not executed in this normal synchronous flow.

### Example With `catch`

```javascript
function getCharacter() {
  throw new Error("Character not found");
}

try {
  getCharacter();
} catch (error) {
  console.log(error.message);
}

console.log("Program completed");
```

Output:

```text
Character not found
Program completed
```

The `catch` block handles the error, allowing the program to continue executing after the `try...catch` statement.

### Why is the `catch` Block Important?

- Handles unexpected runtime errors.
- Prevents unhandled errors from interrupting the application flow.
- Allows developers to display meaningful error messages.
- Helps with debugging and logging.
- Improves application reliability and user experience.

**Important:** A `catch` block should not simply hide errors. Developers should handle the error appropriately, log useful information, or pass it to another error handler when necessary.

---

## Conclusion

Array utility methods, mutability, and error handling are important concepts in JavaScript.

Understanding when to use `forEach()`, `map()`, `filter()`, and `reduce()` helps developers write cleaner and more efficient code.

Understanding mutable and immutable methods helps prevent unexpected data changes.

Similarly, `try...catch`, throwing Error objects, and reading stack traces help developers identify and handle runtime problems.

Regular debugging practice is essential for becoming comfortable with JavaScript errors and writing reliable applications.

## References

- [MDN – Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [MDN – Array.prototype.forEach()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
- [MDN – Array.prototype.map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [MDN – Array.prototype.filter()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [MDN – Array.prototype.reduce()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [MDN – try...catch](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch)
- [MDN – throw](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/throw)
- [MDN – Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)
