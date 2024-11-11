# Content-service

![image.png](Content-service%2013bf09a12cfb80ab850cda035344b79b/image.png)

## Описание таблиц

Для **content-service** (в микросервисе, похожем на Netflix), база данных будет хранить информацию о контенте, например, фильмах и сериалах, жанрах, актёрах, рецензиях и т. д. Основными таблицами могут быть **Content** (с информацией о фильмах и сериалах), **Genre** (с жанрами), **Actor** (с актёрами), **Review** (с отзывами) и связующие таблицы для связи между ними. Рассмотрим схему подробнее.

**Основные таблицы и их связи**

1.	**Content** — основная таблица с информацией о фильмах, сериалах и т.п.

2.	**Genre** — таблица с жанрами контента.

3.	**Actor** — таблица с актёрами, участвовавшими в контенте.

4.	**Review** — таблица с отзывами от пользователей на контент.

5.	**Content_Genre** — промежуточная таблица для связи между контентом и жанрами (многие ко многим).

6.	**Content_Actor** — промежуточная таблица для связи между контентом и актёрами (многие ко многим).

**Схема базы данных:**

**1. Таблица `Content`**

| **content_id** | (PK, UUID) | уникальный идентификатор для каждого контента. |
| --- | --- | --- |
| **title** | (VARCHAR) | название фильма или сериала. |
| **description** | TEXT | описание контента |
| **release_date** | DATE | дата выпуска |
| **rating** | DECIMAL | средний рейтинг. |
| **type** |  (ENUM: “MOVIE”, “SERIES”): |  тип контента (фильм или сериал). |
| **duration** | INTEGER | продолжительность в минутах (можно оставить NULL для сериалов |

**2. Таблица `Genre`**

| **genre_id** | (PK, UUID) | уникальный идентификатор жанра. |
| --- | --- | --- |
| **name** |  (VARCHAR) | название жанра, например, “Драма”, “Комедия”. |

**3. Таблица `Actor`**

| **actor_id** | (PK, UUID) |  уникальный идентификатор актёра. |
| --- | --- | --- |
| **name** | VARCHAR | имя актёра. |
| **birth_date** | DATE | дата рождения. |
| **biography** | TEXT | краткая биография актёра (опционально). |

**4. Таблица `Review`**

| **review_id** | (PK, UUID) | уникальный идентификатор отзыва. |
| --- | --- | --- |
| **content_id** | (FK, UUID) | ссылка на контент. |
| **user_id** | (UUID) | идентификатор пользователя, оставившего отзыв (может приходить из auth-service). |
| **rating** | (INTEGER) | оценка от пользователя (например, от 1 до 10). |
| **comment** | (TEXT) | комментарий пользователя. |
| **review_date** | (TIMESTAMP) | дата и время оставления отзыва. |

**5. Таблица `Content_Genre`**

| **content_id** | (FK, UUID) | ссылка на контент. |
| --- | --- | --- |
| **genre_id** | (FK, UUID) |  ссылка на жанр. |

**6. Таблица `Content_Actor`**

| **content_id** | (FK, UUID) | ссылка на контент |
| --- | --- | --- |
| **actor_id** | (FK, UUID) | ссылка на актёра. |

## Скрипт создания таблицы

```sql
-- Таблица Content
CREATE TABLE Content (
    content_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    title TEXT NOT NULL,
    description TEXT,
    release_date DATE,
    rating NUMERIC(3, 2),
    type TEXT CHECK (type IN ('MOVIE', 'SERIES')) NOT NULL,
    duration INTEGER
);

-- Таблица Genre
CREATE TABLE Genre (
    genre_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name TEXT NOT NULL
);

-- Таблица Actor
CREATE TABLE Actor (
    actor_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name TEXT NOT NULL,
    birth_date DATE,
    biography TEXT
);

-- Таблица Content_Genre (связь "многие ко многим" между Content и Genre)
CREATE TABLE Content_Genre (
    content_id UUID REFERENCES Content(content_id) ON DELETE CASCADE,
    genre_id UUID REFERENCES Genre(genre_id) ON DELETE CASCADE,
    PRIMARY KEY (content_id, genre_id)
);

-- Таблица Content_Actor (связь "многие ко многим" между Content и Actor)
CREATE TABLE Content_Actor (
    content_id UUID REFERENCES Content(content_id) ON DELETE CASCADE,
    actor_id UUID REFERENCES Actor(actor_id) ON DELETE CASCADE,
    PRIMARY KEY (content_id, actor_id)
);
```

## Скрипт для наполнения данных

```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Добавим жанры
INSERT INTO Genre (genre_id, name) VALUES
    (uuid_generate_v4(), 'Драма'),
    (uuid_generate_v4(), 'Комедия'),
    (uuid_generate_v4(), 'Фантастика'),
    (uuid_generate_v4(), 'Приключения'),
    (uuid_generate_v4(), 'Ужасы');

-- Добавим фильмы и сериалы в таблицу Content
INSERT INTO Content (content_id, title, description, release_date, rating, type, duration) VALUES
    (uuid_generate_v4(), 'Inception', 'A mind-bending thriller about dreams within dreams.', '2010-07-16', 8.8, 'MOVIE', 148),
    (uuid_generate_v4(), 'The Office', 'A comedy series about everyday office life.', '2005-03-24', 8.9, 'SERIES', NULL),
    (uuid_generate_v4(), 'The Matrix', 'A sci-fi classic about a dystopian future and virtual reality.', '1999-03-31', 8.7, 'MOVIE', 136),
    (uuid_generate_v4(), 'Stranger Things', 'A horror and sci-fi series about mysterious events in a small town.', '2016-07-15', 8.7, 'SERIES', NULL),
    (uuid_generate_v4(), 'Interstellar', 'A space exploration movie about saving humanity.', '2014-11-07', 8.6, 'MOVIE', 169);

-- Добавим актёров
INSERT INTO Actor (actor_id, name, birth_date, biography) VALUES
    (uuid_generate_v4(), 'Leonardo DiCaprio', '1974-11-11', 'An American actor and producer. Known for Inception, Titanic.'),
    (uuid_generate_v4(), 'Keanu Reeves', '1964-09-02', 'Canadian actor known for roles in The Matrix and John Wick.'),
    (uuid_generate_v4(), 'Winona Ryder', '1971-10-29', 'American actress known for roles in Stranger Things and Beetlejuice.'),
    (uuid_generate_v4(), 'Steve Carell', '1962-08-16', 'American actor and comedian known for The Office.'),
    (uuid_generate_v4(), 'Matthew McConaughey', '1969-11-04', 'American actor known for Interstellar and Dallas Buyers Club.');
```

## **Основные API Endpoint-ы**

1.	**POST /content** — создание нового контента (фильма или сериала).

•	**Тело запроса**:

```json
{
  "title": "string",
  "description": "string",
  "release_date": "YYYY-MM-DD",
  "duration_minutes": integer,
  "genres": ["string"],
  "actors": ["string"]
}
```

•	**Ответ**: статус 201 Created с данными созданного контента.

2.	**GET /content/{contentId}** — получение информации о конкретном контенте.

•	**Параметр пути**: contentId — UUID контента.

•	**Ответ**: данные о контенте

```json
{
  "content_id": "UUID",
  "title": "string",
  "description": "string",
  "release_date": "YYYY-MM-DD",
  "duration_minutes": integer,
  "genres": ["string"],
  "actors": ["string"]
}
```

3.	**GET /content** — получение списка всего контента с фильтрацией.

•	**Параметры запроса**:

•	title — фильтрация по названию (частичное совпадение).

•	genre — фильтрация по жанру.

•	actor — фильтрация по актёру.

•	sort — сортировка (по названию, дате выхода, длительности и т.д.).

•	**Ответ**: список контента, соответствующего критериям

```json
[
  {
    "content_id": "UUID",
    "title": "string",
    "description": "string",
    "release_date": "YYYY-MM-DD",
    "duration_minutes": integer
  },
]
```

4.	**PUT /content/{contentId}** — обновление данных о контенте.

•	**Параметр пути**: contentId — UUID контента.

•	**Тело запроса**: частично или полностью обновляемые данные о контенте

```json
{
  "title": "string",
  "description": "string",
  "release_date": "YYYY-MM-DD",
  "duration_minutes": integer,
  "genres": ["string"],
  "actors": ["string"]
}
```

•	**Ответ**: обновлённые данные о контенте.

5.	**DELETE /content/{contentId}** — удаление контента.

•	**Параметр пути**: contentId — UUID контента.

•	**Ответ**: статус 204 No Content при успешном удалении.

6.	**POST /actors** — добавление актёра.

•	**Тело запроса**:

```json
{
  "name": "string",
  "date_of_birth": "YYYY-MM-DD",
  "biography": "string"
}
```

•	**Ответ**: статус 201 Created с данными добавленного актёра.

7.	**GET /actors/{actorId}** — получение информации об актёре.

•	**Параметр пути**: actorId — UUID актёра.

•	**Ответ**: данные об актёре

```json
{
  "actor_id": "UUID",
  "name": "string",
  "date_of_birth": "YYYY-MM-DD",
  "biography": "string"
}
```

8.	**GET /genres** — получение списка всех жанров.

•	**Ответ**: список жанров

```json
[
  {
    "genre_id": "UUID",
    "name": "string"
  },
  ...
]
```

**Дополнительные API для связи контента с жанрами и актёрами**

1.	**POST /content/{contentId}/genres** — добавление жанров к контенту.

•	**Параметр пути**: contentId — UUID контента.

•	**Тело запроса**: массив UUID жанров

```json
["UUID1", "UUID2", "UUID3"]
```

2.	**POST /content/{contentId}/actors** — добавление актёров к контенту.

•	**Параметр пути**: contentId — UUID контента.

•	**Тело запроса**: массив UUID актёров

```json
["UUID1", "UUID2", "UUID3"]
```

Эти API покрывают основные операции для управления контентом, включая добавление, редактирование, удаление, а также управление жанрами и актёрами.