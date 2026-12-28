from pathlib import Path

content = r"""# ЗВІТ
## до лабораторної роботи № 3
### «Модифікація даних та транзакції»

**Виконав:** студент групи ІПЗ-33  
**Волошин Ілля**

---

## 1. Мета роботи

Здобути практичні навички безпечної модифікації даних у реляційних базах даних, опанувати механізми транзакцій для забезпечення цілісності даних, навчитися працювати з обмеженнями цілісності та каскадними операціями при зміні взаємопов'язаних записів.

## 2. Завдання роботи

Виконати завдання рівня 1:
1. Створити структуру бази даних бібліотеки з обмеженнями цілісності.
2. Додати тестові записи до таблиць.
3. Виконати безпечне оновлення записів з використанням `WHERE`.
4. Здійснити операції видалення з урахуванням зовнішніх ключів.
5. Використати транзакції для групування операцій.
6. Продемонструвати роботу `ROLLBACK` при помилці.

## 3. Хід роботи

### 3.1. Створення структури бази даних

Для роботи створено базу даних бібліотеки, яка містить чотири таблиці: `authors` (автори), `books` (книги), `readers` (читачі), `lendings` (видачі книг).

```sql
CREATE TABLE authors (
    author_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    birth_year INTEGER CHECK (
        birth_year >= 1000
        AND birth_year <= EXTRACT(YEAR FROM CURRENT_DATE)
    ),
    country VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    isbn VARCHAR(17) UNIQUE NOT NULL,
    title VARCHAR(200) NOT NULL,
    author_id INTEGER NOT NULL,
    publication_year INTEGER CHECK (publication_year >= 1450),
    genre VARCHAR(50),
    total_copies INTEGER DEFAULT 1 CHECK (total_copies >= 0),
    available_copies INTEGER DEFAULT 1 CHECK (available_copies >= 0),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (author_id)
        REFERENCES authors(author_id)
        ON DELETE RESTRICT,
    CHECK (available_copies <= total_copies)
);

CREATE TABLE readers (
    reader_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20),
    library_card_number VARCHAR(20) UNIQUE NOT NULL,
    registration_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(20) DEFAULT 'Active'
        CHECK (status IN ('Active', 'Blocked', 'Inactive'))
);

CREATE TABLE lendings (
    lending_id SERIAL PRIMARY KEY,
    book_id INTEGER NOT NULL,
    reader_id INTEGER NOT NULL,
    lending_date DATE DEFAULT CURRENT_DATE,
    due_date DATE NOT NULL,
    return_date DATE,
    FOREIGN KEY (book_id)
        REFERENCES books(book_id)
        ON DELETE RESTRICT,
    FOREIGN KEY (reader_id)
        REFERENCES readers(reader_id)
        ON DELETE RESTRICT,
    CHECK (due_date > lending_date),
    CHECK (return_date IS NULL OR return_date >= lending_date)
);
```

У таблиц визначено первинні ключі. Для зв'язків між книгами й авторами, а також видачами, книгами й читачами використано зовнішні ключі. Обмеження `NOT NULL`, `UNIQUE` та `CHECK` не дозволяють додавати некоректні або дубльовані дані.

### 3.2. Додавання тестових даних

Додано тестові записи про авторів, книги та читачів.

```sql
INSERT INTO authors (first_name, last_name, birth_year, country)
VALUES
    ('Тарас', 'Шевченко', 1814, 'Україна'),
    ('Іван', 'Франко', 1856, 'Україна'),
    ('Леся', 'Українка', 1871, 'Україна'),
    ('Михайло', 'Коцюбинський', 1864, 'Україна'),
    ('Панас', 'Мирний', 1849, 'Україна');

INSERT INTO books
    (isbn, title, author_id, publication_year, genre,
     total_copies, available_copies)
VALUES
    ('978-966-03-4561-2', 'Кобзар', 1, 1840, 'Поезія', 10, 8),
    ('978-966-03-4562-9', 'Захар Беркут', 2, 1883, 'Історична проза', 5, 4),
    ('978-966-03-4563-6', 'Лісова пісня', 3, 1911, 'Драма', 7, 7),
    ('978-966-03-4564-3', 'Тіні забутих предків', 4, 1911, 'Повість', 6, 5),
    ('978-966-03-4565-0', 'Хіба ревуть воли, як ясла повні', 5, 1880, 'Повість', 4, 4);

INSERT INTO readers
    (first_name, last_name, email, phone, library_card_number)
VALUES
    ('Олена', 'Петренко', 'olena.petrenko@email.com',
     '+380501234567', 'LIB-2024-001'),
    ('Андрій', 'Коваленко', 'andrii.kovalenko@email.com',
     '+380502345678', 'LIB-2024-002'),
    ('Марія', 'Сидоренко', 'maria.sydorenko@email.com',
     '+380503456789', 'LIB-2024-003'),
    ('Іван', 'Мельник', 'ivan.melnyk@email.com',
     '+380504567890', 'LIB-2024-004');
```

Перевірка доданих даних:

```sql
SELECT * FROM authors;
SELECT * FROM books;
SELECT * FROM readers;
```

### 3.3. Безпечне оновлення записів

Перед зміною кількості доступних примірників перевірено потрібний запис за допомогою `SELECT`. Після цього виконано `UPDATE` з умовою `WHERE`.

```sql
SELECT book_id, title, available_copies
FROM books
WHERE book_id = 1;

UPDATE books
SET available_copies = available_copies - 1
WHERE book_id = 1
  AND available_copies > 0
RETURNING book_id, title, available_copies;
```

Умова `available_copies > 0` не дозволяє зменшити кількість доступних примірників нижче нуля.

### 3.4. Виконання транзакції

Видачу книги оформлено як транзакцію. Спочатку перевіряється наявність доступного примірника та активність читача. Далі створюється запис про видачу й оновлюється кількість доступних книг.

```sql
BEGIN;

DO $$
DECLARE
    v_book_id INTEGER := 1;
    v_reader_id INTEGER := 1;
BEGIN
    IF NOT EXISTS (
        SELECT 1
        FROM books
        WHERE book_id = v_book_id
          AND available_copies > 0
    ) THEN
        RAISE EXCEPTION 'Немає доступних примірників книги';
    END IF;

    IF NOT EXISTS (
        SELECT 1
        FROM readers
        WHERE reader_id = v_reader_id
          AND status = 'Active'
    ) THEN
        RAISE EXCEPTION 'Читач неактивний або не існує';
    END IF;

    INSERT INTO lendings (book_id, reader_id, due_date)
    VALUES (v_book_id, v_reader_id, CURRENT_DATE + 14);

    UPDATE books
    SET available_copies = available_copies - 1
    WHERE book_id = v_book_id;
END $$;

COMMIT;
```

Обидві операції виконуються в межах однієї транзакції. Команда `COMMIT` підтверджує зміни.

Перевірка результату:

```sql
SELECT * FROM lendings;
SELECT book_id, title, available_copies
FROM books
WHERE book_id = 1;
```

### 3.5. Демонстрація ROLLBACK

Для демонстрації відкату виконано спробу видалити автора, на якого посилаються записи в таблиці `books`. Зовнішній ключ із правилом `ON DELETE RESTRICT` не дозволяє таке видалення.

```sql
BEGIN;

DELETE FROM authors
WHERE author_id = 1;

-- Якщо видалення викликало помилку через FOREIGN KEY:
ROLLBACK;
```

Після відкату перевірено, що запис автора залишився в таблиці:

```sql
SELECT *
FROM authors
WHERE author_id = 1;
```

У PostgreSQL після помилки всередині транзакції її потрібно завершити командою `ROLLBACK`. Це скасовує незбережені зміни.

### 3.6. Безпечне видалення записів

Перед видаленням перевірено читачів зі статусом `Inactive`, які не мають неповернених книг. Після перевірки виконано видалення з тією самою умовою.

```sql
SELECT *
FROM readers
WHERE status = 'Inactive'
  AND reader_id NOT IN (
      SELECT reader_id
      FROM lendings
      WHERE return_date IS NULL
  );

DELETE FROM readers
WHERE status = 'Inactive'
  AND reader_id NOT IN (
      SELECT reader_id
      FROM lendings
      WHERE return_date IS NULL
  )
RETURNING reader_id, first_name, last_name;
```

Використання `WHERE` обмежує видалення лише потрібними записами. Зовнішні ключі також захищають таблиці від видалення читачів, на яких є посилання у видачах.

## 4. Відповіді на контрольні запитання

**1. У чому полягає різниця між операторами INSERT, UPDATE та DELETE? Які обмеження необхідно враховувати при їх використанні?**

`INSERT` додає нові записи до таблиці, `UPDATE` змінює значення в наявних записах, а `DELETE` видаляє записи. Під час їх використання потрібно враховувати первинні та зовнішні ключі, унікальність, обмеження `NOT NULL` і `CHECK`. Для `UPDATE` та `DELETE` важливо правильно задавати умову `WHERE`.

**2. Чому використання умови WHERE є критично важливим в операціях UPDATE та DELETE? Які наслідки можуть бути від її пропуску?**

`WHERE` визначає, які саме записи потрібно змінити або видалити. Якщо пропустити цю умову, `UPDATE` змінить усі рядки таблиці, а `DELETE` видалить усі рядки. Це може призвести до втрати або пошкодження даних.

**3. Що таке транзакція та які властивості ACID вона забезпечує?**

Транзакція — це група операцій, яка виконується як єдине ціле. ACID включає:
- **Atomicity (атомарність):** усі операції виконуються повністю або скасовуються.
- **Consistency (узгодженість):** після транзакції дані відповідають обмеженням бази.
- **Isolation (ізольованість):** паралельні транзакції не повинні некоректно впливати одна на одну.
- **Durability (довговічність):** підтверджені зміни зберігаються.

Наприклад, під час видачі книги потрібно одночасно створити запис у `lendings` і зменшити кількість доступних примірників. Транзакція не дозволяє зберегти лише одну з цих змін.

**4. Яка різниця між командами COMMIT та ROLLBACK?**

`COMMIT` підтверджує зміни транзакції та зберігає їх у базі даних. `ROLLBACK` скасовує зміни поточної незавершеної транзакції. `COMMIT` використовують, коли операції завершилися успішно, а `ROLLBACK` — якщо виникла помилка або потрібно скасувати зміни.

**5. Що таке точки збереження SAVEPOINT і як вони дозволяють керувати транзакціями гнучкіше?**

`SAVEPOINT` створює проміжну точку всередині транзакції. Команда `ROLLBACK TO SAVEPOINT` повертає транзакцію до цієї точки, не скасовуючи всі попередні операції. Це дає змогу відкотити лише частину змін.

**6. Які типи обмежень цілісності ви знаєте?**

- `PRIMARY KEY` — унікально ідентифікує запис.
- `FOREIGN KEY` — забезпечує зв'язок між таблицями.
- `UNIQUE` — забороняє дублювання значень.
- `NOT NULL` — забороняє порожні значення `NULL`.
- `CHECK` — перевіряє значення за заданою умовою.

**7. Що таке каскадні операції та які варіанти їх поведінки існують?**

Каскадні операції визначають, що відбувається із залежними записами під час зміни або видалення батьківського запису. Основні варіанти: `ON DELETE CASCADE` — видаляє залежні записи; `ON UPDATE CASCADE` — оновлює зовнішні ключі; `ON DELETE SET NULL` — встановлює `NULL`; `ON DELETE SET DEFAULT` — встановлює значення за замовчуванням; `ON DELETE RESTRICT` — забороняє видалення, якщо є залежні записи.

**8. Яку роль відіграють тригери в забезпеченні цілісності даних та автоматизації операцій?**

Тригери автоматично запускають задану функцію у відповідь на `INSERT`, `UPDATE` або `DELETE`. Їх можна використовувати для запису історії змін, перевірки даних або автоматичного оновлення пов'язаних значень.

**9. Чому необхідно використовувати блокування записів при паралельному доступі?**

Блокування допомагають уникнути конфліктів, коли кілька користувачів одночасно змінюють один запис. Без них можуть виникати втрачені оновлення та інші проблеми узгодженості. У PostgreSQL для блокування рядків під час зміни можна використовувати `SELECT ... FOR UPDATE`.

**10. Як рівні ізоляції транзакцій впливають на можливі аномалії при паралельному виконанні операцій?**

Рівень ізоляції визначає, які зміни інших транзакцій може бачити поточна транзакція та які аномалії читання можливі. SQL визначає рівні `READ UNCOMMITTED`, `READ COMMITTED`, `REPEATABLE READ` і `SERIALIZABLE`. У PostgreSQL `READ UNCOMMITTED` працює як `READ COMMITTED`. `SERIALIZABLE` забезпечує найсуворішу ізоляцію, але може вимагати повторного запуску транзакції у разі конфлікту.

## 5. Висновок

Під час лабораторної роботи розглянуто створення структури бази даних бібліотеки та використання обмежень цілісності. Було підготовлено SQL-команди для додавання, оновлення й видалення записів. Також розглянуто виконання транзакцій за допомогою `BEGIN`, `COMMIT` і `ROLLBACK`. Отримані знання дають змогу безпечніше змінювати дані та підтримувати узгодженість реляційної бази даних.
"""

path = Path("/mnt/data/lab03-report-voloshyn-illia.md")
path.write_text(content, encoding="utf-8")
print(f"Створено файл: {path} ({path.stat().st_size} байт)")