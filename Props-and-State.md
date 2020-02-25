## Forms and Inputs
- We must manage the state of **inputs** through our own stateful component and one way data binding. 
- The creation of a parent component, manages the **state** for all child components of the **form** and passes any necessary state down into it’s inputs through the use of _**props**_.
- Each **input** has an _**onChange**_ event that we can handle and use to update our **form-container’s state** each time the user interacts with an input.

### Props
In JSX, **props** are passed into a component with a syntax that looks like HTML attributes. These are the equivalent of function params.
**Props** is the name of the object passed into a component constructor and any **prop** added to a component in the JSX will be accessible as a property on props.
After **props** is passed into the constructors super function, they are available on the context by using **this.props**.
#### Props can be data or functions.

### One Way Data flow
**State** can only be passed from parent component to a child component through the use of **props**.
If a child wants to pass some data to a parent, the parent can pass a function to the child through **props** and the child may invoke that function and pass it data for the parent to manage.