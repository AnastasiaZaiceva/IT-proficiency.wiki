# SQL-операторы

**SQL-операторы** – символы и слова, помогающие выполнить определенные операции (Например, выбрать конкретные данные из большой базы).

1. **Общие операторы**

   1.1. `SELECT` и `FROM` – определяет, какие столбцы с данными необходимо отобразить в результатах. При выборе нескольких параметров, они указываются через запятую и пробел. Лучше каждый оператор писать в отдельной строке.

```SQL
SELECT FirstName 
FROM superheroes

SELECT FirstName, Age 
FROM superheroes
```
✍️ `DISTINCT` – используется вместе с `SELECT` для получения только *уникальных* записей.

```SQL
SELECT DISTINCT city
FROM users
```

Получим выборку уникальных (неповторяющихся) городов пользователей.

✍️ `LIMIT` – используется для ограничения выборки (Например, в результате вернулось 200 строк, а нам нужны первые 10).

```SQL
SELECT DISTINCT Profession
FROM sitizens
LIMIT 5
```
![statement example](https://github.com/AnastasiaZaiceva/IT-proficiency/blob/master/Media/SELECT%20DISTINCT...FROM...LIMIT%20statement.png)

1.2. `JOIN` – оператор, предназначенный для выбора данных из 2 таблиц и включение их в 1 результат.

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



* (asterisk) – все