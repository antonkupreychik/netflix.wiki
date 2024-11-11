# Rating Service

## Описание таблиц

Таблица `review`

![image.png](Rating%20Service%2013bf09a12cfb8087a525f1ae47e80e07/image.png)

## Скрипт для генерации

```sql
-- Подключаем расширение для генерации UUID, если оно ещё не включено
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Таблица Review для хранения отзывов и рейтингов
CREATE TABLE Review (
    review_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),      -- Уникальный ID отзыва
    content_id UUID NOT NULL,                                   -- ID контента
    user_id UUID NOT NULL,                                      -- ID пользователя
    rating INTEGER CHECK (rating >= 1 AND rating <= 10),        -- Рейтинг от 1 до 10
    comment TEXT,                                               -- Текст отзыва
    review_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,            -- Дата создания отзыва
    UNIQUE (content_id, user_id)                                -- Один отзыв на контент от одного пользователя
);
```

## Скрипт для наполнения данных

```sql
-- Пример вставки отзывов с оценками
INSERT INTO Review (content_id, user_id, rating, comment)
VALUES
    (uuid_generate_v4(), uuid_generate_v4(), 8, 'Отличный фильм с интересным сюжетом!'),
    (uuid_generate_v4(), uuid_generate_v4(), 9, 'Смотрел с большим удовольствием, рекомендую.'),
    (uuid_generate_v4(), uuid_generate_v4(), 7, 'Хороший фильм, но концовка предсказуема.'),
    (uuid_generate_v4(), uuid_generate_v4(), 10, 'Шедевр! Один из лучших фильмов, что я видел.'),
    (uuid_generate_v4(), uuid_generate_v4(), 6, 'Слишком затянуто, но в целом неплохо.');
```

## Endpoint

1.	**POST /reviews** — создание нового отзыва.

**Тело запроса**: `{ "content_id": "UUID", "user_id": "UUID", "rating": int, "comment": "string" }`

**Ответ**: статус 201 Created с данными созданного отзыва.

2.	**GET /reviews/content/{contentId}** — получение всех отзывов для конкретного контента.

**Параметр пути**: contentId — UUID контента.

**Ответ**: массив отзывов `{ "review_id": "UUID", "user_id": "UUID", "rating": int, "comment": "string", "review_date": "timestamp" }.`

3.	**GET /reviews/user/{userId}** — получение всех отзывов пользователя.

**Параметр пути**: userId — UUID пользователя.

**Ответ**: массив отзывов, оставленных пользователем.

4.	**PUT /reviews/{reviewId}** — обновление отзыва.

**Параметр пути**: reviewId — UUID отзыва.

**Тело запроса**: `{ "rating": int, "comment": "string" }`

**Ответ**: обновлённый отзыв.

5.	**DELETE /reviews/{reviewId}** — удаление отзыва.

**Параметр пути**: reviewId — UUID отзыва.

**Ответ**: статус 204 No Content.

6.	**GET /reviews/average-rating/{contentId}** — получение среднего рейтинга для контента.

**Параметр пути**: contentId — UUID контента.

**Ответ**: `{ "content_id": "UUID", "average_rating": float }`