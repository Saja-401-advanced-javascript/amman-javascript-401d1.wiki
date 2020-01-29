## Express: Router Parameters
   In Express:

    * the parameters in routes can be read
    * run middleware on any route
    *  run middleware on every request

## Sub Documents in Mongoose
   Mongoose allows us to provide some level of rules and validation around our data models.
   With the addition of “Sub Documents”, Mongoose gives you the ability to take that a step further and use a schema to describe a deeper part of a data model. This can be useful when a document contains potentially a list of other documents. 
**Sub Documents** are great for supportive data such as comments on a blog post, but they’re not “populated” unless you do this manually. This can be difficult to manage, and does represent a downside to NoSQL modeling. 

## Joining Data/Documents in Mongo
There are definitely other scenarios where you’ll want data to be joined in real time.
- populate() is a method we can use in Mongoose to connect 2 collections
- Pre and Post hooks (middleware)

### Direct Population (References)
Create a reference column in the collection and then when you save, you need to push() into the reference field with the _id of the referenced document. This results in quicker find() but requires a lot more management on saves, updates, deletes.

