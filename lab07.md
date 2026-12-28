# Лабораторна робота №07
## Повний цикл розробки NoSQL застосунку з інтеграцією

**Виконав:** Волошин Ілля  
**Група:** ІПЗ-33

---

## 1. Мета роботи

Застосувати знання роботи з NoSQL базами даних для створення повноцінного вебзастосунку. Навчитися проєктувати документні схеми для реальних предметних областей, створювати колекції з валідацією даних, виконувати агрегаційні запити, створювати індекси та інтегрувати MongoDB з вебінтерфейсом за допомогою JavaScript і Node.js.

## 2. Завдання роботи

У лабораторній роботі було обрано перший рівень складності.

Необхідно:
1. Спроєктувати схему документів для блог-системи.
2. Створити колекції users, posts та categories з валідацією.
3. Заповнити базу даних тестовими даними: 20 користувачів, 10 категорій, 50 постів і щонайменше 200 коментарів.
4. Розробити агрегаційні запити для отримання статистики.
5. Створити індекси для оптимізації пошуку.
6. Розробити простий HTML-інтерфейс для перегляду постів.

## 3. Проєктування схеми бази даних

Для виконання роботи було обрано предметну область — блог-система, у якій користувачі можуть створювати публікації, переглядати статті та залишати коментарі.

Було спроєктовано три основні колекції:

- **users** — інформація про користувачів та їхні ролі.
- **posts** — статті, інформація про авторів, категорії та вбудовані коментарі.
- **categories** — категорії публікацій.

### 3.1. Структура колекції users

Колекція users містить інформацію про користувачів системи.

Основні поля:
- \_id — унікальний ідентифікатор.
- username — ім'я користувача.
- email — електронна пошта.
- password_hash — хеш пароля.
- role — роль користувача (admin, author або reader).
- profile — додаткова інформація про користувача.
- statistics — статистика публікацій та коментарів.
- created_at — дата реєстрації.
- status — статус облікового запису.

### 3.2. Структура колекції posts

Колекція posts зберігає інформацію про статті блогу.

Основні поля:
- \_id — ідентифікатор статті.
- title — назва статті.
- slug — унікальна адреса статті.
- content — повний текст.
- excerpt — короткий опис.
- author — вбудована інформація про автора.
- category — інформація про категорію.
- tags — масив тегів.
- featured_image — зображення статті.
- status — статус публікації.
- comments — масив вбудованих коментарів.
- statistics — статистика переглядів, лайків та коментарів.
- created_at — дата створення.
- updated_at — дата оновлення.
- published_at — дата публікації.

### 3.3. Структура колекції categories

Колекція categories призначена для зберігання категорій блогу.

Основні поля:
- \_id — ідентифікатор категорії.
- name — назва категорії.
- slug — коротка адреса категорії.
- description — опис.
- statistics — кількість публікацій.
- created_at — дата створення.

## 4. Створення бази даних та колекцій

Для роботи використовується MongoDB. Спочатку створюється база даних blog_system.

```javascript
use blog_system
```

### 4.1. Створення колекції users з валідацією

```javascript
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["username", "email", "password_hash", "role", "created_at"],
      properties: {
        username: {
          bsonType: "string",
          minLength: 3,
          maxLength: 30
        },
        email: {
          bsonType: "string",
          pattern: "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$"
        },
        password_hash: {
          bsonType: "string",
          minLength: 60
        },
        role: {
          enum: ["admin", "author", "reader"]
        },
        created_at: {
          bsonType: "date"
        },
        status: {
          enum: ["active", "suspended", "deleted"]
        }
      }
    }
  }
});
```

### 4.2. Створення колекції posts з валідацією

```javascript
db.createCollection("posts", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["title", "content", "author", "created_at", "status"],
      properties: {
        title: {
          bsonType: "string",
          minLength: 3,
          maxLength: 200
        },
        content: {
          bsonType: "string",
          minLength: 100
        },
        author: {
          bsonType: "object",
          required: ["user_id", "username"],
          properties: {
            user_id: {
              bsonType: "objectId"
            },
            username: {
              bsonType: "string"
            }
          }
        },
        status: {
          enum: ["draft", "published", "archived"]
        },
        created_at: {
          bsonType: "date"
        }
      }
    }
  }
});
```

### 4.3. Створення колекції categories з валідацією

```javascript
db.createCollection("categories", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "slug", "created_at"],
      properties: {
        name: {
          bsonType: "string",
          minLength: 2,
          maxLength: 50
        },
        slug: {
          bsonType: "string",
          pattern: "^[a-z0-9-]+$"
        },
        created_at: {
          bsonType: "date"
        }
      }
    }
  }
});
```

## 5. Створення індексів

Для прискорення пошуку та отримання інформації створюються індекси.

```javascript
// Індекси користувачів
db.users.createIndex({ username: 1 }, { unique: true });
db.users.createIndex({ email: 1 }, { unique: true });
db.users.createIndex({ created_at: -1 });

// Індекси постів
db.posts.createIndex({ slug: 1 }, { unique: true });
db.posts.createIndex({ "author.user_id": 1, created_at: -1 });
db.posts.createIndex({ "category.category_id": 1, status: 1 });
db.posts.createIndex({ status: 1, published_at: -1 });

// Індекс категорій
db.categories.createIndex({ slug: 1 }, { unique: true });
db.categories.createIndex({ name: 1 }, { unique: true });
```

Створені індекси дозволяють швидше знаходити публікації за автором, категорією та датою створення, а також перевіряти унікальність імен користувачів, електронних адрес і назв категорій.

## 6. Заповнення бази даних тестовими даними

Для перевірки роботи системи необхідно створити 20 користувачів, 10 категорій, 50 публікацій та щонайменше 200 коментарів.

Наведений нижче скрипт генерує тестові дані автоматично.

### 6.1. Створення користувачів

```javascript
function generateUsers(count) {
  const roles = ["admin", "author", "reader"];
  const users = [];

  for (let i = 0; i < count; i++) {
    users.push({
      username: `user${i + 1}`,
      email: `user${i + 1}@blog.com`,
      // Демонстраційне значення для тестових даних.
      // У реальному застосунку потрібно використовувати bcrypt.
      password_hash: "$2b$10$" + "x".repeat(53),
      role: roles[i % roles.length],
      profile: {
        full_name: `Користувач ${i + 1}`,
        bio: `Біографія користувача ${i + 1}`,
        avatar_url: `https://api.dicebear.com/9.x/avataaars/svg?seed=${i}`
      },
      statistics: {
        posts_count: 0,
        comments_count: 0
      },
      created_at: new Date(),
      status: "active"
    });
  }

  return users;
}

db.users.insertMany(generateUsers(20));
```

### 6.2. Створення категорій

```javascript
const categories = [
  { name: "Веброзробка", slug: "web-development", description: "Статті про веброзробку" },
  { name: "Мобільні додатки", slug: "mobile-apps", description: "Розробка мобільних додатків" },
  { name: "Бази даних", slug: "databases", description: "SQL та NoSQL бази даних" },
  { name: "DevOps", slug: "devops", description: "Автоматизація та CI/CD" },
  { name: "Штучний інтелект", slug: "ai", description: "ML та AI технології" },
  { name: "Хмарні технології", slug: "cloud", description: "Хмарні платформи" },
  { name: "Безпека", slug: "security", description: "Кібербезпека" },
  { name: "UX/UI", slug: "ux-ui", description: "Дизайн інтерфейсів" },
  { name: "Архітектура ПЗ", slug: "architecture", description: "Архітектура програм" },
  { name: "Тестування", slug: "testing", description: "Методології тестування" }
];

categories.forEach(category => {
  category.created_at = new Date();
  category.statistics = { posts_count: 0 };
});

db.categories.insertMany(categories);
```

### 6.3. Створення постів

```javascript
const authors = db.users.find({ role: "author" }).toArray();
const categoryDocs = db.categories.find().toArray();

const tags = [
  "javascript", "python", "mongodb", "react", "nodejs",
  "docker", "kubernetes", "aws", "typescript", "database"
];

const posts = [];

for (let i = 0; i < 50; i++) {
  const author = authors[i % authors.length];
  const category = categoryDocs[i % categoryDocs.length];
  const createdDate = new Date(
    Date.now() - i * 24 * 60 * 60 * 1000
  );

  posts.push({
    title: `Стаття ${i + 1}: Цікава тема про програмування`,
    slug: `article-${i + 1}-programming-topic`,
    content: `Це детальний текст статті номер ${i + 1}. У статті розглядаються важливі аспекти сучасної розробки програмного забезпечення, баз даних та вебтехнологій. Метою матеріалу є ознайомлення читачів з основними принципами програмування.`,
    excerpt: `Короткий опис статті ${i + 1}`,
    author: {
      user_id: author._id,
      username: author.username,
      avatar_url: author.profile.avatar_url
    },
    category: {
      category_id: category._id,
      name: category.name
    },
    tags: [
      tags[i % tags.length],
      tags[(i + 1) % tags.length]
    ],
    featured_image: `https://picsum.photos/800/400?random=${i}`,
    status: "published",
    comments: [],
    statistics: {
      views: Math.floor(Math.random() * 1000),
      likes: Math.floor(Math.random() * 100),
      comments_count: 0
    },
    created_at: createdDate,
    updated_at: createdDate,
    published_at: createdDate
  });
}

db.posts.insertMany(posts);
```

### 6.4. Створення коментарів

Для кожного поста генерується від 4 до 8 коментарів. Таким чином, загальна кількість коментарів становитиме не менше 200.

```javascript
const allPosts = db.posts.find().toArray();
const allUsers = db.users.find().toArray();

allPosts.forEach(post => {
  const commentsCount = Math.floor(Math.random() * 5) + 4;
  const comments = [];

  for (let i = 0; i < commentsCount; i++) {
    const user = allUsers[Math.floor(Math.random() * allUsers.length)];

    comments.push({
      comment_id: new ObjectId(),
      author: {
        user_id: user._id,
        username: user.username
      },
      text: `Це тестовий коментар ${i + 1} до статті.`,
      created_at: new Date(),
      status: "approved",
      likes: Math.floor(Math.random() * 20)
    });
  }

  db.posts.updateOne(
    { _id: post._id },
    {
      $set: { comments: comments },
      $set: { "statistics.comments_count": comments.length }
    }
  );
});
```

### 6.5. Перевірка кількості записів

```javascript
db.users.countDocuments();
db.categories.countDocuments();
db.posts.countDocuments();

db.posts.aggregate([
  { $unwind: "$comments" },
  { $count: "total_comments" }
]);
```

Очікувані результати:
- Користувачів — 20.
- Категорій — 10.
- Постів — 50.
- Коментарів — щонайменше 200.

## 7. Розробка агрегаційних запитів

Для отримання статистики блог-системи використовуються агрегаційні запити MongoDB.

### 7.1. Топ-10 авторів за кількістю постів

```javascript
db.posts.aggregate([
  {
    $match: { status: "published" }
  },
  {
    $group: {
      _id: "$author.user_id",
      username: { $first: "$author.username" },
      posts_count: { $sum: 1 },
      total_views: { $sum: "$statistics.views" }
    }
  },
  {
    $sort: { posts_count: -1 }
  },
  {
    $limit: 10
  },
  {
    $project: {
      _id: 0,
      username: 1,
      posts_count: 1,
      total_views: 1
    }
  }
]);
```

Запит групує опубліковані статті за авторами, підраховує кількість публікацій та переглядів і виводить десять найактивніших авторів.

### 7.2. Популярні категорії за кількістю постів

```javascript
db.posts.aggregate([
  {
    $match: { status: "published" }
  },
  {
    $group: {
      _id: "$category.category_id",
      category_name: { $first: "$category.name" },
      posts_count: { $sum: 1 },
      total_views: { $sum: "$statistics.views" }
    }
  },
  {
    $sort: { posts_count: -1 }
  },
  {
    $project: {
      _id: 0,
      category_name: 1,
      posts_count: 1,
      total_views: 1
    }
  }
]);
```

Запит визначає категорії, у яких опубліковано найбільше статей, а також підраховує загальну кількість переглядів.

### 7.3. Статистика коментарів

```javascript
db.posts.aggregate([
  {
    $match: { status: "published" }
  },
  {
    $group: {
      _id: null,
      total_posts: { $sum: 1 },
      total_comments: {
        $sum: "$statistics.comments_count"
      },
      avg_comments_per_post: {
        $avg: "$statistics.comments_count"
      },
      max_comments: {
        $max: "$statistics.comments_count"
      }
    }
  },
  {
    $project: {
      _id: 0,
      total_posts: 1,
      total_comments: 1,
      avg_comments_per_post: {
        $round: ["$avg_comments_per_post", 2]
      },
      max_comments: 1
    }
  }
]);
```

Запит підраховує загальну кількість публікацій, коментарів, середню кількість коментарів на один пост та максимальну кількість коментарів.

## 8. Розробка вебінтерфейсу

Для взаємодії з користувачем створюється простий вебінтерфейс на HTML, CSS та JavaScript.

Для підключення до MongoDB використовується Node.js та Express.js. Сервер отримує дані з бази та передає їх браузеру у форматі JSON.

### 8.1. Створення проєкту

У терміналі необхідно виконати команди:

```bash
mkdir blog-app
cd blog-app
npm init -y
npm install express mongodb
mkdir public
```

У результаті створюється структура проєкту:

```text
blog-app/
│
├── node_modules/
├── public/
│   └── index.html
├── package.json
└── server.js
```

### 8.2. Створення серверної частини

Створюється файл server.js:

```javascript
const express = require('express');
const { MongoClient } = require('mongodb');

const app = express();
const client = new MongoClient('mongodb://localhost:27017');

app.use(express.static('public'));

async function startServer() {
  try {
    await client.connect();

    const db = client.db('blog_system');

    app.get('/api/posts', async (req, res) => {
      try {
        const posts = await db.collection('posts')
          .find({ status: 'published' })
          .sort({ created_at: -1 })
          .limit(50)
          .toArray();

        res.json(posts);
      } catch (error) {
        res.status(500).json({
          error: 'Не вдалося отримати пости'
        });
      }
    });

    app.listen(3000, () => {
      console.log('Сервер працює: http://localhost:3000');
    });

  } catch (error) {
    console.error('Помилка підключення до MongoDB:', error);
  }
}

startServer();
```

Сервер підключається до бази даних blog_system та створює маршрут `/api/posts`, який повертає список опублікованих статей.

### 8.3. Створення HTML-інтерфейсу

У папці public створюється файл index.html:

```html
<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Блог на MongoDB</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background: #f4f4f4;
            color: #333;
        }

        header {
            background: #2c3e50;
            color: white;
            padding: 20px;
            text-align: center;
        }

        .container {
            max-width: 1100px;
            margin: auto;
            padding: 20px;
        }

        .posts-grid {
            display: grid;
            grid-template-columns: repeat(
                auto-fill,
                minmax(280px, 1fr)
            );
            gap: 20px;
        }

        .post-card {
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            cursor: pointer;
        }

        .post-card img {
            width: 100%;
            height: 170px;
            object-fit: cover;
            border-radius: 5px;
        }

        .post-card h2 {
            color: #2c3e50;
        }

        .post-card p {
            color: #555;
        }

        .modal {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.7);
            overflow-y: auto;
        }

        .modal-content {
            background: white;
            max-width: 700px;
            margin: 50px auto;
            padding: 25px;
            border-radius: 8px;
        }

        .close {
            float: right;
            cursor: pointer;
            font-size: 25px;
        }

        .tag {
            display: inline-block;
            background: #ecf0f1;
            padding: 5px 10px;
            margin: 3px;
            border-radius: 15px;
        }
    </style>
</head>

<body>

<header>
    <h1>Блог на MongoDB</h1>
    <p>Статті про програмування та технології</p>
</header>

<div class="container">
    <h2>Останні публікації</h2>
    <div id="postsGrid" class="posts-grid"></div>
</div>

<div id="postModal" class="modal">
    <div class="modal-content">
        <span class="close" onclick="closeModal()">&times;</span>
        <div id="postDetails"></div>
    </div>
</div>

<script>
    let allPosts = [];

    function esc(value) {
        return String(value ?? '').replace(/[&<>"']/g, ch => ({
            '&': '&amp;',
            '<': '&lt;',
            '>': '&gt;',
            '"': '&quot;',
            "'": '&#39;'
        }[ch]));
    }

    async function loadPosts() {
        const grid = document.getElementById('postsGrid');

        try {
            const response = await fetch('/api/posts');

            if (!response.ok) {
                throw new Error('Помилка отримання даних');
            }

            allPosts = await response.json();

            grid.innerHTML = '';

            allPosts.forEach(post => {
                const card = document.createElement('div');
                card.className = 'post-card';

                card.innerHTML = `
                    <img src="${esc(post.featured_image)}"
                         alt="${esc(post.title)}">

                    <h2>${esc(post.title)}</h2>

                    <p>Автор: ${esc(post.author?.username)}</p>

                    <p>Категорія: ${esc(post.category?.name)}</p>

                    <p>${esc(post.excerpt)}</p>

                    <p>Перегляди: ${Number(post.statistics?.views || 0)}</p>
                `;

                card.addEventListener('click', () => {
                    showPostDetails(post);
                });

                grid.appendChild(card);
            });

        } catch (error) {
            grid.innerHTML = '<p>Не вдалося завантажити публікації. Перевірте підключення до сервера та MongoDB.</p>';
            console.error(error);
        }
    }

    function showPostDetails(post) {
        const details = document.getElementById('postDetails');

        details.innerHTML = `
            <h2>${esc(post.title)}</h2>

            <p>Автор: ${esc(post.author?.username)}</p>

            <p>Категорія: ${esc(post.category?.name)}</p>

            <p>${esc(post.content)}</p>

            <h3>Теги</h3>

            ${(post.tags || []).map(tag =>
                `<span class="tag">#${esc(tag)}</span>`
            ).join('')}

            <h3>Коментарі (${(post.comments || []).length})</h3>

            ${(post.comments || []).map(comment => `
                <div>
                    <b>${esc(comment.author?.username)}</b>
                    <p>${esc(comment.text)}</p>
                </div>
            `).join('')}
        `;

        document.getElementById('postModal').style.display = 'block';
    }

    function closeModal() {
        document.getElementById('postModal').style.display = 'none';
    }

    window.addEventListener('click', event => {
        const modal = document.getElementById('postModal');

        if (event.target === modal) {
            closeModal();
        }
    });

    loadPosts();
</script>

</body>
</html>
```

### 8.4. Запуск вебзастосунку

Для запуску сервера необхідно виконати команду:

```bash
node server.js
```

Після успішного запуску потрібно відкрити браузер та перейти за адресою:

```text
http://localhost:3000
```

На сторінці має відображатися список публікацій із бази даних MongoDB. Після натискання на картку статті відкривається детальна інформація про неї та коментарі.

## 9. Результати роботи

У ході виконання лабораторної роботи було розроблено структуру документної бази даних для блог-системи.

Було передбачено три основні колекції: users, posts та categories. Для колекцій створено правила валідації, які обмежують типи та допустимі значення полів.

Для оптимізації пошуку передбачено індекси за іменами користувачів, електронною поштою, авторами публікацій, категоріями та датами.

Розроблено скрипти генерації тестових даних, агрегаційні запити для отримання статистики та вебінтерфейс для перегляду публікацій.

**Місце для скриншотів:**

1. Створені колекції users, posts та categories.
2. Результат заповнення бази даних тестовими користувачами.
3. Результат перевірки кількості постів і коментарів.
4. Результат виконання агрегаційного запиту для авторів.
5. Результат виконання запиту для категорій.
6. Результат виконання запиту статистики коментарів.
7. Створені індекси.
8. Головна сторінка вебзастосунку.
9. Відображення детальної інформації про публікацію.

## 10. Висновок

Під час виконання лабораторної роботи було розглянуто повний цикл розробки простої NoSQL-системи на основі MongoDB.

Було спроєктовано документну структуру блог-системи, створено колекції з валідацією даних, передбачено індекси для оптимізації пошуку та розроблено агрегаційні запити для отримання статистичної інформації.

Також було розглянуто інтеграцію MongoDB з Node.js та Express.js і створено простий вебінтерфейс за допомогою HTML, CSS та JavaScript.

У результаті роботи закріплено практичні навички проєктування документних баз даних, роботи з MongoDB та інтеграції бази даних із вебзастосунками.

## 11. Контрольні запитання

**1. Які принципи слід враховувати при проєктуванні документної схеми для NoSQL баз даних?**

Під час проєктування документної схеми потрібно враховувати структуру даних, зв'язки між сутностями, частоту виконання запитів та особливості доступу до інформації. Схема повинна бути зручною для читання та оновлення даних, а також забезпечувати необхідну продуктивність.

**2. Коли доцільно використовувати вбудовані документи, а коли посилання між документами?**

Вбудовані документи використовуються тоді, коли дані тісно пов'язані між собою та часто отримуються разом. Посилання доцільно використовувати для незалежних сутностей або у випадках, коли одна сутність пов'язана з великою кількістю інших документів.

**3. Поясніть переваги та недоліки денормалізації даних в документних базах даних.**

Перевагою денормалізації є швидше отримання інформації, оскільки пов'язані дані можуть зберігатися в одному документі. Недоліком є дублювання інформації та необхідність оновлювати всі копії даних при зміні початкового значення.

**4. Як реалізувати ефективну пагінацію в MongoDB для великих обсягів даних?**

Для великих обсягів даних ефективно використовувати пагінацію на основі курсора. Замість великого значення skip можна використовувати останній отриманий ідентифікатор або дату та виконувати пошук наступної частини записів. Також потрібно створити відповідні індекси.

**5. Що таке патерн Bucket і для яких завдань він використовується?**

Bucket — це шаблон зберігання даних, за якого записи групуються в окремі документи за певним періодом або категорією. Він часто використовується для зберігання часових рядів, статистики та великої кількості подій.

**6. Як забезпечити консистентність даних при денормалізації в MongoDB?**

Для забезпечення консистентності потрібно правильно організувати оновлення дубльованих даних, використовувати атомарні операції, перевіряти дані перед записом та за необхідності застосовувати транзакції.

**7. Які стратегії індексування найбільш ефективні для блог-системи?**

Для блог-системи корисними є індекси за автором, категорією, датою публікації, статусом та тегами. Також можна використовувати унікальні індекси для імен користувачів, електронних адрес і адрес публікацій.

**8. Поясніть різницю між горизонтальним та вертикальним масштабуванням баз даних.**

Вертикальне масштабування передбачає збільшення ресурсів одного сервера, наприклад оперативної пам'яті або потужності процесора. Горизонтальне масштабування передбачає розподіл навантаження між кількома серверами.

**9. Як реалізувати транзакції в MongoDB і які обмеження вони мають?**

Транзакції в MongoDB дозволяють виконувати декілька операцій як одну логічну операцію. Для цього використовують сесії та методи startTransaction(), commitTransaction() і abortTransaction(). Багатодокументні транзакції потребують відповідного середовища, наприклад replica set або sharded cluster, і можуть створювати додаткове навантаження.

**10. Які метрики продуктивності важливі при порівнянні реляційних та документних баз даних?**

Основними метриками є час виконання запитів, швидкість читання та запису, пропускна здатність, використання процесора й оперативної пам'яті, обсяг індексів та здатність системи обробляти велику кількість одночасних запитів.