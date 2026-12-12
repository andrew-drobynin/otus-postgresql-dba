Запрос отчёта
```sql
SELECT G.good_name, sum(G.good_price * S.sales_qty)
FROM goods G
INNER JOIN sales S ON S.good_id = G.goods_id
GROUP BY G.good_name
ORDER BY G.good_name;
```

Запрос витрины
```sql
SELECT *
FROM good_sum_mart
ORDER BY good_name;
```

###### Триггеры на INSERT, UPDATE и DELETE
В [hw_triggers.sql](https://disk.yandex.ru/d/l70AvknAepIJXQ) опечатка в "SET search_path = pract_functions, publ".\
После применения файла продано: 
1. 10 + 1 + 120 = 131 единица товара с goods_id = 1 по цене 0.50, итого 65.5
2. 1 единица товара с goods_id = 2 по цене 185000000.01, итого 185000000.01

![](images/1/goods.png)\
![](images/1/sales.png)\
![](images/1/report.png)

В таблице good_sum_mart нужно сделать аналог отчёта.

Создадим триггеры на вставку, обновление и удаление таблицы sales.\
Если уже есть запись с таким good_name, прибавим sum_sale. Для этого используем конструкцию "ON CONFLICT (good_name) DO UPDATE".\
Чтобы она работала, нужно сделать уникальным поле good_sum_mart.good_name.

Если обновилась или удалилась какая-либо строка в sales, нужно найти все строки по этому товару и пересчитать витрину.\
Более сложный и производительный вариант - рассчитывать разницу суммы проданного товара.\
Т.е. уменьшать sum_sale при уменьшении sales_qty или удалении записи и увеличивать при увеличении sales_qty.\
Вариант с полным пересчётом витрины по товару выглядит проще.
```sql
ALTER TABLE good_sum_mart
    ADD CONSTRAINT good_sum_mart_good_name_key UNIQUE (good_name);

CREATE FUNCTION after_insert_sales() RETURNS TRIGGER AS
$$
DECLARE
    good_name_var  VARCHAR(63);
    good_price_var NUMERIC(12, 2);
BEGIN
    SELECT good_name, good_price INTO good_name_var, good_price_var
    FROM goods
    WHERE goods_id = NEW.good_id;

    INSERT INTO good_sum_mart (good_name, sum_sale)
    VALUES (good_name_var, good_price_var * NEW.sales_qty)
    ON CONFLICT (good_name) DO UPDATE
        SET sum_sale = good_sum_mart.sum_sale + good_price_var * NEW.sales_qty;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER after_insert_sales
    AFTER INSERT ON sales
    FOR EACH ROW
    EXECUTE PROCEDURE after_insert_sales();

CREATE FUNCTION after_update_sales() RETURNS TRIGGER AS
$$
DECLARE
    good_name_var  VARCHAR(63);
    good_price_var NUMERIC(12, 2);
BEGIN
    SELECT good_name, good_price INTO good_name_var, good_price_var
    FROM goods
    WHERE goods_id = NEW.good_id;

    UPDATE good_sum_mart
    SET sum_sale = good_price_var * (SELECT sum(sales_qty)
                                     FROM sales
                                     WHERE good_id = NEW.good_id)
    WHERE good_name = good_name_var;

    RETURN NEW;
END;    
$$ LANGUAGE plpgsql;

CREATE TRIGGER after_update_sales  
    AFTER UPDATE OF good_id, sales_qty ON sales
    FOR EACH ROW
    EXECUTE PROCEDURE after_update_sales();

CREATE FUNCTION after_delete_sales() RETURNS TRIGGER AS
$$
DECLARE
    good_name_var  VARCHAR(63);
    good_price_var NUMERIC(12, 2);
BEGIN
    SELECT good_name, good_price INTO good_name_var, good_price_var
    FROM goods
    WHERE goods_id = OLD.good_id;

    UPDATE good_sum_mart
    SET sum_sale = good_price_var * (SELECT sum(sales_qty)
                                     FROM sales
                                     WHERE good_id = OLD.good_id)
    WHERE good_name = good_name_var;

    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER after_delete_sales
    AFTER DELETE ON sales
    FOR EACH ROW
    EXECUTE PROCEDURE after_delete_sales();
```

Сравним работу запроса и триггеров на данных из файла.\
Чтобы сработал триггер, почистим таблицу sales и заново добавим данные.\
Предположим, в таблице sales ошибки, товара с goods_id = 1 продали 100 единиц вместо 10 и 12 единиц вместо 120, а продажи 1 единицы вообще не было.\
С goods_id = 2 - 2 единицы вместо 1.
```sql
TRUNCATE TABLE sales;

INSERT INTO sales (good_id, sales_qty)
VALUES (1, 10), (1, 1), (1, 120), (2, 1);

UPDATE sales
SET sales_qty = 100
WHERE good_id = 1 AND sales_qty = 10;

DELETE
FROM sales
WHERE good_id = 1 AND sales_qty = 1;

UPDATE sales
SET sales_qty = 12
WHERE good_id = 1 AND sales_qty = 120;

UPDATE sales
SET sales_qty = 2
WHERE good_id = 2 AND sales_qty = 1;
```
Продано:
1. 100 + 12 = 112 единиц товара с goods_id = 1 по цене 0.50, итого 56
2. 2 единицы товара с goods_id = 2 по цене 185000000.01, итого '370 000 000.02'

![](images/1/goods.png)\
![](images/2/sales.png)\
![](images/2/report.png)\
![](images/2/good_sum_mart.png)\
Отчёт и витрина совпадают, но осталась проблема с изменением цены товара после продажи.

###### Изменение цены после продажи
Предположим, цена товара с goods_id = 1 становится 3 вместо 0.5, а с goods_id = 2 - '150 000 000' вместо '185 000 000.01'.\
И в таблице sales опять ошибки, товара с good_id = 1 продали 111 единиц вместо 100, а продажи 12 единиц вообще не было.\
И добавили новую продажу 1 единицы для good_id = 2.
```sql
UPDATE goods
SET good_price = 3
WHERE goods_id = 1;

UPDATE goods
SET good_price = 150000000
WHERE goods_id = 2;

UPDATE sales
SET sales_qty = 111
WHERE good_id = 1 AND sales_qty = 100;

DELETE
FROM sales
WHERE good_id = 1 AND sales_qty = 12;

INSERT INTO sales (good_id, sales_qty)
VALUES (2, 1);
```
Продано:
1. 111 единиц товара с goods_id = 1 по цене 0.50, итого 55.5
2. 2 единицы товара с goods_id = 2 по цене '185 000 000.01' и 1 единица товара с goods_id = 2 по цене '150 000 000', итого '520 000 000.02'

![](images/3/goods.png)\
![](images/3/sales.png)\
![](images/3/report.png)\
![](images/3/good_sum_mart.png)\
В отчёте и витрине неверная информация.

###### Поддержка актуальной цены продажи
Я думаю, в таблицу sales нужно добавить цену. Эта избыточность позволит поддерживать изменение цен и корректность отчёта и витрины.\
В таблице goods будет актуальная цена, а в sales - цена на момент продажи.\
Добавим и заполним новое поле и создадим триггер для последующего заполнения.
```sql
ALTER TABLE sales
    ADD COLUMN good_price NUMERIC(12, 2) NULL;

UPDATE sales
SET good_price = (SELECT good_price
                  FROM goods
                  WHERE goods_id = sales.good_id);

ALTER TABLE sales
    ALTER COLUMN good_price SET NOT NULL;

CREATE FUNCTION before_insert_sales() RETURNS TRIGGER AS
$$
BEGIN
    NEW.good_price = (SELECT good_price
                      FROM goods
                      WHERE goods_id = NEW.good_id);

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_insert_sales
    BEFORE INSERT ON sales
    FOR EACH ROW
    EXECUTE PROCEDURE before_insert_sales();
```

Запрос для отчёта теперь использует поле sales.good_price вместо goods.good_price.
```sql
SELECT G.good_name, sum(S.good_price * S.sales_qty)
FROM goods G
INNER JOIN sales S ON S.good_id = G.goods_id
GROUP BY G.good_name
ORDER BY G.good_name;
```

AFTER-триггеры таблицы sales теперь примут такой вид.
```sql
CREATE OR REPLACE FUNCTION after_insert_sales() RETURNS TRIGGER AS
$$
DECLARE
    good_name_var VARCHAR(63);
BEGIN
    SELECT good_name INTO good_name_var
    FROM goods
    WHERE goods_id = NEW.good_id;

    INSERT INTO good_sum_mart (good_name, sum_sale)
    VALUES (good_name_var, NEW.good_price * NEW.sales_qty)
    ON CONFLICT (good_name) DO UPDATE
        SET sum_sale = good_sum_mart.sum_sale + NEW.good_price * NEW.sales_qty;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE OR REPLACE FUNCTION after_update_sales() RETURNS TRIGGER AS
$$
BEGIN
    UPDATE good_sum_mart
    SET sum_sale = (SELECT sum(sales_qty * good_price)
                    FROM sales
                    WHERE good_id = NEW.good_id)
    WHERE good_name = (SELECT good_name
                       FROM goods
                       WHERE goods_id = NEW.good_id);

    RETURN NEW;
END;    
$$ LANGUAGE plpgsql;

CREATE OR REPLACE FUNCTION after_delete_sales() RETURNS TRIGGER AS
$$
BEGIN
    UPDATE good_sum_mart
    SET sum_sale = (SELECT sum(sales_qty * good_price)
                    FROM sales
                    WHERE good_id = OLD.good_id)
    WHERE good_name = (SELECT good_name
                       FROM goods
                       WHERE goods_id = OLD.good_id);

    RETURN OLD;
END;
$$ LANGUAGE plpgsql;
```

Почистим и заполним данные из файла, выполним запросы из предыдущих пунктов, проверим отчёт и витрину на каждом шаге.
```sql
TRUNCATE TABLE goods, sales, good_sum_mart;

INSERT INTO goods (goods_id, good_name, good_price)
VALUES 	(1, 'Спички хозайственные', .50),
		(2, 'Автомобиль Ferrari FXX K', 185000000.01);

INSERT INTO sales (good_id, sales_qty)
VALUES (1, 10), (1, 1), (1, 120), (2, 1);
```
Продано:
1. 10 + 1 + 120 = 131 единица товара с goods_id = 1 по цене 0.50, итого 65.5
2. 1 единица товара с goods_id = 2 по цене 185000000.01, итого 185000000.01

![](images/1/goods.png)\
![](images/4/sales.png)\
![](images/1/report.png)\
![](images/4/good_sum_mart.png)
```sql
UPDATE sales
SET sales_qty = 100
WHERE good_id = 1 AND sales_qty = 10;

DELETE
FROM sales
WHERE good_id = 1 AND sales_qty = 1;

UPDATE sales
SET sales_qty = 12
WHERE good_id = 1 AND sales_qty = 120;

UPDATE sales
SET sales_qty = 2
WHERE good_id = 2 AND sales_qty = 1;
```
Продано:
1. 100 + 12 = 112 единиц товара с goods_id = 1 по цене 0.50, итого 56
2. 2 единицы товара с goods_id = 2 по цене 185000000.01, итого '370 000 000.02'

![](images/1/goods.png)\
![](images/5/sales.png)\
![](images/2/report.png)\
![](images/2/good_sum_mart.png)
```sql
UPDATE goods
SET good_price = 3
WHERE goods_id = 1;

UPDATE goods
SET good_price = 150000000
WHERE goods_id = 2;

UPDATE sales
SET sales_qty = 111
WHERE good_id = 1 AND sales_qty = 100;

DELETE
FROM sales
WHERE good_id = 1 AND sales_qty = 12;

INSERT INTO sales (good_id, sales_qty)
VALUES (2, 1);
```
Продано:
1. 111 единиц товара с goods_id = 1 по цене 0.50, итого 55.5
2. 2 единицы товара с goods_id = 2 по цене '185 000 000.01' и 1 единица товара с goods_id = 2 по цене '150 000 000', итого '520 000 000.02'

![](images/3/goods.png)\
![](images/6/sales.png)\
![](images/3/report.png)\
![](images/6/good_sum_mart.png)\
В отчёте неверная информация, в витрине - верная.
