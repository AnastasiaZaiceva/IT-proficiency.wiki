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

**SQL-operators** ЭТО ДРУГОЕ ПОГУГЛИТЬ!!!!— слова/символы, которые используются для выполнения конкретных операций с данными в БД. (Например, чтобы выбрать только пиццы с пармезаном, нужно использовать оператор `SELECT`).
### SQL-операторы
**SQL commands** 
1. **DDL** (Data Definition Language) — works with whole tables. 
   - `CREATE` — to create a table. 
   - `ALTER` — to change a table. 
   - `DROP` — to delete a table. 
2. **DML** (Data Manipulation Language) — works with tables content (rows, attributes, values). *For example*, to delete a quit employee information. 
   - `SELECT` — to select data matching a condition. 
   - `INSERT` — to add new data. 
   - `UPDATE` — to update existing data.
   - `DELETE` — to delete data. 
3. **DCL** (Data Control Language) — controls user access to data (provides/restricts the access). *For example*, share the access to the database with a newly-hired employee; revoke access to the database for an employee moved to another department. 
   - `GRANT` — to provide access to a database. 
   - `REVOKE` — to revoke already granted access to a database. 
   - `DENY` — to deny access to a database. *Has a higher priority than `GRANT`
4. **TCL** (Transaction Control Language) — manages/controls transactions. 
> *Transaction* — sequence of multiple operations performed one by one. 
As soon as all operations have been completed, the transaction is considered to be completed successfully. If an error occurs at any stage, a transaction is rolled back and all thr previously completed orderations are cancelled.  

> ✔️ **Example:** online payment. Bank asks you to enter your name and the amount of money —> to confirm the operation —> to enter 3DS code. You can cancel the transaction at any stage, and transaction will be rolled back. 

Command examples:
  - `BEGIN TRANSACTION` — to start a transaction.
  - `COMMIT TRANSACTION` — to change operations within a transaction (go to the next operation).
  - `ROLLBACK TRANSACTION` — to rollback a transaction. 
  - `SAVE TRANSACTION` — intermediate savepoint within a ransaction to which a current transaction can be rolled back. 

See more about SQL operator and statements [in this article](https://github.com/AnastasiaZaiceva/IT-proficiency/wiki/Page-2#sql-%D0%BE%D0%BF%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80%D1%8B-%D0%B8-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D1%8B-statements).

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

4. *Документы*. Хранение данных в более свободном, чем SQL, формате (не зависим от заранее определенных атрибутов, в каждом документе можем добавлять любые, вне зависимости от другого документа). 

✔️ **Например**

```
name: Миша
age: 35
city: Брянск
job: официант

<name>Женя</name> 
живет в <city>Москве</city> 
и работает <job>директором</job>

Родион.City = Киров
Rodion.Hobby = dance
```

Каждый из этих записей — 3 отдельных документа про Мишу, Женю и Родиона. При необходимости, БД может понять, где какая информация находится. Если мы спросим "hobby", БД просмотрит все документы и найдет в них информацию по хобби. Так как это есть только в третьем документе, то именно его БД нам и вернет.

🔒 **Надежность и безопасность**

NoSQL БД предлагают высокую скорость работы с данными, однако ответственность за безопасность и надежность ложится на человека (нужно отдельно следить за решением конфликтов и надежностью).

👍 **Применение**

NoSQL БД используются в случаях, когда приоритетными факторами являются скорость масштаб и большая мощность.

## **Типы данных** (Data types)

В данном случае будут рассматриваться типы данных, релевантные для PostrgeSQL СУБД.

**Числовые типы данных**

| **Название** | **Описание** |
| :---         | :---         |
| *serial* | автоинкрементирующиеся числовые значения от 1 до 2147483647. Используется для id |
| *smallserial* | автоинкрементриующиеся числовые значения от 1 до 32676. Используется для небольших чисел |
| *bigserial* | автоинкрементирующиеся числовые значения от 1 до 9223372036854775807. Используется для больших чисел |
| *smallint* | числа от -32768 до 32767 |
| *integer* | числа от -2147483648 до 2147483647 |
| *bigint* | числа от -9223372036854775808 до 9223372036854775807 |
| *numeric*| числа с фиксированной точностью, которые могут иметь до 31072 знаков в целой части и до 16383 знаков после запятой. Принимает два параметра — precision и scale: numeric(precision, scale). Параметр precision указывает на максимальное количество цифр, которые может хранить число. Параметр scale — это максимальное количество цифр, которые может содержать число после запятой (должно находиться в диапазоне от 0 до значения параметра precision. По умолчанию оно равно 0). **Например**, для числа 23.5141 *precision* равно 6, а *scale* — 4 |
| *decimal*| числа с фиксированной точностью, которые могут иметь до 131072 знаков в целой части и до 16383 знаков в дробной части. То же самое, что и *numeric* |
| *real* | числа с плавающей точкой из диапазона от 1E-37 до 1E+37 |
| *double precision* | числа с плавающей точкой из диапазона от 1E-307 до 1E+308 |

**Типы для работы с денежными единицами**

| **Название** | **Описание** |
| :---         | :---         |
| *money* | значения в диапазоне от -92233720368547758.08 до 92233720368547758.07 |

**Символьные типы**

| **Название** | **Описание** |
| :---         | :---         |
| *character(n)* | фиксированное количество символов. С помощью параметра задается максимальное количество символов в строке |
| *character varying(n)* | строка из переменной длины. С помощью параметра задается максимальное количество символов в строке |
| *text* | текст произвольной длины |

**Типы для работы с датами и временем**

| **Название** | **Описание** |
| :---         | :---         |
| *timestamp* | дата и время. Для дат самое нижнее значение — 4713 г до н.э., самое верхнее значение — 294276 г н.э. |
| *timestamp with time zone* | timestamp + информация о часовом поясе |
| *date*| дата от 4713 г. до н.э. до 5874897 г н.э |
| *time* | время с точностью до 1 микросекунды без часового пояса. Значения от 00:00:00 до 24:00:00 |
| *time with time zone* | время с точностью до 1 микросекунды с часовым поясом. Значения от 00:00:00+1459 до 24:00:00-1459 |
| *interval* | временной интервал |

**Логический тип**

| **Название** | **Описание** |
| :---         | :---         |
| *boolean* | true / false |

**Типы для интернет-адресов**

| **Название** | **Описание** |
| :---         | :---         |
| *cidr* | интернет-адрес в формате IPv4 и IPv6. Например, 192.168.0.1 |
| *inet* | интернет-адрес в формате cidr/y, где cidr это адрес в формате IPv4 или IPv6, а /y - количество бит в адресе |
| *macaddr* | MAC-адрес |
| *macaddr8* | MAC-адрес в формате EUI-64 |

**Геометрические типы**

| **Название** | **Описание** |
| :---         | :---         |
| *point* | точка на плоскости в формате (x,y) |
| *line* | линия неопределенной длины в формате {A,B,C} |
| *lseg* | отрезок в формате ((x1,y1),(x2,y2)) |
| *box* | прямоугольник в формате ((x1,y1),(x2,y2)) |
| *path* | многоугольник в формате ((x1,y1),...) или открытый путь в формате [(x1,y1),...] |
| *polygon* | многоугольник в формате ((x1,y1),...) |
| *circle* | окружность в формате <(x,y),r> |
