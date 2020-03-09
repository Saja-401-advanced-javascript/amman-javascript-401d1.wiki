#  Redux - Combined Reducers
### Combined Reducers
It is nothing more than pulling in more than one reducer from source and creating a keyed object from them.
Once done, any component can reach into the store and get either one, both, or all …

**Why???**
* Obey the Single Resp onsibility Principle
   *   Each reducer really should have only 1 part of state to manage
   *   Is this more work/boilerplate? Yes.
   *   Does it allow you decouple logic? Yes.

**Actions**
* Each reducer technically has it’s own actions and creators.
* However, they can cross over and both be dispatched