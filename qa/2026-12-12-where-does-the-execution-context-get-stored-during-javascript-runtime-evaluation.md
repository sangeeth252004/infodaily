---
question: "Where does the execution context get stored during JavaScript runtime evaluation?"
answer: "During JavaScript runtime evaluation, execution contexts are stored in a data structure known as the execution context stack, or the call stack. This stack manages the order of execution, pushing new contexts on when functions are invoked and popping them off as they complete."
date: "2026-12-12T16:49:36.895Z"
slug: "where-does-the-execution-context-get-stored-during-javascript-runtime-evaluation"
keywords: "JavaScript, execution context, call stack, runtime evaluation, single-threaded, recursion, memory management"
---

### The Call Stack Mechanics
JavaScript is a single-threaded language, meaning it can only do one thing at a time. To keep track of where the program is in its execution, the engine uses the call stack. When the global script starts running, a global execution context is created and pushed to the bottom of the stack.

### Function Invocation
Whenever a function is called, the JavaScript engine creates a new function execution context for it. This context is placed on top of the call stack, and the engine pauses the underlying context to focus on the top one. 

```javascript
function second() {
    console.log("Inside second");
}

function first() {
    second();
    console.log("Inside first");
}

first();
```
In the example above, the global context is pushed first, followed by the context for `first()`, and finally the context for `second()`. Once `second()` finishes, its context is removed from the stack, and execution returns to `first()`.

### Limitations and Edge Cases
While the stack model is efficient, it has strict boundaries. The primary limitation is stack overflow, which occurs when too many execution contexts are added without being popped—most commonly caused by infinite recursion. Additionally, asynchronous operations like `setTimeout` or Promises do not live directly on the call stack; instead, they are managed via callback queues and the event loop before their callbacks generate new execution contexts on the stack.