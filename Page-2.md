# SQL-операторы и запросы (statements)

**SQL-операторы** – символы и слова, помогающие выполнить определенные операции (Например, выбрать конкретные данные из большой базы).

> ❗ **ВАЖНО:** не забывай ставить ";" после каждого запроса!
* даты пишутся следующим образом: '2020-12-01' или #12/01/2020#

## **Общие операторы**

1. `SELECT` и `FROM` – определяет, какие столбцы с данными необходимо отобразить в результатах. При выборе нескольких параметров, они указываются через запятую и пробел. Лучше каждый оператор писать в отдельной строке.

```SQL
SELECT FirstName 
FROM superheroes;

SELECT FirstName, Age 
FROM superheroes;
```
✍️ `DISTINCT` – используется вместе с `SELECT` для получения только *уникальных* записей.

```SQL
Получить выборку уникальных (неповторяющихся) городов пользователей.
SELECT DISTINCT city
FROM users;

Получить количество уникальных стран
SELECT COUNT(DISTINCT Country)
FROM users;
```

✍️ `LIMIT` – используется для ограничения выборки (Например, в результате вернулось 200 строк, а нам нужны первые 10).

```SQL
SELECT DISTINCT Profession
FROM sitizens
LIMIT 5;
```
![statement example](https://github.com/AnastasiaZaiceva/IT-proficiency/blob/master/Media/SELECT%20DISTINCT...FROM...LIMIT%20statement.png)

2. `WHERE` – оператор, который фильтрует только те данные, которые удовлетворяют установленному выше условию. Ставится после `FROM`. 

> ✔️ **Пример:** из таблицы superheroes нужно выбрать только женских персонажей

```SQL
SELECT *
FROM heroes
WHERE gender = 'Female Characters';
```

**Таблица операторов сравнения для** `WHERE`

| **Оператор** | **Значение** |
| :---         | :---         |
| = | Равно |
| != | Неравно |
| > | Больше |
| >= | Больше или равно |
| < | Меньше |
| <= | Меньше или равно |
| BETWEEN ... AND | Значение находится в указанном диапазоне (*включительно*) |
| IN | Значение входит в список (замена OR)|
| LIKE | Проверка строки на соответствие шаблону |
| NOT IN | Исключающий фильтр |

```SQL                                                
SELECT *                                                 
FROM superheroes                                       
WHERE year BETWEEN 2000 AND 2020;

SELECT FirstName
FROM superheroes
WHERE gender = 'Female Character' 
                AND hair IN ('Ginger', 'Red');

Запрос цвета волос, в названии которого есть Blond
SELECT *
FROM superheroes
WHERE hair LIKE '%BLOND%';

Запрос покупателей проживающих либо в Германии, либо во Франции, либо в Швеции
SELECT *
FROM customers
WHERE Country IN ('Germany', 'France', 'Sweden');
```

3. `ORDER BY` – фильтр, который задает, в каком порядке строки будут извлечены из таблицы. Ставится после `FROM` И `WHERE`.

> ✔️ **Пример**

```SQL
Фильтрация данных по столбцу year (от раннего к позднему)
SELECT *
FROM superheroes
ORDER BY year;

SELECT *
FROM superheroes
WHERE gender = 'Female Characters' 
ORDER BY popularity DESC;

Фильтрация с указанием лимита (топ 5 героинь-злодеек)
SELECT *
FROM superheroes
WHERE gender = 'Female Character'
    AND align = 'Bad Character'
ORDER BY popularity DESC
LIMIT 5;
```
> ❗ **ВАЖНО:** В SQL используется 2 вида сортировки:
  - ASC (ascending) – сортировка по возрастанию. Применяется **по умолчанию**.
  - DESC (descending) – сортировка по убыванию.

 ```SQL
Сортировка по популярности героев
SELECT *
FROM superheroes
ORDER BY popularity DESC;
```
4.`JOIN` – оператор, предназначенный для выбора данных из 2 таблиц и включение их в 1 результат.

```SQL
SELECT column1, column2
FROM table1 
JOIN table2 ON column3 = column5;
```

> ✔️ **Пример:** есть 2 таблицы: Cats (с именем кота и id магазина, в котором он продается) и Shops (с id магазина и его названием). Нам необходимо узнать, какие коты в каких магазинах продаются

![JOIN operator](https://github.com/AnastasiaZaiceva/IT-proficiency/blob/master/Media/JOIN%20operator.png)

Таким образом, запрос будет выглядеть следующим образом:

```SQL
SELECT name, shopname
FROM Cats 
JOIN Shops ON shop_id = id;
```

Бывают случаи, когда для значений из первой таблицы не находится пары из второй, и наоборот. В таких случаях используются следующие виды JOIN`а
  - `INNER JOIN` – покажет только те записи, для которых нашлись пары
  - `LEFT JOIN` – выведет все записи первой таблицы, даже если такие записи отсутствуют во второй таблице (для ненайденных пар проставит значение NULL)
  - `RIGHT JOIN` – наоборот
  - `FULL JOIN` – выводит все записи из обеих таблиц (проставит NULL для строк без совпадений)

5. `GROUP BY` – используется для группировки записей.

> ✔️ **Например**, у библиотеки есть своя база данных с таблицей "Книга в пользовании" (BookInUse). Нам нужно вывести количество выданных книг каждого автора (1) и количество книг, выданных каждому пользователю (2).

```SQL
SELECT author, COUNT (*) AS InUse  
FROM BookInUse
GROUP BY author;

SELECT user_id, COUNT (*) AS InUse
FROM BookInUse
GROUP BY user_id;
```

Результаты данных запросов представлены ниже

![GROUP BY](https://github.com/AnastasiaZaiceva/IT-proficiency/blob/master/Media/GROUP%20BY%20operator.png)

6. `HAVING` – условие для фильтрации групповых результатов (оно применяется после `GROUP BY`).

> ✔️ **Например**, в таблице superheroes, нужно выбрать цвет волос женских персонажей, который встречается больше 10 раз.

```SQL
SELECT hair 
COUNT (*) FROM superheroes
WHERE gender='Female Characters'
GROUP BY hair
HAVING COUNT (*) > 10;
```

7. `INSERT INTO` – вставка новых данных в таблицу БД.

```SQL
INSERT INTO superheroes (name, popularity, universe)
VALUES ('Spider Man', 4043, 'Marvel');

Если нужно вставить новые данные во все колонки
INSERT INTO superheroes
VALUES (hey, hey);
```

8. `UPDATE` – изменение данных в таблице БД.

```SQL
Изменить в строке 1 имя и вселенную героя
UPDATE superheroes
SET name = 'Batman', universe = 'dc'
WHERE id = 1;

Если изменения не в одной строке (например, сокращение названия атрибута)
UPDATE superheroes
SET gender = 'Male'
WHERE gender = 'Male Characters';

Изменить все имена в строках на Juan, где страна – Мексика
UPDATE customers
SET CustomerName = 'Juan'
WHERE Country = 'Mexico';

пример, когда весь столбец CustomerName обновится на Juan
UPDATE customers
SET CustomerName = 'Juan';
```

> ❗ **ВАЖНО:** при изменении данных ВСЕГДА необходимо указывать id изменяемой строки или другую конкретику, используя `WHERE`, иначе обновятся все подходящие записи.

9. `DELETE FROM` – удаление данных из таблицы.

```SQL
Удаление целой строки
DELETE FROM superheroes
WHERE id = 2;
```

> ❗ **ВАЖНО:** чтобы удалить конкретную колонку в таблице, используется следующий синтаксис:

```SQL
ALTER tableName
DROP COLUMN ColumnName;
```

10. `DROP` – используется, чтобы удалить всю БД или всю таблицу, **включая** ее архитектуру.

> ✔️ **Пример**

```SQL
Удалить всю БД
DROP DATABASE dbName;

Удалить всю таблицу
DROP TABLE tableName;
```

11. `TRUNCATE TABLE` – используется для удаления всех данных таблицы, **не включая архитектуру** (т.е. названия колонок, их количество и т.д. останутся).

> ✔️ **Пример**

```SQL
TRUNCATE TABLE tableName;
```

12. `UNION` – объединяет выбранные данные из двух таблиц в одну колонку.

> ✔️ **Пример**

```SQL
Выбрать только уникальные названия городов из таблиц customers и suppliers
SELECT City
FROM customers
UNION
SELECT City
FROM suppliers
ORDER BY city;
```

> ❗ **ВАЖНО:** для `UNION` не нужно добавлять `DISTINCT`, так как он сам возвращает уникальные значения по дефолту. Для того, чтобы возвратить даже повторяющиеся значения, необходимо использовать `UNION ALL`.

> ✔️ **Пример**

```SQL
SELECT City
FROM Customers
UNION ALL
Select City
From suppliers
GROUP BY city;
``` 

13. `EXIST` – оператор, который проверяет, существует ли данный запрос (используется как подзапрос).

> ✔️ **Пример**

```SQL
Возвращает true и список поставщиков, у которых цена больше 20. 
SELECT SupplierName
FROM suppliers
WHERE EXIST (SELECT ProductName FROM products WHERE products.SupplierID = suppliers.Supplier.ID AND Price > 20); 
```

14. `SELECT INTO` – оператор, позволяющий копировать данные из одной таблицы в НОВУЮ.

> ❗ **ВАЖНО:** названия колонок в новой таблице будут такие же, как в старой. Чтобы изменить их для новой колонки, необходимо использовать `AS`.

> ✔️ **Пример**

```SQL
SELECT ContactName, ContactPhone AS Phone
INTO customersLocal
FROM customers
WHERE Country = 'Germany';

Добавочный оператор IN используется для копирования таблицы в другую БД
SELECT *
INTO customersLocal IN 'BackupDB'
FROM customers;

Скопировать данные из двух таблиц в новую одну
SELECT customers.CustomerName, orders.OrderID
INTO customerOrderBackup2021
FROM customers
LEFT JOIN orders ON customers.CustomerID = orders.CustomerID;
```

> ✍️ `SELECT INTO` также может использоваться для создания новой таблицы с архитектурой уже имеющейся.

> ✔️ **Пример**

```SQL
SELECT *
INTO customersLocal
FROM customers
WHERE 1 = 0;
```

15. `INSERT INTO SELECT` – оператор, позволяющий копировать данные из одной таблицы в другую, УЖЕ существующую.

> ❗ **ВАЖНО:** типы данных в обеих таблицах должны совпадать.

> ❗ **ВАЖНО:** существующие данные в принимающей таблице не изменяются.

```SQL
Скопировать данные из таблицы suppliers в customers (незаполненные колонки в принимающей таблицу будут иметь NULL).
INSERT INTO customers (CustomerName, Phone)
SELECT SupplierName, Phone 
FROM suppliers;
```

16. `CASE` – набор определенных условий, по порядку которых проходится запрос. Как только первое из условий выполняется ( = true), запрос перестает выполняться.

> ✔️ **Пример**

```SQL
Сортировка клиентов по городу (если город не указан, тогда – по стране)
SELECT CustomerName, City, Country
FROM customers
ORDER BY
(CASE 
    WHEN City IS NULL THEN Country
    ELSE City
END);

Выбрать из таблицы 2 столбца и в 3 записать результаты из CASE
SELECT OrderID, Quantity,
CASE
   WHEN Quantity > 30, THEN 'The quantity is greater than 30'
   WHEN Quantity = 30, THEN 'The quantity is 30'
   ELSE 'The quantity is under 30'
END AS QuantityText
FROM orderDetails;
```  
Результат последнего запроса отражен в таблице ниже

![CASE operator example](https://github.com/AnastasiaZaiceva/IT-proficiency/blob/master/Media/CASE%20operator%20example.png)

17. `CREATE DATABASE` – оператор, который создает новую БД.

> ✔️ **Пример**

```SQL
CREATE DATABASE customers;
```

18. `CREATE TABLE` – оператор, который создает новую таблицу.

Синтаксис запроса выглядит следующим образом

```SQL
CREATE TABLE tableName (
  column1 datatype,
  column2 datatype,
  column3 datatype,
  ...
);
```

> ✔️ **Пример**

```SQL
CREATE TABLE customers (
  CustomerName varchar(255),
  City varchar(255),
  Country varchar(255)
);
```

19. `ALTER TABLE` – используется для добавления, удаления или изменения колонок в таблице.

> ✔️ **Пример**

```SQL
Добавить колонку Email в таблицу customers
ALTER TABLE customers
ADD Email varchar(255);

Удалить колонку Email из таблицы customers
ALTER TABLE customers
DROP COLUMN Email;

Переименовать колонку
ALTER TABLE customers
RENAME COLUMN CustomerName to Customer;

Изменить тип данных колонки
ALTER TABLE customer
ALTER / MODIFY COLUMN DateOfBirth date;
```


## **Ограничения** (Constraints)

> *Constraints* – ограничения, которые применяются к типам данных. Они могут быть как на уровне колонки, так и на уровне всей таблицы.

Ниже приведен список наиболее распространенных constaints в SQL

| **Название** | **Описание** |
| :---         | :---         |
| *NOT NULL* | Данная колонка не может иметь значение NULL |
| *UNIQUE* | Все значения в колонке должны быть разными и не повторяться |
| *PRIMARY KEY* | Определяет, что все значения в столбце должны быть не пустыми и не повторяться. Может использоваться ТОЛЬКО для **одной** колонки во всей таблице |
| *FOREIGN KEY* | Предотвращает действия, которые могут разрушить ссылки между таблицами |
| *CHECK* | определяет, что значения в колонке удовлетворяют определенным условиям |
| *DEFAULT* | Устанавливает дефолтное значение в колонке в случае, если никакое значение не указано |
| *CREATE INDEX* | Создает индекс |

> ✔️ **Примеры**

```SQL
Пример с NOT NULL
CREATE TABLE customers (
   CustomerName varchar(255) NOT NULL
   Country varchar(255) NOT NUL;
```
 
## **Хранимые процедуры** (Stored procedures)

**Хранимые процедуры** нужны в случаях, когда какой-то запрос необходимо выполнять часто. И в этом случае, его можно не переписывать каждый раз в несколько строк, а запросить всего одной строкой.

> ✔️ **Пример**

```SQL
Нужно часто запрашивать всех покупателей из определенной базы. Для этого создается следующая хранимая процедура
CREATE PROCEDURE SelectAllCustomers
AS
SELECT *
FROM customers
GO;

Далее, чтобы использовать эту процедуру, необходимо написать следующий запрос
EXEC SelectAllCustomers;
```

## **Агрегатные функции** (указывают на количество)

| **Название** | **Описание** |
| :---         | :---         |
| AVG | Среднее значение |
| COUNT | Количество строк, которое удовлетворяет критерию |
| MAX | Максимальное значение |
| MIN | Минимальное значение |
| SUM | Сумма |

> ✔️ **Примеры**

```SQL
Вернуть цену самого дешевого продукта
SELECT MIN (price) AS SmallestPrice
FROM products

Подсчитать количество супергероев каждого типа (добрый, плохой, исправившийся) и сумму появлений супергероев этого типа
SELECT align, COUNT (*), SUM (popularity)
FROM superheroes
GROUP BY align

Вернуть количество продуктов
SELECT COUNT(ProductID)
FROM products

Вернуть среднюю цену продуктов
SELECT AVG(price)
FROM products
```

> ❗ **ВАЖНО:** пустые значения (NULL) не учитываются при подсчетах.

## **Значения NULL**

> Поле со значением NULL – это поле, в котором нет значения. Оно отличается от 0 тем, что при заполнении таблицы остается пустым (незаполненным).

Для этого значения используется особый синтаксис: `IS NULL` или `IS NOT NULL`.
> ✔️ **Пример**

```SQL
Выбрать список покупателей, у который поле Address пустое
SELECT CustomerName, ContactName, Address
FROM customers
WHERE Address IS NULL

Выбрать список покупателей, у который поле Address заполнено
SELECT CustomerName, ContactName, Address
FROM customers
WHERE Address IS NOT NULL
```

## **Регулярные выражения (regular expressions)**

> **Регулярные выражения (regex)** – это маски поиска, которые можно включать в запрос.

1. **Квадратные скобки** []
Внутри них указывается диапазон допустимых символов.

> ✔️ **Пример**
[нл] – только "н" и только "л"
[a-f] – все буквы, начиная с "а" до "f" в нижнем регистре
[a-fA-F] – все буквы от "а" до "f" в любом регистре

2. `^`
* Внутри [] этот знак используется как исключение

> ✔️ **Пример**
[^a-c8] – все символы, кроме *a,b,c* и 8 

* Самостоятельно этот знак фиксирует начало строки

> ✔️ **Пример**
^hello – искать все строки, которые начинаются с hello

3. **Знак доллара** $
То, чем должна заканчиваться строка

> ✔️ **Пример**
planet$ – строка должна заканчиваться данным словом 

4. **Вертикальная черта** |
Также перечисление возможных элементов (. или.), но внутри чего-то

> ✔️ **Пример**
a(с|л)я – ася/аля

5. **Знак плюс** +
Используется для соединения данных соседних указанных колонок в одну

> ✔️ **Пример**

```SQL
SELECT UserName + ', ' + PhoneNumber + ', ' + Contry + ', ' + Gender
FROM customers
```

## **Aliases**

Элиас (псевдоним) – временное переназывание существующей строки только в рамках данного запроса.

> ✔️ **Пример**

```SQL
Создать 2 элиаса для 2 колонок
SELECT UserName AS User and and ContactName AS [Contact Person]
FROM customers

Собрать данные 4 колонок в 1 и переименовать
SELECT Address + ', ' + PostalCode + ', ' + Country + ', ' + City AS Address
FROM customers
```

> ❗ **ВАЖНО:** если необходимо использовать пробел в названии элиаса, его нужно поместить в квадратные скобки.
