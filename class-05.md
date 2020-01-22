#  Data Modeling With NoSQL Data Modeling

## What is NoSQL?
A “NoSQL” database is based on document storage. a Document database puts all of that information into One Record that you can retrieve very quickly, having all of the data you want at your disposal.
Typically, Document data is keyed by an ID, so it acts like an Object, letting you find records in O(1) time. They are pure JSON, storing and retrieving any data that you put into your JSON objects. This makes them Flexible, but unstructured, hence the name.

## NoSQL Data Modeling
work backwards! consider the data you NEED, not the data that’s available.

## ORMs (Mongoose)
Mongoose is a Node library that makes it easy for developers to not only interface with a Mongo database, but reliably structure the data (without losing flexibility). Mongoose provides 2 essential things to make this easy for you:

* Schema - the rules to structure your data
* CRUD methods (on steroids) to work easier with the data