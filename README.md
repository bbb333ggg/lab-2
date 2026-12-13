# Лабораторна робота 2. Створення складних SQL запитів

## Загальна інформація

**Здобувач освіти:** Шавирін Ярослав Олексійович
**Група:** ІПЗ-31
**Обраний рівень складності:** 2

## Виконання завдань

### Рівень 1

#### 1. З'єднання таблиць

**Завдання 1.1:** INNER JOIN - список товарів з категоріями та постачальниками

```sql
SELECT
    p.product_id,
    p.product_name,
    c.category_name,
    s.company_name AS supplier_name,
    p.unit_price
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
INNER JOIN suppliers s ON p.supplier_id = s.supplier_id
ORDER BY p.product_id;
```

**Результат виконання:**

![alt text](2/image-55.png)

![alt text](2/image-56.png)


**Пояснення:** INNER JOIN повертає лише ті товари, для яких знайдено відповідну категорію у categories і постачальника у suppliers. Записи без зв'язків у цих таблицях у вибірку не потраплять.



**Завдання 1.2:** LEFT JOIN - клієнти з кількістю замовлень

```sql
SELECT
    c.customer_id,
    c.contact_name,
    c.city,
    o.order_id,
    o.order_date,
    o.order_status
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
ORDER BY c.customer_id, o.order_date;
```

**Результат виконання:**

![alt text](2/image-57.png)

![alt text](2/image-58.png)

![alt text](2/image-59.png)


**Пояснення:** LEFT JOIN зберігає всіх 15 клієнтів з таблиці customers незалежно від того, чи оформлювали вони замовлення. Якщо замовлень немає, поля з таблиці orders підставляються як NULL.  



**Завдання 1.3:** Множинне з'єднання - детальна інформація про замовлення

```sql
SELECT
    o.order_id,
    o.order_date,
    cu.contact_name AS customer_name,
    p.product_name,
    cat.category_name,
    oi.quantity,
    oi.unit_price,
    oi.discount,
    (oi.unit_price * oi.quantity * (1 - oi.discount))::DECIMAL(10,2) AS line_total
FROM orders o
INNER JOIN customers cu ON o.customer_id = cu.customer_id
INNER JOIN order_items oi ON o.order_id = oi.order_id
INNER JOIN products p ON oi.product_id = p.product_id
INNER JOIN categories cat ON p.category_id = cat.category_id
ORDER BY o.order_id, p.product_id;
```

**Результат виконання:**

![alt text](2/image-60.png)

![alt text](2/image-61.png)

![alt text](2/image-62.png)


#### 2. Агрегатні функції

**Завдання 2.1:** Використати функції COUNT, SUM, AVG, MIN, MAX для обчислення статистичних показників

```sql
SELECT
    COUNT(*) AS total_products,
    SUM(units_in_stock) AS total_units_in_stock,
    ROUND(AVG(unit_price), 2) AS avg_product_price,
    MIN(unit_price) AS min_product_price,
    MAX(unit_price) AS max_product_price
FROM products
WHERE discontinued = false;
```

**Результат виконання:**

![alt text](2/image-63.png)

**Завдання 2.2:** Створити запити з GROUP BY для групування даних за різними критеріями

```sql
SELECT
    c.category_name,
    COUNT(p.product_id) AS products_count,
    SUM(p.units_in_stock) AS stock_units,
    ROUND(AVG(p.unit_price), 2) AS avg_price,
    MIN(p.unit_price) AS min_price,
    MAX(p.unit_price) AS max_price
FROM categories c
LEFT JOIN products p ON c.category_id = p.category_id
GROUP BY c.category_id, c.category_name
ORDER BY avg_price DESC NULLS LAST;
```

**Результат виконання:**

![alt text](2/image-64.png)

**Завдання 2.3:** Застосувати HAVING для фільтрації груп за умовами

```sql
SELECT
    o.ship_via,
    COUNT(o.order_id) AS orders_count,
    SUM(o.freight) AS total_freight,
    ROUND(AVG(o.freight), 2) AS avg_freight
FROM orders o
GROUP BY o.ship_via
HAVING COUNT(o.order_id) >= 5
ORDER BY orders_count DESC;
```

**Результат виконання:**

![alt text](2/image-65.png)



#### 3. Базові підзапити

**Завдання 3.1:** Створити підзапит у розділі WHERE для фільтрації записів

```sql
SELECT
    product_id,
    product_name,
    unit_price,
    units_in_stock
FROM products
WHERE unit_price > (
    SELECT AVG(unit_price)
    FROM products
)
ORDER BY unit_price DESC;
```

**Результат виконання:**

![alt text](2/image-66.png)

**Завдання 3.2:** Використати підзапит у розділі SELECT для додавання обчислювальних полів

```sql
SELECT
    p.product_id,
    p.product_name,
    p.unit_price,
    (
        SELECT COALESCE(SUM(oi.quantity), 0)
        FROM order_items oi
        WHERE oi.product_id = p.product_id
    ) AS total_quantity_ordered
FROM products p
ORDER BY total_quantity_ordered DESC, p.product_id;
```

**Результат виконання:**

![alt text](2/image-67.png)

![alt text](2/image-68.png)

**Завдання 3.3:** Реалізувати запит з використанням операторів IN та EXISTS

```sql
-- Варіант з IN: клієнти, які робили замовлення у лютому 2024 року
SELECT
    customer_id,
    contact_name,
    city,
    customer_type
FROM customers
WHERE customer_id IN (
    SELECT DISTINCT customer_id
    FROM orders
    WHERE order_date >= '2024-02-01'
      AND order_date < '2024-03-01'
)
ORDER BY customer_id;

-- Варіант з EXISTS: співробітники, які обробили хоча б одне замовлення
SELECT
    e.employee_id,
    e.last_name,
    e.first_name,
    e.title
FROM employees e
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.employee_id = e.employee_id
)
ORDER BY e.employee_id;
```

**Результат виконання:**

![alt text](2/image-69.png)



### Рівень 2

#### 4. Складні з'єднання

**Завдання 4.1:** Створити запит з RIGHT JOIN та FULL OUTER JOIN

```sql
-- RIGHT JOIN: усі замовлення з таблиці orders та відповідні дані клієнтів
SELECT
    o.order_id,
    o.order_date,
    o.order_status,
    c.customer_id,
    c.contact_name,
    c.city
FROM customers c
RIGHT JOIN orders o ON c.customer_id = o.customer_id
ORDER BY o.order_id;

-- FULL OUTER JOIN: усі регіони з regions та всі постачальники з suppliers, навіть без збігів
SELECT
    r.region_id,
    r.region_name,
    r.region_code,
    s.supplier_id,
    s.company_name AS supplier_name,
    s.city AS supplier_city
FROM regions r
FULL OUTER JOIN suppliers s ON r.region_id = s.region_id
ORDER BY r.region_id NULLS LAST, s.supplier_id NULLS LAST;
```

**Результат виконання:**

![alt text](2/image-70.png)

![alt text](2/image-71.png)

**Завдання 4.2:** Реалізувати самоз'єднання (self-join) таблиці

```sql
SELECT
    e.employee_id,
    CONCAT(e.last_name, ' ', e.first_name) AS employee_name,
    e.title AS employee_title,
    e.reports_to AS manager_id,
    COALESCE(CONCAT(m.last_name, ' ', m.first_name), 'Без керівника (топ-рівень)') AS manager_name,
    m.title AS manager_title
FROM employees e
LEFT JOIN employees m ON e.reports_to = m.employee_id
ORDER BY e.employee_id;
```

**Результат виконання:**

![alt text](2/image-72.png)


**Завдання 4.3:** Створити запит з умовним з'єднанням (з додатковими умовами в ON)

```sql
SELECT
    p.product_id,
    p.product_name,
    p.unit_price AS catalog_price,
    COALESCE(SUM(oi.quantity), 0) AS delivered_units,
    COALESCE(SUM(oi.unit_price * oi.quantity * (1 - oi.discount)), 0)::DECIMAL(10,2) AS delivered_revenue
FROM products p
LEFT JOIN order_items oi ON p.product_id = oi.product_id
LEFT JOIN orders o
    ON oi.order_id = o.order_id
   AND o.order_status = 'delivered'
   AND o.order_date >= '2024-01-01'
   AND o.order_date < '2024-07-01'
GROUP BY p.product_id, p.product_name, p.unit_price
ORDER BY delivered_revenue DESC, p.product_id;
```

**Результат виконання:**

![alt text](2/image-73.png)

![alt text](2/image-74.png)

#### 5. Віконні функції

**Завдання 5.1:** Використати ROW_NUMBER(), RANK(), DENSE_RANK() для ранжування

```sql
SELECT
    product_id,
    product_name,
    unit_price,
    ROW_NUMBER() OVER (ORDER BY unit_price DESC, product_id) AS row_num,
    RANK() OVER (ORDER BY unit_price DESC) AS price_rank,
    DENSE_RANK() OVER (ORDER BY unit_price DESC) AS dense_price_rank
FROM products
ORDER BY unit_price DESC, product_id;
```

**Результат виконання:**

![alt text](2/image-75.png)

![alt text](2/image-76.png)

**Завдання 5.2:** Застосувати LAG(), LEAD() для порівняння з попередніми/наступними записами

```sql
WITH monthly_stats AS (
    SELECT
        DATE_TRUNC('month', o.order_date)::DATE AS month_start,
        TO_CHAR(o.order_date, 'YYYY-MM') AS year_month,
        SUM(oi.unit_price * oi.quantity * (1 - oi.discount))::DECIMAL(12,2) AS revenue
    FROM orders o
    JOIN order_items oi ON o.order_id = oi.order_id
    WHERE o.order_status = 'delivered'
    GROUP BY DATE_TRUNC('month', o.order_date)::DATE, TO_CHAR(o.order_date, 'YYYY-MM')
)
SELECT
    year_month,
    revenue,
    LAG(revenue) OVER (ORDER BY month_start) AS prev_month_revenue,
    LEAD(revenue) OVER (ORDER BY month_start) AS next_month_revenue,
    (revenue - LAG(revenue) OVER (ORDER BY month_start))::DECIMAL(12,2) AS diff_from_prev_month
FROM monthly_stats
ORDER BY month_start;
```

**Результат виконання:**

![alt text](2/image-77.png)

**Завдання 5.3:** Створити запити з PARTITION BY для аналізу в розрізах

```sql
SELECT
    c.category_name,
    p.product_name,
    p.unit_price,
    ROW_NUMBER() OVER (
        PARTITION BY p.category_id
        ORDER BY p.unit_price DESC, p.product_id
    ) AS rank_in_category,
    AVG(p.unit_price) OVER (
        PARTITION BY p.category_id
    )::DECIMAL(10,2) AS category_avg_price,
    (p.unit_price - AVG(p.unit_price) OVER (PARTITION BY p.category_id))::DECIMAL(10,2) AS diff_from_category_avg
FROM products p
JOIN categories c ON p.category_id = c.category_id
ORDER BY c.category_name, rank_in_category;
```

**Результат виконання:**

![alt text](2/image-78.png)

![alt text](2/image-79.png)

**Висновок:** Виконані запити демонструють, як засоби стандартного SQL у PostgreSQL поєднують цілісність даних, групування й аналітичні обчислення для вирішення практичних бізнес-задач інтернет-магазину — від контролю залишків і формування замовлень до аналізу продажів, динаміки виторгу та ефективності роботи.



## Висновки

**Самооцінка**: 4

**Обгрунтування**: Я вважаю що я заслуговую оцінку 4, тому що я виконав всі завдання з 1 по 2 рівні.
