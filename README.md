# Звіт з лабораторної роботи №3. Модифікація даних та транзакції

Виконав: Чаркін Дмитро Олександрович  
Група: __________  
Викладач: Поночевний О.С.  
Варіант: Система управління бібліотекою

## Мета роботи

Набути практичних навичок безпечної модифікації даних, роботи з транзакціями, обмеженнями цілісності та каскадними операціями в PostgreSQL.

## Виконання роботи

Середовище: PostgreSQL, SQL Shell (psql), порт 1111.

### Рівень 1. Базові операції модифікації

#### Крок 1. Створення структури бази даних

Створено базу library_lab3 та чотири таблиці. Первинні ключі забезпечують унікальність, зовнішні ключі — зв’язки, CHECK — допустимі значення.

```sql
CREATE DATABASE library_lab3;
\c library_lab3
CREATE TABLE authors (
    author_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    birth_year INTEGER CHECK (birth_year >= 1000 AND birth_year <= EXTRACT(YEAR FROM CURRENT_DATE)),
    country VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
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
    FOREIGN KEY (author_id) REFERENCES authors(author_id) ON DELETE RESTRICT,
    CHECK (available_copies <= total_copies)
CREATE TABLE readers (
    reader_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20),
    library_card_number VARCHAR(20) UNIQUE NOT NULL,
    registration_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(20) DEFAULT 'Active' CHECK (status IN ('Active', 'Blocked', 'Inactive'))
CREATE TABLE lendings (
    lending_id SERIAL PRIMARY KEY,
    book_id INTEGER NOT NULL,
    reader_id INTEGER NOT NULL,
    lending_date DATE DEFAULT CURRENT_DATE,
    due_date DATE NOT NULL,
    return_date DATE,
    FOREIGN KEY (book_id) REFERENCES books(book_id) ON DELETE RESTRICT,
    FOREIGN KEY (reader_id) REFERENCES readers(reader_id) ON DELETE RESTRICT,
    CHECK (due_date > lending_date),
    CHECK (return_date IS NULL OR return_date >= lending_date)
\dt
```

**Очікуваний результат.** Чотири таблиці в базі library_lab3.

**Фактичний результат.** Створено таблиці authors, books, readers, lendings.

![Результат виконання 1](screenshots/01.png)

*Рисунок 1 – Створення структури бази даних*

#### Крок 2. Додавання тестових даних

Додано авторів, книги та читачів.

```sql
INSERT INTO authors (first_name, last_name, birth_year, country)
VALUES
    ('Тарас', 'Шевченко', 1814, 'Україна'),
    ('Іван', 'Франко', 1856, 'Україна'),
    ('Леся', 'Українка', 1871, 'Україна'),
    ('Михайло', 'Коцюбинський', 1864, 'Україна'),
    ('Панас', 'Мирний', 1849, 'Україна');
INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies)
VALUES
    ('978-966-03-4561-2', 'Кобзар', 1, 1840, 'Поезія', 10, 8),
    ('978-966-03-4562-9', 'Захар Беркут', 2, 1883, 'Історична проза', 5, 4),
    ('978-966-03-4563-6', 'Лісова пісня', 3, 1911, 'Драма', 7, 7),
    ('978-966-03-4564-3', 'Тіні забутих предків', 4, 1911, 'Повість', 6, 5),
    ('978-966-03-4565-0', 'Хіба ревуть воли, як ясла повні', 5, 1880, 'Повість', 4, 4);
INSERT INTO readers (first_name, last_name, email, phone, library_card_number)
VALUES
    ('Олена', 'Петренко', 'olena.petrenko@email.com', '+380501234567', 'LIB-2024-001'),
    ('Андрій', 'Коваленко', 'andrii.kovalenko@email.com', '+380502345678', 'LIB-2024-002'),
    ('Марія', 'Сидоренко', 'maria.sydorenko@email.com', '+380503456789', 'LIB-2024-003'),
    ('Іван', 'Мельник', 'ivan.melnyk@email.com', '+380504567890', 'LIB-2024-004');
SELECT * FROM authors;
SELECT book_id, title, author_id, total_copies, available_copies FROM books;
SELECT reader_id, first_name, last_name, library_card_number, status FROM readers;
```

**Очікуваний результат.** 5 авторів, 5 книг і 4 читачі.

**Фактичний результат.** Додано 5 авторів, 5 книг і 4 читачів.

![Результат виконання 2](screenshots/02.png)

*Рисунок 2 – Додавання тестових даних*

![Результат виконання 3](screenshots/03.png)

*Рисунок 3 – Додавання тестових даних*

#### Крок 3. Безпечне оновлення записів

Перед оновленням перевірено кількість доступних примірників. Умова WHERE обмежує зміну одним записом.

```sql
SELECT book_id, title, available_copies FROM books WHERE book_id = 1;
UPDATE books SET available_copies = available_copies - 1
WHERE book_id = 1 AND available_copies > 0;
SELECT book_id, title, available_copies FROM books WHERE book_id = 1;
```

**Очікуваний результат.** Зменшення залишку з 8 до 7.

**Фактичний результат.** Кобзар: 8 → 7 примірників. UPDATE 1.

![Результат виконання 4](screenshots/04.png)

*Рисунок 4 – Безпечне оновлення записів*

#### Крок 4. Операції з транзакціями

Видачу книги та зменшення кількості примірників об’єднано в транзакцію.

```sql
BEGIN;
INSERT INTO lendings (book_id, reader_id, due_date)
VALUES (1, 1, CURRENT_DATE + INTERVAL '14 days');
UPDATE books SET available_copies = available_copies - 1
WHERE book_id = 1 AND available_copies > 0;
SELECT * FROM lendings WHERE lending_id = 1;
SELECT title, available_copies FROM books WHERE book_id = 1;
COMMIT;
```

**Очікуваний результат.** Видача на 14 днів, залишок 6.

**Фактичний результат.** Видача №1: 12.12.2026, термін повернення 26.12.2026. Залишилось 6 примірників.

![Результат виконання 5](screenshots/05.png)

*Рисунок 5 – Операції з транзакціями*

#### Крок 5. Демонстрація ROLLBACK

Спроба видалити автора, на якого посилається книга, викликала помилку зовнішнього ключа.

```sql
BEGIN;
UPDATE books SET available_copies = 3 WHERE book_id = 1;
DELETE FROM authors WHERE author_id = 1;
ROLLBACK;
SELECT * FROM authors WHERE author_id = 1;
SELECT title, available_copies FROM books WHERE book_id = 1;
```

**Очікуваний результат.** Помилка зовнішнього ключа та відновлення залишку до 6.

**Фактичний результат.** Автор залишився, кількість примірників відновилася до 6.

![Результат виконання 6](screenshots/06.png)

*Рисунок 6 – Демонстрація ROLLBACK*

#### Крок 6. Безпечне видалення

Читача Івана Мельника переведено в неактивний стан. Видалено лише читача без записів про видачу.

```sql
UPDATE readers SET status = 'Inactive' WHERE reader_id = 4;
SELECT reader_id, first_name, last_name, status FROM readers
WHERE status = 'Inactive' AND reader_id NOT IN (SELECT reader_id FROM lendings);
DELETE FROM readers WHERE status = 'Inactive'
AND reader_id NOT IN (SELECT reader_id FROM lendings);
SELECT reader_id, first_name, last_name, status FROM readers;
```

**Очікуваний результат.** Видалення одного неактивного читача.

**Фактичний результат.** DELETE 1. Залишилось три активних читачі.

![Результат виконання 7](screenshots/07.png)

*Рисунок 7 – Безпечне видалення*

### Рівень 2. Розширена функціональність

#### Крок 1. Додавання нових таблиць

Створено таблиці бронювань та журналу змін. Для книг у бронюваннях застосовано каскадне оновлення та видалення.

```sql
CREATE TABLE reservations (
    reservation_id SERIAL PRIMARY KEY,
    book_id INTEGER NOT NULL,
    reader_id INTEGER NOT NULL,
    reservation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expiration_date TIMESTAMP NOT NULL,
    status VARCHAR(20) DEFAULT 'Active' CHECK (status IN ('Active', 'Fulfilled', 'Cancelled', 'Expired')),
    FOREIGN KEY (book_id) REFERENCES books(book_id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (reader_id) REFERENCES readers(reader_id) ON DELETE CASCADE
CREATE TABLE audit_log (
    log_id SERIAL PRIMARY KEY,
    table_name VARCHAR(50) NOT NULL,
    operation VARCHAR(10) NOT NULL,
    record_id INTEGER NOT NULL,
    old_data JSONB,
    new_data JSONB,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    changed_by VARCHAR(100) DEFAULT CURRENT_USER
);
INSERT INTO reservations (book_id, reader_id, expiration_date)
VALUES (1, 2, CURRENT_TIMESTAMP + INTERVAL '7 days');
\dt
SELECT reservation_id, book_id, reader_id, status FROM reservations;
```

**Очікуваний результат.** Шість таблиць і активне бронювання.

**Фактичний результат.** У базі шість таблиць. Бронювання №1 має статус Active.

![Результат виконання 8](screenshots/08.png)

*Рисунок 8 – Додавання нових таблиць*

#### Крок 2. Складні транзакції

Книгу повернуто та видано наступному читачеві за бронюванням.

```sql
BEGIN;
UPDATE lendings SET return_date = CURRENT_DATE
WHERE lending_id = 1 AND return_date IS NULL;
UPDATE books SET available_copies = available_copies + 1 WHERE book_id = 1;
INSERT INTO lendings (book_id, reader_id, due_date)
VALUES (1, 2, CURRENT_DATE + INTERVAL '14 days');
UPDATE books SET available_copies = available_copies - 1
WHERE book_id = 1 AND available_copies > 0;
UPDATE reservations SET status = 'Fulfilled'
WHERE reservation_id = 1 AND status = 'Active';
COMMIT;
SELECT * FROM lendings;
SELECT title, available_copies FROM books WHERE book_id = 1;
SELECT reservation_id, reader_id, status FROM reservations;
```

**Очікуваний результат.** Повернення та повторна видача, статус Fulfilled.

**Фактичний результат.** Перша видача закрита, друга активна. Бронювання Fulfilled, доступно 6 примірників.

![Результат виконання 9](screenshots/09.png)

*Рисунок 9 – Складні транзакції*

#### Крок 3. Використання SAVEPOINT

Створено точку збереження після додавання автора. Помилка дублювання ISBN спричинила частковий відкат.

```sql
BEGIN;
INSERT INTO authors (first_name, last_name, birth_year, country)
VALUES ('Ольга', 'Кобилянська', 1863, 'Україна');
SAVEPOINT after_author;
INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies)
VALUES ('978-966-03-4566-7', 'Земля', 6, 1902, 'Роман', 3, 3);
INSERT INTO books (isbn, title, author_id, publication_year, genre)
VALUES ('978-966-03-4566-7', 'Інша книга', 6, 1905, 'Роман');
ROLLBACK TO SAVEPOINT after_author;
INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies)
VALUES ('978-966-03-4567-4', 'Земля', 6, 1902, 'Роман', 3, 3);
COMMIT;
SELECT * FROM authors WHERE author_id = 6;
SELECT book_id, isbn, title, author_id FROM books WHERE author_id = 6;
```

**Очікуваний результат.** Частковий відкат зі збереженням автора.

**Фактичний результат.** Автор №6 збережений, книга Земля отримала book_id = 8.

![Результат виконання 10](screenshots/10.png)

*Рисунок 10 – Використання SAVEPOINT*

#### Крок 4. Каскадні операції

Перевірено автоматичну зміну зовнішнього ключа та видалення пов’язаного бронювання.

```sql
INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies)
VALUES ('978-966-00-0000-0', 'Тестова книга', 6, 2000, 'Тест', 1, 1);
INSERT INTO reservations (book_id, reader_id, expiration_date)
VALUES (9, 1, CURRENT_TIMESTAMP + INTERVAL '7 days');
SELECT b.book_id, b.title, r.reservation_id FROM books b
JOIN reservations r ON b.book_id = r.book_id WHERE b.book_id = 9;
UPDATE books SET book_id = 100 WHERE book_id = 9;
SELECT reservation_id, book_id, reader_id FROM reservations WHERE book_id = 100;
DELETE FROM books WHERE book_id = 100;
SELECT * FROM reservations WHERE book_id = 100;
```

**Очікуваний результат.** Автоматичне оновлення та видалення бронювання.

**Фактичний результат.** Ідентифікатор у бронюванні змінився на 100. Після видалення книги бронювання відсутнє.

![Результат виконання 11](screenshots/11.png)

*Рисунок 11 – Каскадні операції*

#### Крок 5. Тригери для аудиту

Створено функцію та тригер для журналювання INSERT, UPDATE, DELETE. Практично перевірено UPDATE.

```sql
CREATE OR REPLACE FUNCTION log_books_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (table_name, operation, record_id, new_data)
        VALUES ('books', 'INSERT', NEW.book_id, to_jsonb(NEW));
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_data, new_data)
        VALUES ('books', 'UPDATE', NEW.book_id, to_jsonb(OLD), to_jsonb(NEW));
    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_data)
        VALUES ('books', 'DELETE', OLD.book_id, to_jsonb(OLD));
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;
CREATE TRIGGER books_audit_trigger
AFTER INSERT OR UPDATE OR DELETE ON books
FOR EACH ROW
EXECUTE FUNCTION log_books_changes();
UPDATE books SET available_copies = available_copies + 1 WHERE book_id = 1;
SELECT log_id, operation, record_id, new_data->>'title' AS title,
old_data->>'available_copies' AS old_copies,
new_data->>'available_copies' AS new_copies FROM audit_log ORDER BY log_id;
```

**Очікуваний результат.** Запис аудиту про зміну з 6 до 7.

**Фактичний результат.** У журналі запис UPDATE: Кобзар, старе значення 6, нове 7.

![Результат виконання 12](screenshots/12.png)

*Рисунок 12 – Тригери для аудиту*

#### Крок 6. Блокування записів

У двох сесіях виконано однаковий запит FOR UPDATE. Друга сесія очікувала завершення першої.

```sql
BEGIN;
SELECT book_id, title, available_copies FROM books
WHERE book_id = 1 FOR UPDATE;
-- Після запуску такого самого запиту в другій сесії:
COMMIT;
-- Після отримання результату в другій сесії:
COMMIT;
```

**Очікуваний результат.** Друга транзакція очікує завершення першої.

**Фактичний результат.** Обидві транзакції завершено. Кількість примірників не змінювалася (7).

![Результат виконання 13](screenshots/13.png)

*Рисунок 13 – Блокування записів*

![Результат виконання 14](screenshots/14.png)

*Рисунок 14 – Блокування записів*

## Висновок

Під час лабораторної роботи я створив базу даних бібліотеки та навчився додавати, оновлювати й видаляти записи. Перевірив роботу транзакцій COMMIT, ROLLBACK і SAVEPOINT, каскадних операцій, тригера аудиту та блокування записів у двох сесіях PostgreSQL.
