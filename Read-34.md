# Login and Auth 
### Authentication + Role Based Authorization
* Is this a valid user (are they logged in)?
* What is the user authorized to do?
  * Which parts of our application care about this?
  * How can we determine this?
    * What’s in the token?
    * Contact between the UI and the API
* How do we make this easy to use?
#### Proposal
* **<Auth />**
* Based on your permissions and login status, it either gives you access to a component or jsx or hides it.
* Must not use Redux
  * Why? We don’t want to force implementors into a specific state management system.