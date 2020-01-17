# Use Your Computer Like A Developer
Writing code is difficult enough, don’t allow your problem to be finding code on the file system. You should come up with a system for naming files, you can come up with these rules for naming and organizing your files:
* Use lowercase for all code file names.
* Use kabob-case (“-“ separated words) for all code filenames with multiple “words”.
* If you are forcing a file to be first or last in a listing or are calling out importance, it is standard to capitalize the 
   entire filename.

# What is NodeJS
NodeJS is an open source framework for writing Javascript on your operating system. Node was developed to enable developers to easily write code with asynchronous input and output (I/O). NodeJS uses an event loop driven and non-blocking architecture - this enables NodeJS to have very low overhead when it is not running.

# What is package.json
The package.json file is used to describe and configure a NodeJS package. The only two fields that are required by a package.json are name and version but we often use npm init or npm init -y to automate the creation of this file.

# Semantic Versioning
 Semantic versioning describes how to manage version changes to a software product. You should change a **MAJOR** version when you make incompatible API changes, a **MINOR** version when you add functionality in a backwards-compatible manner, or a **PATCH** version when you make backwards-compatible bug fixes.

# CommonJS modules
 These modules enables developers with the ability to organize their code into small files that define specific functionality.

# Test Driven Development **TDD**
 (TDD) is a methodology for writing code. It expects developers to create small and testable features.

 TDD is broken down into three steps:
* ### RED 
 Make a plan for the code that needs to be written. Write tests that will run your code and check for expected behaviors. At this point, if you run your tests, they should fail (red).

* ### GREEN 
Write code to pass the specifications of your tests, without making it perfect. If you succeed, when you run your tests, they should pass (green).

* ### REFACTOR
Refactor your code for speed, memory optimization, and most importantly readability. Your tests should still pass after this step.

# Continuous Integration **CI**
 (CI) is the process of regularly merging individually developed features of code into a shared repository as frequently as they are made. 

# Continuous Delivery **CD**
 (CD) is the process of deploying software in short cycles by ensuring that software can be deployed at any time.

# Github Actions
Github Actions is a hosted and distributed continuous integration service (CI) that is most often used to build and test software projects hosted on GitHub.

