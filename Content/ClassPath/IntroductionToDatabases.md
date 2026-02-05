
# Introduction to Databases

## Background Information

Databases are everywhere. Everyday you interact with databases whether you realize it our not. It can be through a website you visit or a contact list on your mobile phone or the checkout at the grocery store. The majority of the world's data resides in databases. 

Carnival has data that helps them keep track of their business operations such as data on dealerships, employees, vehicle inventory, customers & sales transactions.

Carnival did their research into the various types of database management systems to ensure they were choosing the best option. Below is a little of their research. Carnival decided a relational database management system was the best option for their company. 

<br>

### Two main ways to go with databases
Today databases are considered either relational (SQL) or non-relational (NoSQL) type. The fundamental differences between these two types of databases comes down to how the data gets stored, how the data is retrieved.

<br>

### Non-Relational Databases (NoSql)
Non-relational databases, otherwise known as NoSql (non SQL) databases are non-tabular and store their data differently than relational tables. Data can be organized in one of the four main ways, key-value store, document store, column-oriented store and graph database. Each type solves a problem that relational databases can't solve. Let's look a little deeper.


### Key-value type

Typically key-value databases are known as key-value cache databases that are stored in memory. Using memory allows data to be accessed more quickly than using a call to a SQL databases. It also has the simplest data structure and is highly scalable. Some key-value store engines that exist are [Redis](https://redis.io/) and [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
<br/><br/>
<img src="../images/key-value.png" width="400">


### Document store type

This diagram displays a JSON document. However other document types could be used such as XML or YAML. These databases allow for dynamic data structures (schemaless) and the ability to process large datasets. Some document database engines are [MongoDB](https://www.mongodb.com/) and [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html).
<br/><br/>
<img src="../images/document_store.png" width="600">


### Wide-Column Stores type

This diagram compares a traditional relational database on the left to two column-oriented databases on the right. Wide-column databases are good when you have large datasets on distributed systems. They can reduce the amount of time it takes to search for the data that you need. Some column-oriented database engines are [Apache Cassandra](https://cassandra.apache.org/doc/latest/), [Apache HBase](https://hbase.apache.org/book.html#arch.overview), & [BigTable](https://cloud.google.com/bigtable/docs/overview). 
What is a wide-column store good for? Log data, IoT (Internet of Things) sensor data, Time-series data, such as temperature monitoring or financial trading data.Attribute-based data, such as user preferences or equipment features, Real-time analytics. 
<br><br>
<img src="../images/column_database.png" width="600">
##
### Graph Type

Graph databases store data in a relationship map. It's built for storing billions of relationships, much like a network. It's structure allows for querying that is more similiar to the way people think. Commonly used for social networking, recommendation engines, life sciences, knowledge graphs, network/IT operations and fraud detections. Some graph database engines are [ArangoDB](https://www.arangodb.com/arangodb-training-center/graphs/), [Neo4j](https://neo4j.com/developer/get-started/), [Amazon Neptune](https://aws.amazon.com/nosql/graph/) and [Dgraph](https://dgraph.io/docs/).  
<br><br>

<img src="../images/graph.png" width="480">
<br><br>

### Relational Databases (SQL)

Relational databases are the time-tested standard for storing data. You'll most likely be more familiar with the table, column, and row structure that reflect relational databases (Reminicent to Excel in some ways). Relational databases are built with a predefined schema before you can add the data to the database. For example, you define a customer table with columns for first name, last name and email, once this is complete then you can think about interacting with the database data.

To be able to communicate with a relational database a working knowledge of SQL (Structured Query Language) is required. SQL is a programming language which is used by humans and machines for interacting with databases and will be the focus of this course.

#### Below is a SQL statement that allows us to retrieve all the orders by a specific customer.
```
select * from orders where customer_id = 1;
```
<br>

### Relational type
<img src="../images/aggregate-split.png">
<img src="../images/sql-table.jpg">

<br>
<br>

Relational database engines you might have heard of include [MySQL](https://dev.mysql.com/doc/refman/8.0/en/), [PostgreSQL](https://www.postgresql.org/docs/12/index.html), [SQLite](https://www.sqlite.org/docs.html), [Microsoft SQL Server](https://docs.microsoft.com/en-us/sql/sql-server/?view=sql-server-ver15), [Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html), and [Oracle](https://docs.oracle.com/en/database/oracle/oracle-database/index.html).

## When to choose a Relational Database

- The data is very structured
- The data fits well into tables with predefined schemas
- The application requires managing complex relationships between different data entities
- There is a need for strong consistency and transactional guarantees
    - ACID Compliance: Atomicity, Consistency, Isolation, Durability
- There is a need for complex querying capabilities
- The application involves heavy reporting, data analysis, or ad-hoc querying
- Maintaining data integrity is critical
- The application involves frequent transactions that need to be reliably processed
- Infrequent changes to the schema are anticipated
- The data volume is moderate to high
- The application has strict security and compliance requirements, such as HIPAA, GDPR, or PCI-DSS.
    - SQL databases offer mature access control, auditing, and encryption features.
- The application needs to integrate with other systems or tools that are built around SQL databases
- The project scope and requirements are well-defined and unlikely to change rapidly

## When to choose a NoSQL Database

- The data is unstructured or loosely structured
- The data schema frequently changes
- Lots and lots of data (high volumne)
- The application needs to be fast
- Querying the data needs to be flexible
- The data is distributed
- The application needs high availability
- It's OK if the application doesn't reflect changes instantly
- The application is storing documents (JSON, XML, etc.)
- The application is managing complex, interconnected data with lots of many-to-many relactionships
- The application needs a simple key/value pair for it's data
- There's a need for Rapid development and prototyping
- The data has a hierarchical model (tree structure)

## Practice

1. What are some differences between the different database types?
1. What are some similarities between the different database types?
2. Read the below schenarios.  For each, which type of database would you reccomend?  Why?
    - You are designing a customer relationship management (CRM) system for a large enterprise. The system needs to handle complex queries, enforce strict data integrity, and manage relationships between customers, orders, and products. The company also requires the ability to generate detailed reports and analytics on customer behavior and sales data.
   - You are developing a social media platform that will store user posts, comments, likes, and connections. The platform is expected to scale to millions of users, and it needs to be highly available and able to handle high volumes of data with low latency. The data is semi-structured, with each user having a different number of posts, comments, and connections.
   - You are building a financial trading application that processes transactions in real-time. The system must guarantee transactional integrity, ensuring that all trades are accurately recorded and consistent across the database. Any errors must be easily traceable and correctable. The data model is highly structured and unlikely to change frequently.
   - A healthcare organization needs to store patient records, including personal information, medical history, and treatment plans. The data must be highly secure, consistent, and compliant with regulatory standards like HIPAA. The system will also need to support complex queries for reporting and analysis.

