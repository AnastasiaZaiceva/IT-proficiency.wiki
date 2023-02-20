# SQL-операторы и запросы (statements)

**SQL-операторы** – символы и слова, помогающие выполнить определенные операции (Например, выбрать конкретные данные из большой базы).

> ❗ **ВАЖНО:** не забывай ставить ";" после каждого запроса!

## **Общие операторы**

   1.1. `SELECT` и `FROM` – определяет, какие столбцы с данными необходимо отобразить в результатах. При выборе нескольких параметров, они указываются через запятую и пробел. Лучше каждый оператор писать в отдельной строке.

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
LIMIT 5
```
![statement example](https://github.com/AnastasiaZaiceva/IT-proficiency/blob/master/Media/SELECT%20DISTINCT...FROM...LIMIT%20statement.png)

1.2. `WHERE` – оператор, который фильтрует только те данные, которые удовлетворяют установленному выше условию. Ставится после `FROM`. 

> ✔️ **Пример:** из таблицы superheroes нужно выбрать только женских персонажей

```SQL
SELECT *
FROM heroes
WHERE gender = 'Female Characters'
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
| BETWEEN ... AND | Значение находится в указанном диапазоне |
| IN | Значение входит в список |
| LIKE | Проверка строки на соответствие шаблону |
| NOT IN | Исключающий фильтр |

```SQL                                                
SELECT *                                                 
FROM superheroes                                       
WHERE year BETWEEN 2000 AND 2020

SELECT FirstName
FROM superheroes
WHERE gender = 'Female Character' 
                AND hair IN ('Ginger', 'Red')

Запрос цвета волос, в названии которого есть Blond
SELECT *
FROM superheroes
WHERE hair LIKE '%BLOND%'
```

1.3. `ORDER BY` – фильтр, который задает, в каком порядке строки будут извлечены из таблицы. Ставится после `FROM` И `WHERE`.

> ✔️ **Пример**

```SQL
Фильтрация данных по столбцу year (от раннего к позднему)
SELECT *
FROM superheroes
ORDER BY year

SELECT *
FROM superheroes
WHERE gender = 'Female Characters' 
ORDER BY popularity DESC

Фильтрация с указанием лимита (топ 5 героинь-злодеек)
SELECT *
FROM superheroes
WHERE gender = 'Female Character'
    AND align = 'Bad Character'
ORDER BY popularity DESC
LIMIT 5
```
> ❗ **ВАЖНО:** В SQL используется 2 вида сортировки:
  - ASC (ascending) – сортировка по возрастанию. Применяется **по умолчанию**.
  - DESC (descending) – сортировка по убыванию.

 ```SQL
Сортировка по популярности героев
SELECT *
FROM superheroes
ORDER BY popularity DESC
```

1.4.`JOIN` – оператор, предназначенный для выбора данных из 2 таблиц и включение их в 1 результат.

```SQL
SELECT column1, column2
FROM table1 
JOIN table2 ON column3 = column5
```

> ✔️ **Пример:** есть 2 таблицы: Cats (с именем кота и id магазина, в котором он продается) и Shops (с id магазина и его названием). Нам необходимо узнать, какие коты в каких магазинах продаются

![JOIN operator](https://github.com/AnastasiaZaiceva/IT-proficiency/blob/master/Media/JOIN%20operator.png)

Таким образом, запрос будет выглядеть следующим образом:

```SQL
SELECT name, shopname
FROM Cats 
JOIN Shops ON shop_id = id
```

Бывают случаи, когда для значений из первой таблицы не находится пары из второй, и наоборот. В таких случаях используются следующие виды JOIN`а
  - `INNER JOIN` – покажет только те записи, для которых нашлись пары
  - `LEFT JOIN` – выведет все записи первой таблицы, даже если такие записи отсутствуют во второй таблице (для ненайденных пар проставит значение NULL)
  - `RIGHT JOIN` – наоборот
  - `FULL JOIN` – выводит все записи из обеих таблиц (проставит NULL для строк без совпадений)

1.5. `GROUP BY` – используется для группировки записей.

> ✔️ **Например**, у библиотеки есть своя база данных с таблицей "Книга в пользовании" (BookInUse). Нам нужно вывести количество выданных книг каждого автора (1) и количество книг, выданных каждому пользователю (2).

```SQL
SELECT author, COUNT (*) AS InUse  
FROM BookInUse
GROUP BY author

SELECT user_id, COUNT (*) AS InUse
FROM BookInUse
GROUP BY user_id
```

Результаты данных запросов представлены ниже

![GROUP BY](https://github.com/AnastasiaZaiceva/IT-proficiency/blob/master/Media/GROUP%20BY%20operator.png)

1.6. `HAVING` – условие для фильтрации групповых результатов (оно применяется после `GROUP BY`).

> ✔️ **Например**, в таблице superheroes, нужно выбрать цвет волос женских персонажей, который встречается больше 10 раз.

```SQL
SELECT hair 
COUNT (*) FROM superheroes
WHERE gender='Female Characters'
GROUP BY hair
HAVING COUNT (*) > 10
```

1.7. `INSERT INTO` – вставка новых данных в таблицу БД.

```SQL
INSERT INTO superheroes (name, popularity, universe)
VALUES ('Spider Man', 4043, 'Marvel')

Если нужно вставить новые данные во все колонки
INSERT INTO superheroes
VALUES (hey, hey)
```

1.8. `UPDATE` – изменение данных в таблице БД.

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
SET CustomerName = 'Juan'
```

> ❗ **ВАЖНО:** при изменении данных ВСЕГДА необходимо указывать id изменяемой строки или другую конкретику, используя `WHERE`, иначе обновятся все подходящие записи.

1.8. `DELETE FROM` – удаление данных из таблицы.

```SQL
Удаление целой строки
DELETE FROM superheroes
WHERE id = 2
```

> ❗ **ВАЖНО:** чтобы удалить конкретную колонку в таблице, используется следующий синтаксис:

```SQL
ALTER tableName
DROP COLUMN ColumnName
```

1.9. `DROP` – используется, чтобы удалить всю БД или всю таблицу, **включая** ее архитектуру.

> ✔️ **Пример**

```SQL
Удалить всю БД
DROP dbName

Удалить всю таблицу
DROP tableName
```

1.9. `TRUNCATE TABLE` – используется для удаления всех данных таблицы, **не включая архитектуру** (т.е. названия колонок, их количество и т.д. останутся).

> ✔️ **Пример**

```SQL
TRUNCATE TABLE tableName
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

## **Регулярные выражения (reqular expressions)**




