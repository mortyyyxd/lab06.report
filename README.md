# Лабораторна робота №06
## Робота з СУБД MongoDB та реалізація операцій

**Виконав:** Пахольчук Максим, група ІПЗ-33
**Рівень виконання:** 3

---

## 0. Середовище

| Компонент | Версія / параметри |
|---|---|
| MongoDB Server (Community) | 8.3.18, Ubuntu 24.04 |
| MongoDB Shell (`mongosh`) | 2.14.4 |
| MongoDB Database Tools | 100.13.0 (`mongodump`, `mongorestore`, `mongoexport`, `mongoimport`) |
| Топологія | **replica set `rs0` з 3 вузлів**: `127.0.0.1:27017` (priority 2), `:27018`, `:27019` |
| Порівняння з SQL | PostgreSQL 16.16 |

Усі приклади нижче виконувалися в `mongosh` у базі `library` на реплікаційному наборі (це потрібно для транзакцій у системі версіонування та для завдання з реплікації). Підключення:

```bash
mongosh "mongodb://127.0.0.1:27017,127.0.0.1:27018,127.0.0.1:27019/library?replicaSet=rs0"
```

---

# Рівень 1

## 1. Встановлення та запуск

Сервер встановлено із збірки пакета `mongodb` (conda-forge), `mongosh` — через `npm install -g mongosh`, Database Tools входять до окремого пакета. Для встановлення на «чистій» машині використовується офіційна інструкція (Linux: репозиторій `repo.mongodb.org`, пакет `mongodb-org`; Windows/macOS: інсталятор або Homebrew). Графічний клієнт MongoDB Compass підключається до тієї ж адреси `mongodb://localhost:27017` і в цій роботі не використовувався — усі дії виконано в `mongosh`.

Запуск трьох вузлів і ініціалізація набору реплік:

```bash
for p in 27017 27018 27019; do
  mongod --replSet rs0 --dbpath /tmp/mdb/$p --port $p --bind_ip 127.0.0.1 --fork --logpath /tmp/mdb/$p.log
done
mongosh --port 27017 --eval 'rs.initiate({_id:"rs0", members:[
  {_id:0, host:"127.0.0.1:27017", priority:2},
  {_id:1, host:"127.0.0.1:27018"}, {_id:2, host:"127.0.0.1:27019"}]})'
```

```
127.0.0.1:27017 PRIMARY
127.0.0.1:27018 SECONDARY
127.0.0.1:27019 SECONDARY
```

## 2. База даних `library` і колекції

```js
use library
db.createCollection("books", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["title", "author", "publication_year"],
    properties: {
      title: { bsonType: "string" }, author: { bsonType: "string" },
      publication_year: { bsonType: "int", minimum: 1000 },
      pages: { bsonType: "int", minimum: 1 },
      genres: { bsonType: "array", items: { bsonType: "string" } },
      available: { bsonType: "bool" } } } }
});
db.createCollection("authors");
db.createCollection("users");
```

```
[ 'books', 'authors', 'users' ]
```

## 3. Наповнення колекцій (по 10 документів)

Використано різні структури:

- **books** — масив рядків `genres`, масив вкладених документів `ratings: [{user, score, date}]` (додаються на кроці CRUD), поля різних типів (рядок, число, boolean);
- **authors** — вкладений документ `birthplace: {village | town, region}` (різні поля в різних документів), масив `pen_names` (є не в усіх);
- **users** — вкладені документи `address: {city, country}` та `preferences: {favorite_genres: [...], notifications}`, масив `borrowed_books`, дата `registration_date`.

```js
db.authors.insertMany([
  { name: "Тарас Шевченко", birth_year: 1814, death_year: 1861, nationality: "український",
    biography: "Найвідоміший український поет, письменник, художник",
    birthplace: { village: "Моринці", region: "Київська губернія" }, pen_names: [] },
  { name: "Леся Українка", birth_year: 1871, death_year: 1913, nationality: "український",
    biography: "Видатна українська письменниця, поетеса",
    birthplace: { town: "Звягель", region: "Волинська губернія" }, pen_names: ["Лариса Косач"] },
  { name: "Іван Франко", birth_year: 1856, death_year: 1916, /* ... */ pen_names: ["Мирон", "Джеджалик"] },
  // ... Михайло Коцюбинський, Панас Мирний, Григорій Квітка-Основ'яненко, Василь Стефаник,
  // Ольга Кобилянська, Іван Нечуй-Левицький, Марко Вовчок (разом 10 авторів)
]);

db.books.insertMany([
  { title: "Кобзар", author: "Тарас Шевченко", publication_year: 1840, pages: 238,
    isbn: "978-966-03-4421-6", genres: ["поезія", "романтизм"], available: true,
    description: "Збірка віршів Тараса Шевченка" },
  { title: "Лісова пісня", author: "Леся Українка", publication_year: 1911, pages: 128,
    isbn: "978-966-03-3918-2", genres: ["драма", "феєрія", "романтизм"], available: true,
    description: "Драма-феєрія за мотивами українського фольклору" },
  { title: "Захар Беркут", author: "Іван Франко", publication_year: 1883, pages: 256,
    isbn: "978-966-03-6127-5", genres: ["роман", "історична проза"], available: false,
    description: "Історичний роман про боротьбу карпатських горян" },
  { title: "Тіні забутих предків", author: "Михайло Коцюбинський", publication_year: 1911, pages: 96,
    isbn: "978-966-03-5214-3", genres: ["повість", "романтизм", "модернізм"], available: true,
    description: "Поетична повість про кохання в Карпатах" },
  { title: "Хіба ревуть воли, як ясла повні", author: "Панас Мирний", publication_year: 1880, pages: 384,
    isbn: "978-966-03-4856-6", genres: ["роман", "реалізм"], available: true,
    description: "Соціально-побутовий роман про життя селян" },
  { title: "Каменярі", author: "Іван Франко", publication_year: 1878, pages: 64,
    isbn: "978-966-03-7841-9", genres: ["поезія", "реалізм"], available: true,
    description: "Збірка соціальної поезії" },
  { title: "Конотопська відьма", author: "Григорій Квітка-Основ'яненко", publication_year: 1837, pages: 112,
    isbn: "978-966-03-3762-1", genres: ["повість", "містика"], available: true,
    description: "Перша українська романтична повість" },
  { title: "Маруся", author: "Григорій Квітка-Основ'яненко", publication_year: 1834, pages: 96,
    isbn: "978-966-03-4125-3", genres: ["повість", "сентименталізм"], available: false,
    description: "Сентиментальна повість про нещасливе кохання" },
  { title: "Камінний хрест", author: "Василь Стефаник", publication_year: 1900, pages: 48,
    isbn: "978-966-03-5427-7", genres: ["новела", "реалізм"], available: true,
    description: "Збірка новел про важке життя селян" },
  { title: "Intermezzo", author: "Михайло Коцюбинський", publication_year: 1909, pages: 72,
    isbn: "978-966-03-6843-4", genres: ["повість", "імпресіонізм"], available: true,
    description: "Імпресіоністична повість про кохання" }
]);

db.users.insertMany([
  { username: "ivan_petrov", email: "ivan.petrov@email.com", registration_date: new Date("2024-01-15"),
    borrowed_books: ["Кобзар", "Тіні забутих предків"], status: "active",
    address: { city: "Луцьк", country: "Україна" },
    preferences: { favorite_genres: ["поезія", "романтизм"], notifications: true } },
  // ... ще 9 користувачів (maria_kovalenko, oleksandr_sydorov, anna_melnyk, dmytro_bondar,
  // olha_shevchuk, taras_hrytsenko, sofia_bilyk, andrii_lysenko, yulia_tkachuk)
]);
```

```
authors: 10, books: 10, users: 10
```

Приклад збереженого документа користувача (вкладені структури та масиви):

```js
{
  username: 'ivan_petrov', email: 'ivan.petrov@email.com',
  registration_date: ISODate('2024-01-15T00:00:00.000Z'),
  borrowed_books: [ 'Кобзар', 'Тіні забутих предків' ], status: 'active',
  address: { city: 'Луцьк', country: 'Україна' },
  preferences: { favorite_genres: [ 'поезія', 'романтизм' ], notifications: true }
}
```

## 4. CRUD-операції

### Create

```js
db.books.insertOne({ title: "Тестова книга для CRUD", author: "Тест", publication_year: 2020,
                     pages: 10, genres: ["тест"], available: true });          // acknowledged: true
db.books.insertMany([
  { title: "Тимчасова книга 1", author: "Тест", publication_year: 2000, available: false, temp: true },
  { title: "Тимчасова книга 2", author: "Тест", publication_year: 2001, available: false, temp: true }
]);                                                                              // 2 documents
```

### Read

| Запит | Результат |
|---|---|
| `find({ available: true })` | Кобзар, Лісова пісня, Тіні забутих предків, Хіба ревуть воли…, Каменярі, Конотопська відьма, Камінний хрест, Intermezzo, (тестова) |
| `find({ author: "Іван Франко" })` | Захар Беркут, Каменярі |
| `find({ pages: { $gt: 100 } })` | Кобзар, Лісова пісня, Захар Беркут, Хіба ревуть воли…, Конотопська відьма |
| `find({ genres: "поезія" })` | Кобзар, Каменярі |
| `find({ $or: [{ author: "Тарас Шевченко" }, { genres: "романтизм" }] })` | Кобзар, Лісова пісня, Тіні забутих предків |
| `find({ title: { $regex: /Лісова/i } })` | Лісова пісня |
| `find({ publication_year: { $gte: 1900 }, available: true })` | Лісова пісня, Тіні забутих предків, Камінний хрест, Intermezzo (+ тестова) |
| `find({ genres: "роман" }).limit(3)` | Захар Беркут, Хіба ревуть воли… (романів лише 2) |

Проєкція та сортування:

```js
db.books.find({ available: true }, { title: 1, author: 1, pages: 1, _id: 0 }).limit(3)
// [{"title":"Кобзар","author":"Тарас Шевченко","pages":238},
//  {"title":"Лісова пісня","author":"Леся Українка","pages":128},
//  {"title":"Тіні забутих предків","author":"Михайло Коцюбинський","pages":96}]

db.books.find({}, { title: 1, publication_year: 1, _id: 0 }).sort({ publication_year: -1 }).limit(4)
// Тестова книга (2020), Тіні забутих предків (1911), Лісова пісня (1911), Intermezzo (1909)
```

### Update

```js
db.books.updateOne({ title: "Кобзар" }, { $set: { available: false } });                 // matched 1, modified 1
db.books.updateOne({ title: "Лісова пісня" },
  { $push: { ratings: { user: "ivan_petrov", score: 5, date: new Date("2024-03-15") } } });
// (для агрегацій додано ще по два рейтинги в Кобзар, Лісова пісня, Intermezzo, Тіні забутих предків)
db.books.updateMany({ publication_year: { $lt: 1900 } }, { $set: { category: "класика XIX століття" } }); // matched 6, modified 6
db.books.updateOne({ title: "Тіні забутих предків" }, { $inc: { borrowed_count: 1 } });
db.books.updateOne({ title: "Захар Беркут" }, { $unset: { temporary_note: "" } });
db.books.updateOne({ title: "Тестова книга для CRUD" }, { $push: { genres: "demo" } });
```

Різниця між `updateOne`/`updateMany` та `replaceOne` (поля, яких немає в новому документі, зникають):

```js
Object.keys(db.books.findOne({ title: "Тестова книга для CRUD" }))
// до :   ["_id","title","author","publication_year","pages","genres","available"]
db.books.replaceOne({ title: "Тестова книга для CRUD" },
  { title: "Тестова книга для CRUD", author: "Тест", publication_year: 2020, available: true })
// після: ["_id","title","author","publication_year","available"]   <- втрачено pages та genres
```

### Delete

```js
db.books.deleteOne({ title: "Застарілий довідник" });          // deletedCount: 0 (такого документа немає)
db.books.deleteOne({ title: "Тестова книга для CRUD" });        // deletedCount: 1
db.books.deleteMany({ temp: true, available: false });          // deletedCount: 2
db.users.deleteOne({ status: "suspended", username: "old_user" });   // deletedCount: 1 (попередньо додано тимчасових користувачів)
db.users.deleteMany({ username: /^old_user/ });                 // deletedCount: 1
```

Підсумок після видалень: `books=10, authors=10, users=10` — основні дані збережено.

## 5. Індекси та порівняння продуктивності

### 5.1. Три індекси (простий, складений, унікальний)

```js
db.books.createIndex({ title: 1 });                           // title_1
db.books.createIndex({ author: 1, publication_year: -1 });    // author_1_publication_year_-1
db.books.createIndex({ isbn: 1 }, { unique: true });          // isbn_1
```

Перевірка унікальності:

```
db.books.insertOne({ ..., isbn: "978-966-03-4421-6" })
-> E11000 duplicate key error collection: library.books index: isbn_1 dup key: { isbn: "978-966-03-4421-6" }
```

### 5.2. Порівняння на малій колекції `books` (10 документів)

| Запит | Без індексу | З індексом |
|---|---|---|
| `{author: "Іван Франко"}` | COLLSCAN, переглянуто 10 документів | `IXSCAN(author_1_publication_year_-1)`, **2** документи |
| `{title: "Кобзар"}` | COLLSCAN, 10 документів | `IXSCAN(title_1)`, **1** документ |
| `{isbn: "978-966-03-4421-6"}` | COLLSCAN, 10 документів | `EXPRESS_IXSCAN(isbn_1)`, **1** документ |

На 10 документах час (≈0–1 мс) не відрізняється, видно лише різницю в кількості переглянутих документів. Тому для вимірювання часу створено окрему колекцію.

### 5.3. Порівняння на великій колекції `books_perf` (300 000 документів, 62.8 МБ)

Колекція згенерована скриптом (`title` = «Книга N», `author` = «Автор N mod 500», унікальний `isbn`, масив `genres`, `rating`); вставка заняла 18.7 с.

```js
db.books_perf.find({ author: "Автор 123" })            // QA: 600 результатів
db.books_perf.find({ title: "Книга 250000" })          // QB: 1 результат
db.books_perf.find({ isbn: "978-966-0123456" })        // QC: 1 результат
```

| Запит | План без індексу | Документів переглянуто | План з індексом | Документів переглянуто | Середній час (20 запусків), було → стало | Прискорення |
|---|---|---:|---|---:|---|---:|
| QA, за автором | COLLSCAN | 300 000 | FETCH → IXSCAN(author_1) | 600 | 142.40 → 11.50 мс | у 12 разів (91.9 %) |
| QB, за назвою | COLLSCAN | 300 000 | FETCH → IXSCAN(title_1) | 1 | 133.90 → 1.40 мс | у 96 разів (99.0 %) |
| QC, за ISBN | COLLSCAN | 300 000 | EXPRESS_IXSCAN(isbn_1) | 1 | 133.25 → 1.85 мс | у 72 рази (98.6 %) |

Розміри індексів: `_id_` — 7.3 МБ, `author_1` — 2.5 МБ, `title_1` — 0.8 МБ, `isbn_1` — 3.5 МБ.

Висновок: без індексу час запиту пропорційний розміру колекції (~130 мс на 300 тис. документів), з індексом — залежить лише від кількості знайдених документів. Індекс за полем із малою селективністю (QA — 600 збігів) дає менший виграш, ніж за майже унікальним (QB, QC).

---

# Рівень 2

## 6. Складні запити

```js
// $and
db.books.find({ $and: [{ publication_year: { $gte: 1900 } }, { available: true }] })
// -> Лісова пісня, Тіні забутих предків, Камінний хрест, Intermezzo

// $or
db.books.find({ $or: [{ author: "Тарас Шевченко" }, { genres: "поезія" }] })     // -> Кобзар, Каменярі

// $in / $nin
db.books.find({ genres: { $in: ["драма", "новела", "містика"] } })               // -> Лісова пісня, Конотопська відьма, Камінний хрест
db.books.find({ publication_year: { $nin: [1911, 1883] } })                      // -> 7 книг

// $regex
db.books.find({ author: { $regex: "^Іван" } })                                   // -> Захар Беркут, Каменярі
db.books.find({ description: { $regex: /повість/i } })                           // -> Тіні забутих предків, Конотопська відьма, Маруся, Intermezzo

// комбінація $and + $or + $regex
db.books.find({ $and: [
  { $or: [{ genres: "роман" }, { genres: "повість" }] },
  { pages: { $lte: 130 } },
  { author: { $regex: "ий$|ий " } } ] })                                          // -> Тіні забутих предків, Intermezzo

// оператори для масивів
db.books.find({ genres: { $all: ["повість", "романтизм"] } })                    // -> Тіні забутих предків
db.books.find({ genres: { $size: 3 } })                                          // -> Лісова пісня, Тіні забутих предків
db.books.find({ ratings: { $elemMatch: { score: { $gte: 5 }, user: "ivan_petrov" } } })  // -> Кобзар, Лісова пісня
db.books.find({ pages: { $not: { $lt: 100 } } })                                 // -> 5 книг

// вкладені поля та $expr
db.users.find({ "address.city": "Луцьк" })                                       // -> ivan_petrov, anna_melnyk, sofia_bilyk, yulia_tkachuk
db.users.find({ $or: [
  { "preferences.favorite_genres": { $in: ["поезія", "повість"] } },
  { $expr: { $gte: [{ $size: "$borrowed_books" }, 3] } } ] })                    // -> ivan_petrov, olha_shevchuk, sofia_bilyk, yulia_tkachuk
```

## 7. Агрегаційні запити

**Кількість книг за жанрами:**

```js
db.books.aggregate([{ $unwind: "$genres" }, { $group: { _id: "$genres", count: { $sum: 1 } } },
                    { $sort: { count: -1, _id: 1 } }])
```
```
{"_id":"повість","count":4}  {"_id":"реалізм","count":3}  {"_id":"романтизм","count":3}
{"_id":"поезія","count":2}   {"_id":"роман","count":2}    ... (всього 13 жанрів)
```

**Середня кількість сторінок за автором:**

```js
db.books.aggregate([{ $group: { _id: "$author", avg_pages: { $avg: "$pages" }, total_books: { $sum: 1 } } },
                    { $sort: { avg_pages: -1 } }])
```
```
Панас Мирний 384 (1) | Тарас Шевченко 238 (1) | Іван Франко 160 (2) | Леся Українка 128 (1)
Григорій Квітка-Основ'яненко 104 (2) | Михайло Коцюбинський 84 (2) | Василь Стефаник 48 (1)
```

**Книги за століттями:**

```js
db.books.aggregate([{ $project: { century: { $ceil: { $divide: ["$publication_year", 100] } }, author: 1 } },
  { $group: { _id: "$century", books_count: { $sum: 1 }, authors: { $addToSet: "$author" } } }, { $sort: { _id: 1 } }])
```
```
{"_id":19,"books_count":7, authors: 5 авторів}   {"_id":20,"books_count":3, authors: [Коцюбинський, Українка]}
```

**Топ користувачів за кількістю взятих книг:** `sofia_bilyk` — 4, `olha_shevchuk` — 3, `dmytro_bondar` — 2, `ivan_petrov` — 2, `anna_melnyk` — 1.

**Середній рейтинг книг** (`$unwind` масиву `ratings`):

```js
db.books.aggregate([{ $unwind: "$ratings" },
  { $group: { _id: "$title", avg_score: { $avg: "$ratings.score" }, votes: { $sum: 1 } } },
  { $sort: { avg_score: -1, votes: -1 } }])
```
```
Кобзар 5 (2 голоси) | Лісова пісня 4.67 (3) | Тіні забутих предків 4.5 (2) | Intermezzo 3.5 (2)
```

**Багатоетапний pipeline** (`$match` → `$unwind` → `$group` → `$sort` → `$limit`, жанри книг після 1900 року):

```
повість: 2 книги, ср. 84 стор. | романтизм: 2, 112 | драма: 1, 128 | модернізм: 1, 96 | новела: 1, 48
```

**Користувачі за містами** (`$group` + `$push`): Луцьк — 4, Київ — 1, Ковель — 1, Львів — 1.

**Агрегація на великій колекції** (300 000 документів, `$match` → `$group` → `$sort` → `$limit`): топ-3 автори за середнім рейтингом виконано за 2214 мс.

## 8. Складені індекси

Складений індекс допомагає, коли запит поєднує фільтр і сортування. Перевірено на `books_perf`.

**Приклад 1.** `find({ author: "Автор 123", publication_year: { $gte: 1950 } }).sort({ publication_year: -1 })`

| Індекс | План | keys / docs | Середній час |
|---|---|---|---:|
| лише `author_1` | `SORT → FETCH → IXSCAN(author_1)` | 600 / 600 | 11.40 мс |
| `{author: 1, publication_year: -1}` | `FETCH → IXSCAN(author_1_publication_year_-1)` | 165 / 165 | 7.13 мс |

З складеним індексом зникає етап сортування в пам’яті (`SORT`), а переглядається лише 165 потрібних записів замість 600.

**Приклад 2.** `find({ genres: "роман", rating: 5 }).sort({ publication_year: -1 }).limit(10)`; індекс `{genres: 1, rating: 1, publication_year: -1}` (рівність → рівність → сортування):

| | План | Переглянуто документів | Середній час |
|---|---|---:|---:|
| без індексу | `SORT → COLLSCAN` | 300 000 | 173.40 мс |
| складений | `LIMIT → FETCH → IXSCAN(...)` | **10** | **2.90 мс** (у 60 разів швидше) |

**Порядок полів важливий:** запит лише за `publication_year` індекс `{author, publication_year}` не використовує — `find({ publication_year: 1950 })` залишається `COLLSCAN` (300 000 документів переглянуто).

## 9. Текстовий пошук

```js
db.books.createIndex({ title: "text", description: "text" }, { default_language: "none" })
// title_text_description_text
```

| Запит | Результат |
|---|---|
| `$search: "кохання Карпатах"` | Тіні забутих предків, Intermezzo, Маруся |
| `$search: "повість кохання"` + `textScore`, сортування за релевантністю | Intermezzo (1.25), Маруся (1.20), Тіні забутих предків (1.17), Конотопська відьма (0.63) |
| `$search: "КОХАННЯ"` (інший регістр) | ті самі 3 книги — регістр не важливий |
| фраза `"\"про кохання\""` | Intermezzo, Тіні забутих предків |
| виключення `"повість -кохання"` | Конотопська відьма |
| `$search: "Карпати"` (в тексті «Карпатах») | **порожньо** — немає стемінгу |
| `$search: "селяни"` / `"селян"` | `[]` / Камінний хрест, Хіба ревуть воли… |

План: `TEXT_MATCH → FETCH → IXSCAN(title_text_description_text)`. Спроба створити другий текстовий індекс завершується помилкою `IndexOptionsConflict` — у колекції може бути лише один текстовий індекс.

Спостереження: з `default_language: "none"` стемінгу й стоп-слів немає, тому пошук чутливий до словоформ, а слово-сполучник («про») вважається повноцінним терміном (див. розділ 15).

## 10. `$lookup` (аналог JOIN)

Спершу до книг додано посилання на автора:

```js
db.authors.find().forEach(a => db.books.updateMany({ author: a.name }, { $set: { author_id: a._id } }));
// книг з author_id: 10 з 10
```

**books → authors:**

```js
db.books.aggregate([
  { $lookup: { from: "authors", localField: "author_id", foreignField: "_id", as: "author_details" } },
  { $unwind: "$author_details" },
  { $project: { _id: 0, title: 1, "author_details.name": 1, "author_details.birth_year": 1, publication_year: 1, pages: 1 } },
  { $sort: { publication_year: 1 } }, { $limit: 4 } ])
```
```
Маруся (1834) — Григорій Квітка-Основ'яненко, нар. 1778
Конотопська відьма (1837) — Григорій Квітка-Основ'яненко, нар. 1778
Кобзар (1840) — Тарас Шевченко, нар. 1814
Каменярі (1878) — Іван Франко, нар. 1856
```

**authors → books** (лівостороннє з’єднання, автори без книг лишаються з `books_count = 0`):

```js
db.authors.aggregate([
  { $lookup: { from: "books", localField: "_id", foreignField: "author_id", as: "books" } },
  { $project: { _id: 0, name: 1, books_count: { $size: "$books" }, total_pages: { $sum: "$books.pages" } } },
  { $sort: { books_count: -1, name: 1 } } ])
```
```
Іван Франко 2 (320 стор.) | Квітка-Основ'яненко 2 (208) | Коцюбинський 2 (168) | Стефаник 1 (48) | Українка 1 (128)
Мирний 1 (384) | Шевченко 1 (238) | Нечуй-Левицький 0 | Вовчок 0 | Кобилянська 0
```

**users → books** (локальне поле — масив назв):

```js
db.users.aggregate([{ $match: { username: { $in: ["ivan_petrov", "sofia_bilyk"] } } },
  { $lookup: { from: "books", localField: "borrowed_books", foreignField: "title", as: "books" } }, ...])
// ivan_petrov -> Кобзар (238), Тіні забутих предків (96)
// sofia_bilyk -> Кобзар (238), Каменярі (64), Intermezzo (72), Лісова пісня (128)
```

**`$lookup` з вкладеним pipeline** (автори та їхні *доступні* книги):

```js
{ $lookup: { from: "books", let: { aid: "$_id" },
    pipeline: [ { $match: { $expr: { $eq: ["$author_id", "$$aid"] }, available: true } }, { $project: { _id: 0, title: 1 } } ],
    as: "available_books" } }
// Іван Франко -> [Каменярі];  Михайло Коцюбинський -> [Тіні забутих предків, Intermezzo]
```

## 11. Представлення (view)

```js
db.createView("available_books", "books", [
  { $match: { available: true } },
  { $project: { title: 1, author: 1, publication_year: 1, pages: 1, _id: 0 } } ]);

db.createView("top_rated_books", "books", [
  { $unwind: "$ratings" },
  { $group: { _id: "$title", avg_score: { $avg: "$ratings.score" }, votes: { $sum: 1 } } },
  { $match: { votes: { $gte: 2 } } }, { $sort: { avg_score: -1, votes: -1 } } ]);

db.available_books.find({ publication_year: { $lt: 1900 } })
// Хіба ревуть воли… (1880), Каменярі (1878), Конотопська відьма (1837)
db.top_rated_books.find()     // Кобзар 5, Лісова пісня 4.67, Тіні забутих предків 4.5, Intermezzo 3.5
```

Представлення працює як колекція лише для читання: `db.available_books.insertOne(...)` → `Namespace library.available_books is a view, not a collection`.

---

# Рівень 3

## 12. Валідація схеми (JSON Schema)

```js
db.runCommand({
  collMod: "books",
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["title", "author", "publication_year", "available"],
    properties: {
      title:  { bsonType: "string", minLength: 1, maxLength: 200 },
      author: { bsonType: "string", minLength: 1 },
      publication_year: { bsonType: "int", minimum: 1000, maximum: 2100 },
      pages: { bsonType: "int", minimum: 1, maximum: 10000 },
      isbn:  { bsonType: "string", pattern: "^978-\\d{1,5}-\\d{1,7}-\\d{1,7}-\\d{1}$" },
      available: { bsonType: "bool" } } } },
  validationLevel: "strict"
});    // { ok: 1 }
```

Спроби вставити некоректні документи (усі відхилено з кодом **121** `DocumentValidationFailure`; порушене правило береться з `errInfo`):

| Документ | Порушене правило |
|---|---|
| `publication_year: 3000` | `publication_year: maximum` |
| `publication_year: "1999"` (рядок) | `publication_year: bsonType` |
| відсутнє поле `available` | `required` (`missingProperties: ["available"]`) |
| `isbn: "12345"` | `isbn: pattern` |
| `title: ""` | `title: minLength` |
| `pages: 0` | `pages: minimum` |

Коректний документ приймається (`acknowledged: true`). Валідація працює і при оновленні: `updateOne(..., { $set: { publication_year: 5000 } })` → помилка 121. Перевірка існуючих даних: невалідних документів у колекції — 0.

Примітка: `mongosh` зберігає цілі числа як `Int32`, тому перевірка `bsonType: "int"` проходить; у старій оболонці `mongo` числа були б `double`, і вставка без `NumberInt()` відхилялась би.

## 13. Геопросторові індекси та TTL-індекс

### 2dsphere

Колекція `libraries` — умовні філії з координатами у форматі GeoJSON (довгота, широта; значення навчальні, приблизні).

```js
db.libraries.createIndex({ location: "2dsphere" })      // location_2dsphere
const here = { type: "Point", coordinates: [25.3424, 50.7472] };   // центр Луцька

// найближчі філії в межах 5 км (результат упорядковано за відстанню)
db.libraries.find({ location: { $near: { $geometry: here, $maxDistance: 5000 } } })
// -> Центральна (Луцьк), Північна (Луцьк), Гнідава (Луцьк)

// радіус 100 км
db.libraries.find({ location: { $geoWithin: { $centerSphere: [here.coordinates, 100 / 6378.1] } } })
// -> Ковель, Північна, Гнідава, Центральна

// відстані в кілометрах
db.libraries.aggregate([{ $geoNear: { near: here, distanceField: "dist_m", spherical: true } },
  { $project: { _id: 0, name: 1, km: { $round: [{ $divide: ["$dist_m", 1000] }, 1] } } }])
```
```
Центральна (Луцьк) 0.2 км | Північна 2.6 | Гнідава 3.1 | Ковель 68.4 | Львів 137.5 | Київ 367.5
```

Запит за полігоном (`$geoWithin` + `Polygon`) повертає три луцькі філії. План `$near`: `GEO_NEAR_2DSPHERE → FETCH → IXSCAN(location_2dsphere)`, переглянуто 3 документи.

### TTL

```js
db.adminCommand({ setParameter: 1, ttlMonitorSleepSecs: 5 })   // лише для демонстрації (за замовчуванням 60 с)
db.reservations.createIndex({ created_at: 1 }, { expireAfterSeconds: 10 })
db.reservations.insertMany([
  { user: "ivan_petrov", book: "Кобзар", created_at: new Date() },
  { user: "anna_melnyk", book: "Каменярі", created_at: new Date() },
  { user: "sofia_bilyk", book: "Intermezzo", created_at: new Date(Date.now() + 3600 * 1000) } ])
```
```
одразу після вставки: 3
через 25 с (TTL 10 с): 1 -> залишились: ["sofia_bilyk"]
```

Автоматично видалено два прострочені резервування; запис із датою «з майбутнього» залишився.

## 14. Версіонування документів

Підхід: кожна книга має поле `version`; перед кожною зміною у транзакції старий документ зберігається в колекції `books_history` (знімок, автор змін, причина, змінені поля), після чого версія збільшується. Умова `{_id, version}` в оновленні реалізує оптимістичне блокування.

```js
db.books_history.createIndex({ book_id: 1, version: -1 }, { unique: true });
db.books.updateMany({ version: { $exists: false } }, { $set: { version: 1, updated_at: new Date() } });

function updateBook(title, changes, who, reason) {
  const session = db.getMongo().startSession();
  const col = session.getDatabase("library").books, hist = session.getDatabase("library").books_history;
  try {
    session.withTransaction(() => {
      const cur = col.findOne({ title: title });
      hist.insertOne({ book_id: cur._id, version: cur.version, snapshot: cur,
                       changed_at: new Date(), changed_by: who, reason: reason, changed_fields: Object.keys(changes) });
      const res = col.updateOne({ _id: cur._id, version: cur.version },
                  { $set: Object.assign({}, changes, { updated_at: new Date() }), $inc: { version: 1 } });
      if (res.modifiedCount !== 1) throw new Error("конфлікт версій");
    });
  } finally { session.endSession(); }
}
```

Три зміни книги «Кобзар»:

```js
updateBook("Кобзар", { pages: 240 }, "moderator", "уточнення кількості сторінок");                          // -> v2
updateBook("Кобзар", { description: "...", available: true }, "admin", "редагування опису та повернення в обіг"); // -> v3
updateBook("Кобзар", { genres: ["поезія", "романтизм", "класика"] }, "moderator", "додано жанр");             // -> v4
```

Історія:

```
v1: зміна від moderator, "уточнення кількості сторінок", поля [pages];            знімок: pages=238, available=false
v2: зміна від admin,     "редагування опису та повернення в обіг", [description, available]; знімок: pages=240, available=false
v3: зміна від moderator, "додано жанр", [genres];                                   знімок: pages=240, available=true
```

Різниця між першою версією та поточною:

```
{"pages":[238,240], "genres":[["поезія","романтизм"],["поезія","романтизм","класика"]],
 "available":[false,true], "description":["Збірка віршів Тараса Шевченка","Збірка поетичних творів Тараса Шевченка"]}
```

**Конфлікт версій:** оновлення зі застарілою версією (`{_id, version: 1}`) — `matchedCount = 0`, зміни не застосовано.

**Відкат** виконується як нова версія зі значеннями зі знімка:

```
відкат до v1 -> нова версія 5
після відкату: pages=238, available=false, genres=["поезія","романтизм"], опис — початковий, version=5
записів в історії: 4
```

Історія не перезаписується: відкат також фіксується як окрема зміна.

## 15. Повнотекстовий пошук з підтримкою української мови

Вбудований текстовий індекс MongoDB не має української мови (немає стемінгу та стоп-слів). У Community-версії реалізовано обхід: окреме поле `search_tokens` з нормалізованими основами слів (приведення до нижнього регістру, видалення службових слів та типових закінчень) і мультиключовий індекс за цим полем. Для промислового використання кращим варіантом є Atlas Search з аналізатором `lucene.ukrainian`.

```js
const STOP = new Set(["в","у","на","про","і","й","та","з","із","до","за","як","що","по","від","для","не","це","а","але"]);
const SUF = ["ання","ення","ість","ами","ями","ові","еві","ого","ому","ими","ах","ях","ів","їв","ою","ею","ям","ем","ам","ом","ої","ій","их","їх",
             "а","я","у","ю","е","є","і","ї","и","о","ь"].sort((a, b) => b.length - a.length);
function stem(w) { w = w.toLowerCase().replace(/[’ʼ']/g, "");
  for (const s of SUF) if (w.endsWith(s) && w.length - s.length >= 4) return w.slice(0, -s.length); return w; }
function tokens(txt) { return [...new Set((txt.toLowerCase().match(/[а-яіїєґ'’ʼa-z0-9]+/g) || [])
  .filter(w => !STOP.has(w) && w.length > 1).map(stem))]; }

db.books.find().forEach(b => db.books.updateOne({ _id: b._id },
  { $set: { search_tokens: tokens(b.title + " " + (b.description || "")) } }));
db.books.createIndex({ search_tokens: 1 });

function uk(q, mode) { const st = tokens(q);
  const m = mode === "any" ? { search_tokens: { $in: st } } : { search_tokens: { $all: st } };
  return db.books.aggregate([{ $match: m },
    { $addFields: { score: { $size: { $setIntersection: ["$search_tokens", st] } } } },
    { $sort: { score: -1, title: 1 } }, { $project: { _id: 0, title: 1, score: 1 } }]).toArray(); }
```

Приклад нормалізації: `Карпатах → карпат`, `Карпати → карпат`, `кохання → коханн`, `коханням → коханн`, `повісті → повіст`, `повість → повіст`. Токени книги «Тіні забутих предків»: `тіні, забут, предк, поетичн, повіст, коханн, карпат`.

| Запит | Вбудований `$text` (language none) | Власний стемінг (AND) |
|---|---|---|
| `Карпати` | **немає результатів** | Тіні забутих предків |
| `селяни` | **немає результатів** | Камінний хрест, Хіба ревуть воли… |
| `кохання в Карпатах` | Тіні…, Intermezzo, Маруся (OR за словами) | Тіні забутих предків (усі слова) |
| `поетична повість` | 4 книги | Тіні забутих предків |
| `повісті про кохання` | 6 книг, у т. ч. Захар Беркут, Камінний хрест (збіг лише за службовим словом «про») | Intermezzo, Маруся, Тіні забутих предків |

Для запиту зі словоформою пошук знаходить документ; службові слова не псують результат. Режим OR (`$in`) дає ранжування за кількістю збігів (`score`). План: `FETCH → IXSCAN(search_tokens_1)`, 1 ключ, 1 документ.

Обмеження: стемер правилами спрощений (можливі помилкові усічення та чергування приголосних), поле `search_tokens` потрібно перераховувати при зміні тексту.

## 16. Реплікація

Набір реплік `rs0` із трьох вузлів (розгорнуто в розділі 1). Конфігурація: пріоритети 2/1/1, усі вузли мають по 1 голосу.

```
127.0.0.1:27017 PRIMARY    optime=2026-12-14T05:28:12Z
127.0.0.1:27018 SECONDARY  optime=2026-12-14T05:28:12Z
127.0.0.1:27019 SECONDARY  optime=2026-12-14T05:28:12Z
```

**Запис із підтвердженням більшості** та читання зі secondary:

```js
db.repl_test.insertOne({ msg: "hello replica set" }, { writeConcern: { w: "majority", wtimeout: 5000 } })   // acknowledged
// підключення до 127.0.0.1:27018?readPreference=secondary
db.hello()  ->  isWritablePrimary=false, secondary=true
db.repl_test.find()  ->  [{ msg: "hello replica set" }]        // дані реплікувалися
db.books.countDocuments()  ->  10
db.repl_test.insertOne({ x: 1 })  ->  "not primary"             // запис на secondary заборонено
```

**Перевірка відмовостійкості:** процес primary (`27017`) аварійно зупинено (`kill -9`).

```
127.0.0.1:27017 (not reachable/healthy)
127.0.0.1:27018 SECONDARY
127.0.0.1:27019 PRIMARY                 <- автоматичні вибори відбулися за кілька секунд
запис після failover: true, primary тепер: 127.0.0.1:27019
```

Після запуску вузла `27017` він приєднався як secondary, синхронізувався й, маючи вищий пріоритет, знову став PRIMARY; на ньому доступні обидва записи (`hello replica set`, `after failover`) — втрат даних немає.

## 17. Автоматизоване резервне копіювання (`mongodump`)

Скрипт `backup_library.sh` (додається окремим файлом):

- створює дамп бази `library` з підкаталогом із датою/часом, стисненням (`--gzip`) та читанням із secondary (`--readPreference=secondaryPreferred`);
- виключає службову велику колекцію `books_perf`;
- перевіряє копію пробним відновленням (`mongorestore --dryRun`) та записує контрольні суми SHA-256;
- веде ротацію: зберігає лише N останніх копій;
- запускається за розкладом, наприклад `30 2 * * * /opt/scripts/backup_library.sh /backup/mongo 7`.

```bash
mongodump --uri="$URI" --db=library --gzip --readPreference=secondaryPreferred \
          --excludeCollection=books_perf --out="$TARGET"
mongorestore --uri="$URI" --gzip --dryRun --nsInclude="library.*" "$TARGET"
ls -1dt "$BACKUP_ROOT/library_"*/ | tail -n +$((KEEP + 1)) | xargs rm -rf     # ротація
```

Три запуски поспіль із `KEEP=2`:

```
[05:28:57] START backup library -> /tmp/bk/library_20261214_052857
[05:28:57] OK: 80K, файлів: 17
[05:28:58] OK: 80K, файлів: 17
[05:28:59] OK: 80K, файлів: 17
[05:28:59] видалення старої копії: /tmp/bk/library_20261214_052857/
```

**Відновлення** в окрему базу `library_restore` та порівняння з оригіналом:

```bash
mongorestore --uri="..." --gzip --nsInclude='library.*' --nsFrom='library.*' --nsTo='library_restore.*' /tmp/bk/library_20261214_052859
# 43 document(s) restored successfully. 0 document(s) failed to restore.
```
```
books          оригінал=10  відновлено=10
authors        оригінал=10  відновлено=10
users          оригінал=10  відновлено=10
books_history  оригінал=4   відновлено=4
libraries      оригінал=6   відновлено=6
індекси books: _id_, title_1, author_1_publication_year_-1, isbn_1, title_text_description_text, search_tokens_1
валідатор: так;  представлення: available_books, top_rated_books — відновлено
```

Експорт/імпорт у JSON:

```bash
mongoexport --db library --collection authors --out authors.json --jsonArray     # exported 10 records
mongoimport --db library_restore --collection authors_import --file authors.json --jsonArray   # 10 imported
```

## 18. Порівняльний аналіз: реляційний та документний підходи (бібліотечна система)

### 18.1. Моделі даних

**PostgreSQL** — нормалізована схема з чотирьох таблиць (`authors`, `books`, `genres`, `book_genres`), зв’язок «книга — жанри» (багато-до-багатьох) через проміжну таблицю. **MongoDB** — для читання «книга» зберігається одним документом: `genres` — масив, `ratings` — масив вкладених документів, автор — посилання `author_id` (або вбудований документ).

**Реляційна схема (PostgreSQL):**

```sql
CREATE TABLE authors (
    author_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    birth_year INT,
    nationality VARCHAR(50)
);

CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    author_id INT REFERENCES authors(author_id),
    publication_year INT,
    pages INT,
    available BOOLEAN DEFAULT TRUE
);

CREATE TABLE genres (
    genre_id SERIAL PRIMARY KEY,
    genre_name VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE book_genres (
    book_id INT REFERENCES books(book_id),
    genre_id INT REFERENCES genres(genre_id),
    PRIMARY KEY (book_id, genre_id)
);
```

Запит усіх доступних книг із авторами та жанрами (4 таблиці, 3 JOIN):

```sql
SELECT b.title, a.name, g.genre_name
FROM books b
JOIN authors a ON b.author_id = a.author_id
JOIN book_genres bg ON b.book_id = bg.book_id
JOIN genres g ON bg.genre_id = g.genre_id
WHERE b.available = TRUE;
```

**Документна модель (MongoDB)** — одна колекція, автор вбудований, жанри й рейтинги — масиви:

```js
{
  _id: ObjectId("..."),
  title: "Кобзар",
  author: { name: "Тарас Шевченко", birth_year: 1814, nationality: "український" },
  genres: ["поезія", "романтизм"],
  publication_year: 1840,
  pages: 238,
  available: true,
  ratings: [ { user: "ivan_petrov", score: 5, date: ISODate("2024-03-15") } ]
}

db.books.find({ available: true })     // без JOIN
```

У роботі для зв’язку «автор — книга» використано посилання `author_id` (розділ 10), а не вбудовування: це дозволяє міняти дані автора в одному місці (див. експеримент нижче).

### 18.2. Експеримент на однакових даних

Однакові дані (300 000 книг, 500 авторів, 12 жанрів, по 2 жанри на книгу) завантажено в обидві СУБД. У PostgreSQL це 600 000 рядків `book_genres`.

**Запит:** доступні книги автора «Автор 123» жанру «фентезі» (результат 171 запис).

```sql
SELECT b.title, a.name, g.genre_name
FROM books b JOIN authors a ON a.author_id = b.author_id
JOIN book_genres bg ON bg.book_id = b.book_id JOIN genres g ON g.genre_id = bg.genre_id
WHERE a.name = 'Автор 123 (ред.)' AND g.genre_name = 'фентезі' AND b.available;
```
```js
db.books_perf.find({ author: "Автор 123", genres: "фентезі", available: true })   // індекс {author: 1, genres: 1}
```

**Зміна імені автора** (дані про автора повторюються в усіх його книгах у документній моделі):

| Операція | PostgreSQL | MongoDB |
|---|---|---|
| Читання (середній час із 50 запусків) | **3.2 мс** (4 таблиці, 3 JOIN, 171 запис) | 10.3 мс (`FETCH → IXSCAN`, 200 ключів, 200 документів) |
| Перейменування автора | **0.4 мс** (оновлено 1 рядок) | 1061 мс (оновлено 600 документів + 7 індексів) |
| Вставка книги з 3 жанрами | 1 рядок у `books` + 3 в `book_genres` (транзакція) | 1 документ |

Спостереження: за цього обсягу даних і за правильного індексування PostgreSQL виконав JOIN-запит швидше за пошук у MongoDB (у вимірі MongoDB також входять витрати на мережу та передачу 171 документа клієнту `mongosh`, тому абсолютні числа не варто порівнювати напряму). Натомість редагування «спільних» даних у денормалізованій моделі набагато дорожче: потрібно оновити всі копії. Тобто «JOIN повільний, а документи швидкі» — не загальне правило: виграш MongoDB проявляється, коли пов’язані дані читаються **разом з одним документом**, а не коли потрібен JOIN-подібний пошук.

### 18.3. Зведена таблиця

| Аспект | Реляційний підхід (PostgreSQL) | Документний підхід (MongoDB) | Висновок для бібліотеки |
|---|---|---|---|
| Структура | Жорстка схема, `CREATE TABLE`, міграції | Гнучка схема, опціональна валідація (JSON Schema) | У MongoDB легко додати нове поле (`birthplace`, `pen_names`) лише частині записів |
| Зв’язки | Зовнішні ключі, цілісність гарантує СУБД | Посилання або вбудовування; цілісність забезпечує застосунок | Для «автор — книга» краще посилання, для «книга — рейтинги» — вбудований масив |
| Нормалізація | Висока, без дублювання | Денормалізація, дублювання (перейменування автора — 600 документів) | Дані, що часто змінюються й спільні, краще нормалізувати |
| Запити | SQL, складні JOIN оптимізує планувальник | Запити по документу та pipeline, `$lookup` для з’єднань | Звіти з багатьох сутностей зручніші в SQL |
| Масиви / вкладені дані | `book_genres`, JSONB | Нативні масиви й вкладені документи, `$elemMatch`, `$all` | Жанри й рейтинги природно лягають у документ |
| Транзакції | Повні ACID у будь-яких операціях | Атомарність в межах документа; багатодокументні транзакції (потрібен replica set), складніші й повільніші | Версіонування реалізовано через транзакцію — працює, але потребує реплік |
| Індекси | B-tree, GIN, GiST, часткові тощо | B-tree, складені, текстові, 2dsphere, TTL, часткові | Обидві СУБД покривають потреби; TTL і геозапити в MongoDB вбудовані |
| Повнотекстовий пошук | `tsvector` із словниками, у т. ч. українськими (за наявності словника) | Вбудований text-індекс без української; Atlas Search / власний стемінг | Для української в MongoDB потрібні додаткові рішення (розділ 15) |
| Масштабування | Вертикальне; реплікація, партиціювання, розширення | Горизонтальне (sharding) та реплікація «з коробки» | Для однієї бібліотеки зайве; для мережі з мільйонами записів — перевага MongoDB |
| Відмовостійкість | Streaming replication, ручне/зовнішнє керування failover | Автоматичні вибори (replica set), перевірено за ≈10 с | Автоматичний failover у MongoDB простіше налаштувати |
| Резервні копії | `pg_dump`, `pg_basebackup`, PITR | `mongodump`, `mongorestore`, знімки | Логічні копії працюють аналогічно в обох |

### 18.4. Рекомендація

Бібліотечна система має сильно структуровані й пов’язані дані (читачі, видачі, штрафи, фонд), для яких важливі цілісність і транзакції, а також багато звітних JOIN-запитів, тому **основне сховище доцільно будувати на реляційній СУБД**. MongoDB добре підходить для допоміжних сценаріїв: каталог книг із різнорідними атрибутами та відгуками (документ «книга» одним запитом), журнали подій та аудит, геопошук філій, тимчасові дані з TTL (резервування, сесії). Оптимальний варіант — комбінація: ядро в PostgreSQL, каталог/відгуки/пошук у MongoDB.

---

# Висновки

1. Створено базу `library` із колекціями `books`, `authors`, `users` (по 10 документів із вкладеними документами й масивами), виконано всі CRUD-операції; показано різницю між `updateOne`, `updateMany` і `replaceOne`.
2. Індекси на 300 000 документів прискорили запити в **12–96 разів**: пошук за унікальним або майже унікальним полем із ~130 мс до ~1.4–1.9 мс. Складений індекс із урахуванням порядку полів (рівність → сортування) скоротив запит із 173 до 2.9 мс і усунув етап `SORT`.
3. Агрегаційний pipeline, `$lookup` та представлення дозволяють виконувати звіти без зміни схеми; `$lookup` — аналог лівого JOIN, але не замінює нормалізацію.
4. Вбудований текстовий індекс MongoDB не підтримує українську мову: словоформи («Карпати» / «Карпатах») не знаходяться, а службові слова враховуються. Розв’язання — власна нормалізація й мультиключовий індекс або Atlas Search.
5. JSON Schema-валідація відхиляє некоректні документи на рівні БД (код 121), а версіонування з історією та оптимістичним блокуванням дає повний аудит змін із відкатом.
6. Replica set із трьох вузлів витримав аварійну зупинку primary: вибори відбулися автоматично, запис і читання продовжилися без втрати даних, вузол після повернення синхронізувався.
7. Скрипт резервного копіювання з перевіркою, контрольними сумами й ротацією забезпечує відновлюваність (індекси, валідатор і представлення відновлено разом з даними).
8. Порівняння з PostgreSQL показало, що документний підхід не є універсально швидшим: він вигідний при читанні вкладених даних одним документом і гнучкій схемі, але програє при частих змінах спільних даних і складних зв’язках.

---

# Відповіді на контрольні запитання

1. **Реляційні та документні БД.** Реляційні зберігають дані в таблицях із жорсткою схемою, зв’язки — через ключі та JOIN, мова SQL, сильні ACID-гарантії. Документні зберігають самодостатні документи (JSON/BSON) з гнучкою схемою, вкладеними структурами й масивами. Реляційні доцільні при складних зв’язках, звітності та суворій цілісності (облік, фінанси); документні — коли структура даних різноманітна й змінна, дані читаються цілісними об’єктами, потрібне горизонтальне масштабування (каталоги, профілі, логи, контент).
2. **BSON** — двійковий формат серіалізації документів. На відміну від JSON, він підтримує додаткові типи (`ObjectId`, `Date`, `Int32/Int64`, `Decimal128`, `Binary`), зберігає довжини полів і дозволяє швидко проходити по документу без повного розбору; він трохи більший за текстовий JSON у деяких випадках, але ефективніший для обробки й індексації.
3. **Денормалізація** — зберігання пов’язаних даних разом (вбудовування) замість окремих таблиць. Переваги: читання одним запитом, без JOIN, атомарне оновлення документа. Недоліки: дублювання, складне оновлення спільних даних (у роботі перейменування автора змінило 600 документів), зростання розміру документів (ліміт 16 МБ).
4. **Агрегаційний pipeline** — послідовність етапів, кожен приймає документи попереднього: `$match` (фільтр), `$group` (групування й агрегатні функції), `$sort`, `$project`/`$addFields` (формування полів), `$unwind` (розгортання масиву), `$lookup` (з’єднання колекцій), `$limit`/`$skip`. Ранній `$match` дозволяє використати індекс.
5. **Індекси** — допоміжні структури, що прискорюють пошук і сортування (у роботі — у 12–96 разів). Типи: одно- та багатополя (складені), унікальні, мультиключові (для масивів), текстові, геопросторові (2dsphere/2d), хешовані, TTL, часткові, розріджені, wildcard. Недоліки: займають пам’ять і уповільнюють запис (при перейменуванні 600 документів довелося оновити 7 індексів).
6. **`updateOne`** змінює перший знайдений документ, **`updateMany`** — усі, що відповідають умові (обидва застосовують оператори на кшталт `$set`, `$inc`, `$push` і зберігають інші поля); **`replaceOne`** замінює документ повністю (крім `_id`), поля, яких немає в новому, втрачаються (у роботі зникли `pages` і `genres`). `replaceOne` застосовують для повної заміни, решту — для точкових змін.
7. **Валідація схеми** — правила, що перевіряються сервером при вставці й оновленні. Реалізується через `validator: { $jsonSchema: {...} }` у `createCollection` або `collMod`, із параметрами `validationLevel` (`strict`/`moderate`) та `validationAction` (`error`/`warn`). Порушення дає помилку 121.
8. **Зв’язки між документами:** вбудовування (зв’язок «один-до-кількох», дані читаються разом: `ratings` у книзі) — швидко читати, атомарне оновлення, але дублювання й ліміт розміру; посилання (`author_id`, `borrowed_books`) — менше дублювання, зручно оновлювати спільні дані, але потрібен `$lookup` або додатковий запит. Вибір залежить від частоти читання/змін і кількості зв’язаних об’єктів.
9. **Текстовий індекс** токенізує рядкові поля (з урахуванням мови: стемінг, стоп-слова), створюється `createIndex({ title: "text", description: "text" })`, використовується оператором `$text` (слова, фрази, виключення `-слово`) з оцінкою `textScore`. У колекції лише один text-індекс; української мови вбудовано немає (`default_language: "none"` — без стемінгу).
10. **Масштабування:** реплікація — копії даних на кількох вузлах (replica set з одним primary та secondary) для відмовостійкості й масштабування читання, з автоматичними виборами нового primary; шардинг — розподіл даних колекції за ключем шардування між кількома серверами (шардами) для горизонтального масштабування обсягу й навантаження; кластер складається з шардів (зазвичай replica set), `mongos` та config-серверів.
