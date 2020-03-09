## Thunking for Data…
Using Redux actions to connect to remote APIs via Thunk Middleware
We will need our actions to do some asynchronous action before we dispatch it to the reducer. 
In this case, we want to set it up like this, where the action you dispatch from your React App returns a function, not an actual action object, which is what Redux **expects** and **requires**.

So, we will implement special redux middleware, called **“thunk”**, which inspects every dispatched action and then either lets it go through (in the case of a normal action that returns an object) or it processes the function and then dispatches what that function returns.

In Redux, middleware is implemented as a curried function that ultimately evaluates the action and determines whether it’s a function or not. If so, it gets invoked with the store’s `dispatch()` and `getState()` methods. Otherwise (a normal action creator), it simply runs your action.

At its base level, this is all we really need. However, we’re going to be using the `redux-thunk` npm module in our production applications, as it provides more stability and error checking for us.