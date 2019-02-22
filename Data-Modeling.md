### Difference of SQL vs NoSQL

* SQL are called relation databases and noSQL are called non-relational
* SQL databases are table based and NoSQL are document based, key-value pairs, graph databases or wide-column stores.
* SQL has a predefined schema and NoSQL have a dynamic schema for unstructured data
* SQL databases are vertically scalable and NoSQL are horizontally scalable
* SQL uses the SQL language and noSQL uses UNSTRCUTURED QUERY LANGUAGE that focuses on a collection of documents
* SQL database examples: MySql, Oracle, Sqlite, Postgres and MS-SQL. NoSQL database examples: MongoDB, BigTable, Redis, RavenDb, Cassandra, Hbase, Neo4j and CouchDb
* SQL databases are good for complex database queries where NoSQL is not as good
* SQL databases are not best fit for hierarchical data storage. NoSQL are good for key value pairs similar to JSON data
* SQL is vertically scalable an use one server that you have to add to for increased  traffic. NoSQL are horizontally scalable and you can easily add on a few more servers to help with increased traffic.
* SQL is better for heavy transactional based data
* There is more support from vendors for SQL and NoSQL is more community supported
* For properties: SQL databases emphasizes on ACID properties ( Atomicity, Consistency, Isolation and Durability) whereas the NoSQL database follows the Brewers CAP theorem ( Consistency, Availability and Partition tolerance )

### NoSQL DATA MODELING TECHNIQUES
NoSQL system families: Key-Value stores, BigTable-style databases, Document databases, Full Text Search Engines, and Graph databases.
Denormalization - copying of the same data into multiple documents or tables in order to simplify/optimize query processing or to fit the user’s data into a particular data model.
Application Side Joins - emulating a relational database by implementing joins in our application

Important parts of SQL
Strong Schema
Relational data
Structured Query Language has commands to help search through all the data (which is normalized)

Important parts of NoSQL
MongoDB (stems from humougous)
Databases have collections instead of columns
IN the collections are documents which are the rows of your data.
They do not use a schema
You can have any structure/very flexible
No concrete relations


Which one to use depends on what you are building...
In large applications you are using both
To make big changes or if things change frequently SQL may be better because then you only have to change in one place
For large amounts of data or complex queries NoSQL may be better to look in one collection.




