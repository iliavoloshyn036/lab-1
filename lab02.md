# ЗВІТ ДО ЛАБОРАТОРНОЇ РОБОТИ № 2
## Створення складних SQL-запитів

**Виконав:** студент групи ІПЗ-33  
**Волошин Ілля**

---

## 1. Мета роботи

Набути практичних навичок створення складних SQL-запитів для аналізу даних, опанувати техніки з'єднання таблиць, використання агрегатних функцій, групування даних та написання підзапитів для розв'язання аналітичних завдань у реляційних базах даних.

## 2. Теоретичні відомості

**JOIN** використовується для об'єднання даних із пов'язаних таблиць за певною умовою. `INNER JOIN` повертає лише рядки, для яких знайдено відповідність в обох таблицях. `LEFT JOIN` повертає всі рядки лівої таблиці та відповідні рядки правої; якщо відповідності немає, поля правої таблиці містять `NULL`.

**Агрегатні функції** виконують обчислення над набором рядків: `COUNT` підраховує записи, `SUM` обчислює суму, `AVG` — середнє значення, `MIN` і `MAX` знаходять мінімальне та максимальне значення. `GROUP BY` об'єднує рядки в групи, а `HAVING` фільтрує вже сформовані групи.

**Підзапит** — це SQL-запит, вкладений в інший запит. Він може використовуватися у `WHERE` для фільтрації, у `SELECT` для обчислення додаткового поля, а також разом з `IN` та `EXISTS` для перевірки належності або існування записів.

## 3. Хід роботи (рівень 1)

Для виконання лабораторної роботи використовується навчальна база даних, створена під час лабораторної роботи № 1. Запити призначені для таблиць `products`, `categories`, `suppliers`, `customers`, `orders`, `order_items` та `regions`.

### 3.1. INNER JOIN — список товарів із назвами категорій та постачальників

```sql
SELECT p.product_name, c.category_name, s.company_name, p.unit_price
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
INNER JOIN suppliers s ON p.supplier_id = s.supplier_id
ORDER BY c.category_name, p.product_name;
```

Запит об'єднує товари з таблицями категорій і постачальників та виводить назву товару, категорію, постачальника й ціну.

### 3.2. LEFT JOIN — усі клієнти, включно з тими, хто не має замовлень

```sql
SELECT c.contact_name, c.customer_type, r.region_name,
       COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
LEFT JOIN regions r ON c.region_id = r.region_id
GROUP BY c.customer_id, c.contact_name, c.customer_type, r.region_name
ORDER BY order_count DESC;
```

`LEFT JOIN` зберігає у результаті всіх клієнтів. `COUNT` рахує кількість замовлень кожного клієнта.

### 3.3. Множинне з'єднання — детальна інформація про замовлення

```sql
SELECT o.order_id, o.order_date, cu.contact_name,
       p.product_name, c.category_name, s.company_name,
       oi.quantity, oi.unit_price
FROM orders o
JOIN customers cu ON o.customer_id = cu.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
JOIN categories c ON p.category_id = c.category_id
JOIN suppliers s ON p.supplier_id = s.supplier_id
ORDER BY o.order_date, o.order_id;
```

Запит об'єднує шість таблиць і показує замовлення, клієнта, товар, категорію, постачальника, кількість та ціну.

### 3.4. Кількість товарів у кожній категорії та середня ціна

```sql
SELECT c.category_name,
       COUNT(p.product_id) AS product_count,
       AVG(p.unit_price) AS avg_price,
       MIN(p.unit_price) AS min_price,
       MAX(p.unit_price) AS max_price
FROM categories c
LEFT JOIN products p ON c.category_id = p.category_id
GROUP BY c.category_id, c.category_name
ORDER BY product_count DESC;
```

Використано `COUNT`, `AVG`, `MIN` і `MAX`. Групування виконується за категорією; `LEFT JOIN` дозволяє показати також категорії без товарів.

### 3.5. Загальні продажі за регіонами

```sql
SELECT r.region_name,
       SUM(oi.quantity * oi.unit_price * (1 - COALESCE(oi.discount, 0))) AS total_sales
FROM regions r
JOIN customers cu ON cu.region_id = r.region_id
JOIN orders o ON o.customer_id = cu.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY r.region_id, r.region_name
HAVING SUM(oi.quantity * oi.unit_price * (1 - COALESCE(oi.discount, 0))) > 0
ORDER BY total_sales DESC;
```

`SUM` обчислює суму продажів з урахуванням знижки, `GROUP BY` групує результат за регіонами, а `HAVING` залишає групи з додатною сумою.

### 3.6. Постачальники, які мають більше двох товарів

```sql
SELECT s.company_name,
       COUNT(p.product_id) AS product_count
FROM suppliers s
JOIN products p ON p.supplier_id = s.supplier_id
GROUP BY s.supplier_id, s.company_name
HAVING COUNT(p.product_id) > 2
ORDER BY product_count DESC;
```

Запит групує товари за постачальниками та за допомогою `HAVING` залишає тих, у кого більше двох товарів.

### 3.7. Товари з ціною вищою за середню у своїй категорії

```sql
SELECT p.product_name, p.unit_price, c.category_name
FROM products p
JOIN categories c ON p.category_id = c.category_id
WHERE p.unit_price > (
    SELECT AVG(p2.unit_price)
    FROM products p2
    WHERE p2.category_id = p.category_id
)
ORDER BY c.category_name, p.unit_price DESC;
```

Корельований підзапит обчислює середню ціну для категорії поточного товару. Зовнішній запит залишає товари, ціна яких вища за це середнє значення.

### 3.8. Клієнти, які мали замовлення у 2024 році (IN)

```sql
SELECT c.customer_id, c.contact_name
FROM customers c
WHERE c.customer_id IN (
    SELECT o.customer_id
    FROM orders o
    WHERE o.order_date >= DATE '2024-01-01'
      AND o.order_date < DATE '2025-01-01'
)
ORDER BY c.contact_name;
```

Підзапит повертає ідентифікатори клієнтів із замовленнями у 2024 році. Оператор `IN` перевіряє, чи входить ідентифікатор клієнта до цього списку.

### 3.9. Список товарів із загальною кількістю проданих одиниць

```sql
SELECT p.product_id, p.product_name,
       COALESCE((
           SELECT SUM(oi.quantity)
           FROM order_items oi
           WHERE oi.product_id = p.product_id
       ), 0) AS total_units_sold
FROM products p
ORDER BY total_units_sold DESC, p.product_name;
```

Скалярний корельований підзапит у `SELECT` підраховує продану кількість одиниць для кожного товару. `COALESCE` замінює `NULL` на 0.

### 3.10. EXISTS — клієнти, які мають хоча б одне замовлення

```sql
SELECT c.customer_id, c.contact_name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
)
ORDER BY c.contact_name;
```

`EXISTS` перевіряє наявність хоча б одного пов'язаного замовлення. До результату потрапляють лише клієнти, для яких така перевірка істинна.

## 4. Контрольні запитання

**1. У чому різниця між INNER JOIN та LEFT JOIN?**

`INNER JOIN` повертає лише записи, для яких є відповідність в обох таблицях. `LEFT JOIN` повертає всі записи лівої таблиці, навіть якщо відповідного запису в правій таблиці немає; у такому випадку значення правої таблиці дорівнюють `NULL`.

**2. Для чого використовуються GROUP BY та HAVING?**

`GROUP BY` об'єднує рядки з однаковими значеннями в групи та дає змогу застосовувати агрегатні функції. `HAVING` фільтрує сформовані групи за умовами, зокрема за результатами агрегатних функцій.

**3. Чим WHERE відрізняється від HAVING?**

`WHERE` відбирає окремі рядки до групування і не використовується для фільтрації за результатом агрегатної функції. `HAVING` застосовується після `GROUP BY` та фільтрує групи.

**4. Що таке корельований підзапит?**

Це підзапит, який використовує значення з зовнішнього запиту. Через таку залежність він логічно обчислюється для кожного рядка зовнішнього запиту.

**5. У чому різниця між GROUP BY та PARTITION BY?**

`GROUP BY` об'єднує рядки й повертає один рядок на групу. `PARTITION BY` у віконній функції розділяє рядки на групи для обчислень, але зберігає окремі рядки результату.

**6. Для чого використовуються IN та EXISTS?**

`IN` перевіряє, чи належить значення до набору значень, повернутого підзапитом. `EXISTS` перевіряє, чи повертає підзапит хоча б один рядок.

**7. Що робить COALESCE()?**

`COALESCE()` повертає перше значення, яке не є `NULL`. Функцію використовують для підстановки запасного значення, наприклад нуля.

## 5. Висновок

Під час виконання лабораторної роботи було розглянуто та застосовано складніші можливості SQL. Створено запити з `INNER JOIN`, `LEFT JOIN` і множинними з'єднаннями таблиць, використано агрегатні функції `COUNT`, `SUM`, `AVG`, `MIN` та `MAX`, групування `GROUP BY` і фільтрацію `HAVING`. Також реалізовано підзапити у `WHERE` та `SELECT` і перевірки за допомогою `IN` та `EXISTS`. Отримані навички дають змогу об'єднувати дані з різних таблиць і виконувати базовий аналітичний пошук у реляційній базі даних.
