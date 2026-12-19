
# DEC 16 AMAS Questions and Answers

## 1. What is the difference between Children and Child Nodes in DOM?

**Answer:**
- `children` returns only HTML elements inside a parent element.
- `childNodes` returns all nodes, including elements, text nodes, and comments.

## 2. What is the difference between querySelector() and querySelectorAll()?

**Answer:**
- `querySelector()` returns the first matching element.
- `querySelectorAll()` returns all matching elements as a static NodeList.

## 3. What is the difference between throw("error") and throw new Error()?

**Answer:**
- `throw("error")` throws a string as an exception.
- `throw new Error("error")` throws an Error object containing an error message and stack trace.
- Using `throw new Error()` is recommended for better debugging.

## 4. How can we find the length of an array in JavaScript?

**Answer:**

We can use the `length` property to find the total number of elements in an array.

## 5. How would you trace an error using a stack trace?

**Answer:**

A stack trace helps identify where an error occurred and which functions were called before the error.

Steps:
1. Read the error message.
2. Check the file name and line number.
3. Identify the function where the error occurred.
4. Follow the sequence of function calls.
5. Find and fix the root cause.

## 6. Does splice() change the original array?

**Answer:**

Yes, the `splice()` method modifies the original array. It can be used to add, remove, or replace elements in an array.

## 7. How can we add a click event to a button?

**Answer:**

We can add a click event to a button using the `addEventListener()` method. It executes a specified function whenever the user clicks the button.

## 8. Why is Error Handling necessary?

**Answer:**

Error handling is necessary to manage unexpected errors and prevent applications from crashing.

**Importance:**
- Prevents unexpected application crashes.
- Helps identify and debug errors.
- Improves application reliability.
- Provides meaningful error messages.
- Improves user experience.

## 9. Which library is used for HTTP requests in Python?

**Answer:**

The `Requests` library is commonly used to send HTTP requests in Python.

It supports methods such as GET, POST, PUT, PATCH, and DELETE.

## 10. What is the difference between PUT and PATCH methods?

**Answer:**

Both PUT and PATCH are HTTP methods used to update resources on a server.

- **PUT:** Usually replaces the entire resource with the updated representation.
- **PATCH:** Updates only specific parts of a resource.

PUT is generally used for full updates, whereas PATCH is used for partial updates.

## 11. What are Closures in JavaScript?

**Answer:**

A closure is a feature in JavaScript where an inner function remembers and has access to variables from its outer function, even after the outer function has finished executing.

**Uses of Closures:**
- Data privacy.
- Maintaining state.
- Function factories.
- Callbacks and event handlers.

## 12. Which data structure does the DOM use to store elements?

**Answer:**

The DOM uses a **Tree Data Structure**, commonly known as the DOM Tree, to represent HTML documents.

Each HTML element is represented as a node.

Important terms:
- **Parent Node:** A node that contains other nodes.
- **Child Node:** A node inside another node.
- **Sibling Nodes:** Nodes that share the same parent.
- **Root Node:** The top-level node of the tree.

## 13. What are Template Literals in JavaScript?

**Answer:**

Template literals are a way of creating strings in JavaScript using backticks.

They allow us to:
- Insert variables using `${}`.
- Write multiline strings.
- Embed expressions inside strings.

## 14. What is Hover in CSS?

**Answer:**

The `:hover` pseudo-class in CSS is used to apply styles to an element when the user moves the mouse pointer over it.

It is commonly used for buttons, links, menus, and other interactive elements.

## 15. What are the different methods to include CSS styling?

**Answer:**

There are three main ways to include CSS in HTML.

**1. Inline CSS**
- CSS is written directly inside an HTML element using the `style` attribute.
- It applies styling to a specific element.

**2. Internal CSS**
- CSS is written inside the `<style>` tag in an HTML document.
- It is generally used to style a single webpage.

**3. External CSS**
- CSS is written in a separate `.css` file.
- It is connected to HTML using the `<link>` tag.
- It allows the same stylesheet to be reused across multiple webpages.

---
