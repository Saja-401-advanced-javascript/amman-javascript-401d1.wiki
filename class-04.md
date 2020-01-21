# Data Modeling

### Javascript Data Modeling
Data modeling in Javascript is the process of taking a real world or conceptual idea and encoding it into Javascript’s built in data types. it is important to follow several practices to boost software readability and maintainability. Boolean values should be used when the data can have only two states. Numbers should be used when the data could support arithmetic operations. Strings should be used when the data is representing a natural language. Arrays should be used to bundle multiple pieces of like data. Objects should be used to bundle multiple pieces of different data.

### Modeling behaviors
* CRUD - Basic Data Operations
* CREATE - Add a record to a data store
* READ - Retrieve a record from a data store
* UPDATE - Update a record within a data store
* DELETE - Remove a record from a data store

#### Interfaces & Services – The “Repository” design pattern
“A modeling technique providing common access points in an API (i.e. the CRUD methods) that is agnostic to the storage medium and techniques.

#### Implementation
The specific means by which a data model interacts with a persistence layer 

#### Normalization and Validation
We’ve written a module that does this … many database systems have libraries that do these tasks for you, in very consistent and predictable ways. It’s an expected layer of code safety that data services should provide.