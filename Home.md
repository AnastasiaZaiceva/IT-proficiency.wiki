# Databases

**Database** –– structured set of data saving, searching, and analyzing.

**Database management system (DBMS)** –– computerized data managing system (e.g., *MySQL*, *PostgreSQL*).

![Database types](https://github.com/AnastasiaZaiceva/IT-proficiency/blob/master/Media/Database%20types.png)

## Relational database
Here, information is stored in tables, which consist of columns and rows. Data points are related to one another in such databases. 

> ✔️ **Example:** You can analyze a database on your local pizza restaurants to find out restautants which offer Margarita and provide free delivery. 

The complete request path is the following: *User* (me) —> *Client* (a search bar for a request to put in; e.g., Google search bar) —> *Query* —> *DBMS* —> *DB* —> *Table*.

**Basic concepts of relational database**:
1. *Relation* — table itself; cotsists of columns and rows. 
2. *Attribute* — column containing one certain parameter. 
3. *Domain* — permitted range of values for an attribute (e.g., "Name" can only contain letters with no numbers). 
4. *Tuple* / row — single row in a database that contains a single record for an entity. 
5. *Value* — content that fills a space at the intersection of columns and rows.  
6. *Key* — unique identification for all rows in a table (e.g., "ID" column).
   - *Primary key* — uniquely identifies the rows of data in a table (e.g., "CustomerID" column). Can be the only one in the table and can't be NULL.
   - *Candidate key* — another unique value which can potentially be an identificator (e.g., the *Phone* attirbute if it's required). 
   - *Foreign key* — column/multiple columns which refer to the primary key of another table (e.g., in the *A* table, the *CustomerID* column is its primary key, whereas in the *B* table the key is *ShopID*. There is the "CustomerID" column in the second table referring to the *A* table).    

Below the basic concepts of relational DB are shown
![Main components](https://github.com/AnastasiaZaiceva/IT-proficiency/blob/master/Media/Table%20structure%20example.png)

```
 SQL (Structured Query Language) — query language that is used to get the required inmormation from a database.
```

SQL statements/commands are like instructions to a table. It is used to interact with the database with some operations. It is also used to perform specific tasks, functions, and queries of data. SQL can perform various tasks like creating a table, adding data to tables, dropping the table, modifying the table, set permission for users.

**The statements are mainly categorized into five categories:** 
![Main SQL types](https://github.com/AnastasiaZaiceva/IT-proficiency/blob/master/Media/Main%20SQL%20types.png)
 
1. **DDL** (Data Definition Language) — works with whole tables and are used to modify or alter the structure of the database. 
   - `CREATE` — to create a table. 
   - `ALTER` — to change a table. 
   - `DROP` — to delete a table. 
2. **DML** (Data Manipulation Language) — works with tables content (performs operations like storing data in database tables, modifying and deleting existing rows, retrieving data, or updating data). *For example*, to delete a quit employee information. 
   - `SELECT` — to select data matching a condition. 
   - `INSERT` — to add new data. 
   - `UPDATE` — to update existing data.
   - `DELETE` — to delete data. 
3. **DCL** (Data Control Language) — controls user access to data (giving and withdrawing database access from the user). *For example*, share the access to the database with a newly-hired employee; revoke access to the database for an employee moved to another department. 
   - `GRANT` — to provide access to a database. 
   - `REVOKE` — to revoke already granted access to a database. 
   - `DENY` — to deny access to a database. *Has a higher priority than `GRANT`
4. **TCL** (Transaction Control Language) — used to control the execution of a transaction. 
> *Transaction* — sequence of multiple operations performed one by one. 

Transactions group a set of tasks into a single execution unit. Each transaction begins with a specific task and ends when all the tasks in the group successfully complete. If any of the tasks fail, the transaction fails. Therefore, a transaction has only two results: success or failure. If an error occurs at any stage, a transaction is rolled back and all thr previously completed orderations are cancelled.  

> ✔️ **Example:** online payment. Bank asks you to enter your name and the amount of money —> to confirm the operation —> to enter 3DS code. You can cancel the transaction at any stage, and transaction will be rolled back. 

Command examples:
  - `BEGIN TRANSACTION` — to open a transaction.
  - `COMMIT TRANSACTION` — to save all the transactions in the DB (go to the next operation).
  - `ROLLBACK TRANSACTION` — to rollback a transaction in case of any error occurs. 
  - `SAVE TRANSACTION` — intermediate savepoint within a ransaction to which a current transaction can be rolled back. 
  - `SAVEPOINT` — used to temporarily save a transaction so that you can rollback to that point whenever necessary 

See more about SQL operators and statements [in this article](https://github.com/AnastasiaZaiceva/IT-proficiency/wiki/Page-2#sql-%D0%BE%D0%BF%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80%D1%8B-%D0%B8-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D1%8B-statements).

🔒 **Safety and reliability**

SQL Database ensures operating safety and reliability itself. If something bad happens, you can always rollback to a particular point and restore the data without any data loss (in this case, opreation speed will be low).  

👍 **Usage**

SQL Database is used when safety and reliability are prioritized over high-speed performance. For example: 
 - patient records 
 - tracking goods route leaving the warehouse
 - school grades

**The most common DBMS**
| **Name** | **Description** |
|--------------|--------------|
|PostgreSQL| Object-relational database system. Each object here can have its own characteristics and cooperate with other objects —> ability to process more complex sturctures and permorm more complicated procedures. |
| MySQL | Works with websites and web applications (websites having the sign up option, CRM, planners, chats, forums, etc.). Considered to be one of the most secure and high-speed solution on the market today. |
| SQLite | Lite DBMS option. Can't share access rights, **but** fast and powerful SQL-compatible. Good for transactions processing on low- and average traffic websites, single-user apps and games. The database consists of 1 file —> easy to send to another location. |
| Oracle | Used by enterprise-sized companies (banks, mobile service providers). Cross-platform system (for iOS, Windows, Linux). |
| Google Cloud Spanner | Initially developed by Google for its own services, but became open to public afterwards. Combines advantages of both relational and non-relational types. |  

## Non-relational databases

**NoSQL** — common name for non-relational databases. 

> ❗ **Important:** Non-relational DBs don't support SQL queries. Every NoSQL DB has its own ways of data processing; there is no common way to do it for all NoSQL DBs.

There may not be tables in NoSQL DBs, instead — their own data structures, each of them is suitable for a certain purpose (universal data sturcture doesn't exist).

**The most common data structures**:
1. *Key — value*. Each record has the field name and its value. 

✔️ **Example**
```
name: 'Kate'city: 'Moscow'date: '02/18/2023'
``` 

This structure is used for dictionaries and autocorrect tools (If you find the **А** word, replace it with the **В** word).

2. *Columns*. Here (same as with SQL), they work with tables. The difference is that in SQL processing is performed by rows, and in this sturcture — by columns. (**Example**: if you insert the list of top 250 films with their names, directors, years and raitings, you can get all their names with 1 query, requesting the database only once. Whereas, in case of SQL db, you need to run 250 queries — one for every row).
![Column database example](https://github.com/AnastasiaZaiceva/IT-proficiency/blob/master/Media/Column%20database%20example.png)

3. *Grapth/Three*. 
 - Tree — collection of objects represented in the "parent — children" system (a tree can have multiple children nodes, but one and only parent node). This model is used for collecting searching algorithms (computer files are arranges in this way). Grapth's special case.
 - Grapth — non-linear data structure (one node can be connected to another in any possible way).  
![NoSQL database examples](https://github.com/AnastasiaZaiceva/IT-proficiency/blob/master/Media/NoSQL%20database%20examples.png)  

4. *Files*. Collecting data in a less restricted than SQL way (doesn't depend on particular attributes; you can add any attributes to a document regardless the other document). 

✔️ **Example**

```
name: John
age: 35
city: London
job: waiter

<name>Lily</name> 
lives in <city>Barcelona</city> 
and works as <job>salesperson</job>

Rodion.City = Volnus
Rodion.Hobby = dance
```

Each of these records — 3 standalone docs on John, Lily, and Rodion. If needed, a db can analyze the data inside each doc. If we request "hobby", the db will analyze all the docs and find the data on hobbies there. As the required info exists in the 3rd doc only, this doc will be the result. 

🔒 **Safety and reliability**

NoSQL DBs provide high-speed data operation, but it's a dedicated person who's in charge of the data safety and reliablity (they have to monitor the conflicts resolving and reliablity). 

👍 **Usage**

NoSQL DBs are used when speed, scalability, and high power are top priorities.

## **Data types** 

Here, data types relevant for the PostrgeSQL DBMSВ are described. 

**Numeric data types**

| **Name** | **Description** |
| :---         | :---         |
| *serial* | autoincrementing integers from 1 to 2147483647. Used for id numeration |
| *smallserial* | autoincrementing integers from 1 to 32676. Used for small integers |
| *bigserial* | autoincrementing integers from 1 to 9223372036854775807. Used for large integers |
| *smallint* | small-range integers from -32768 to 32767 |
| *integer* | typical choice for integer from -2147483648 to 2147483647 |
| *bigint* | large-range integer from -9223372036854775808 to 9223372036854775807 |
| *numeric*| integers of user-specified precision up to 31072 digits befor the decimal point and up to 16383 difits after the decimal point. It is especially recommended for storing monetary amounts and other quantities where exactness is required. Consists of the 2 parameters — precision and scale: numeric(precision, scale). precision — number of digits to both sides of the decimal point; scale — count of decimal digits in the fractional part (must be withing a range from 0 to the precision value. Default: 0). **Example**, the number 23.5141 has a *precision* of 6, and a *scale* of 4 |
| *decimal*| integers of user-specified precision up to 131072 digits before the decimal point and up to 16383 digits after the decimal point. знаков в дробной части. Same as *numeric* |
| *real* | variable precision digitsin the range from 1E-37 to 1E+37 |
| *double precision* | variable precision digitsin the range from 1E-307 to 1E+308 |

**Monetary data types**

| **Name** | **Description** |
| :---         | :---         |
| *money* | currency amount from -92233720368547758.08 to 92233720368547758.07 |

**Character types**

| **Name** | **Description** |
| :---         | :---         |
| *character(n)* | fixed-length; can store strings up to n characters (not bytes) in length |
| *character varying(n)* | variable-length with limit; can store strings up to n characters (not bytes) in length |
| *text* | text of variable unlimited length |

**Date/Time types**

| **Name** | **Description** |
| :---         | :---         |
| *timestamp* | both date and time (no time zone) from 4713 BC up to 294276 AD with 1 microsec resolution |
| *timestamp with time zone* | timestamp + timezone |
| *date*| date (no time of day) from 4713 BC up to 5874897 AD with 1 day resolution |
| *time* | time of day (no date) from 00:00:00 up to 24:00:00 with 1 microsec resolution |
| *time with time zone* | time of day (no date), with time zone from 00:00:00+1459 up to 24:00:00-1459 with 1 microsec resolution |
| *interval* | time interval |

**Boolean type**

| **Name** | **Description** |
| :---         | :---         |
| *boolean* | true / false |

**Network address types**

| **Name** | **Description** |
| :---         | :---         |
| *cidr* | network address of IPv4 and IPv6 formats. For example, 192.168.0.1 |
| *inet* | network address of the cidr/y format, where /y - bytes count in the address |
| *macaddr* | MAC addresses |
| *macaddr8* | MAC addresses (EUI-64 format) |

**Geometric types**

| **Name** | **Description** |
| :---         | :---         |
| *point* | point on a plane represented as (x,y) |
| *line* | infinite line represented as {A,B,C} |
| *lseg* | finite line segmentотрезок represented as ((x1,y1),(x2,y2)) |
| *box* | rectangular box represented as ((x1,y1),(x2,y2)) |
| *path* | closed path (similar to polygon) represented as ((x1,y1),...) or open path represented as [(x1,y1),...] |
| *polygon* | polygon represented as ((x1,y1),...) |
| *circle* | circle represented as <(x,y),r> (center point and radius) |
