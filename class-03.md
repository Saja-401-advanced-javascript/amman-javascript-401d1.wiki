## Javascript Runtime
V8 is the name of the runtime used in the Chrome web browser and in Node.js and here is how the JavaScript runtime works:

### Hoisting
When the Javascript runtime executes your code, it first reorganizes what you have written so that all variable and function definitions are at the top of their current function scope.

### The Call Stack
When an asynchronous function called “foo” is invoked, it is pushed onto the V8 call stack, Meanwhile, the external browser/Node.js API is still running. Once the external API has completed it’s task, it will pass any results into the callback and enqueue the callback on V8’s callback queue.
### The Event Loop
The event loop is in charge of dequeueing callbacks from the V8 callback queue and pushing them on to the call stack. It has one rule for doing this. It will only push a callback on to the call stack if it is empty.
### Javascript Callback Pattern
When you are working with asynchronous Node.js code, you can always assume how the callback is going to be formatted, making your life as a developer much easier!

### Javascript Promise Pattern (promises)
 a promise allows you to execute some code and “move on”, allowing for that code to take as long as it needs to run. 
### File System I/O
The fs module has the ability to Create, Read, Update, and Delete files using many different methods. Most methods on the fs module have synchronous and asynchronous implementations. Synchronous methods end in Sync, and asynchronous method’s lack the word Sync in their names.

### Buffer
Buffers are Node.js built-in constructors for working with binary data, also called raw data. Buffer is a global constructor in NodeJs.
### Asynchronous Testing
Testing frameworks like MochaJS, Jasmine, and Jest support testing asynchronous code by giving us a callback to invoke when our assertions are done. Tests have two seconds to call a done callback before a timeout error occurs. The testing frameworks will treat any value passed into the done callback as an error.

### Mock Testing
* Your tests should never pass or fail as a result of a failure or unavailability of an external system.

* So … you typically “mock” the remote resource and get yourself some fake data to test with.


