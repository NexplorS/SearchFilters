# SearchFilters

Учебный проект на Django REST Framework: API библиотеки книг с поиском, фильтрацией и сортировкой. Книги разделены по категориям и отмечаются как прочитанные или нет.

## Возможности
- Список книг, добавление, изменение и удаление (CRUD).
- Поиск книги по `id`.
- Поиск по названию книги и названию категории.
- Сортировка списка по любому полю.
- SQL-файл с тестовыми данными: 10 категорий и 30 книг.
- Панель администратора Django для книг и категорий.

## Технологии
- Python, Django, Django REST Framework
- django-filter
- PostgreSQL
- python-dotenv

## Запуск на Windows

1. Создай и включи виртуальное окружение, установи зависимости:

```powershell
python -m venv venv
venv\Scripts\activate
pip install django djangorestframework django-filter python-dotenv "psycopg[binary]"
```

2. Создай базу данных в PostgreSQL и файл `.env` в корне проекта (рядом с `manage.py`):

```env
SECRET_KEY=любая-длинная-случайная-строка
DATABASE_NAME=library
DATABASE_USER=postgres
DATABASE_PASSWORD=твой_пароль
DATABASE_HOST=localhost
DATABASE_PORT=5432
```

Случайный `SECRET_KEY` можно получить командой:

```powershell
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

3. Создай таблицы и запусти сервер:

```powershell
python manage.py migrate
python manage.py runserver
```

4. Чтобы заполнить базу тестовыми книгами, открой pgAdmin, выбери свою базу и выполни скрипт `vstavit_v_pgadmin.sql` в Query Tool.

## API

| Метод | Адрес | Что делает |
|---|---|---|
| GET | `/api/books/list/` | Список всех книг |
| POST | `/api/books/create/` | Добавить книгу |
| PUT / PATCH | `/api/books/update/{id}/` | Изменить книгу |
| DELETE | `/api/books/delete/{id}/` | Удалить книгу |
| GET | `/api/books/filter-by-id/?search={id}` | Найти книгу по `id` |
| GET | `/api/books/filter/?search={текст}` | Поиск по названию книги или категории |

Примеры:
- `/api/books/filter/?search=python` — книги, где в названии есть «python»
- `/api/books/filter/?search=Fantasy` — книги из категории Fantasy
- `/api/books/list/?ordering=-created_at` — сначала новые
- `/api/books/list/?ordering=title` — по алфавиту

### Поля книги
- `title` — название
- `description` — описание
- `is_read` — прочитана или нет (`true` / `false`)
- `category` — `id` категории
- `created_at` — заполняется автоматически

Категории добавляются через админку (`/admin/`) или SQL-скриптом.

## Структура
```
drf_test/                — настройки проекта и адреса
library/                 — приложение: модели, сериализаторы, представления
vstavit_v_pgadmin.sql    — тестовые данные для PostgreSQL
manage.py
```
