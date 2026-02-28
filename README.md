# demo_2026_shoes

Проект магазина обуви на Django + PostgreSQL.

## 1. Что нужно установить

- Python 3.10+
- PostgreSQL 14+ (или совместимая версия)
- `psql` в PATH

## 2. Установка зависимостей

Из корня репозитория:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 3. Подготовка базы данных

В проекте ожидается БД:

- имя: `shoe_shop`
- пользователь: `postgres`
- пароль: `postgres`
- хост: `localhost`
- порт: `5432`

Эти значения уже указаны в [shoesproject/settings.py](shoesproject/shoesproject/settings.py).

Создание БД и импорт готовой структуры/данных:

```bash
psql -U postgres -c "CREATE DATABASE shoe_shop;"
psql -U postgres -d shoe_shop -f "задания_модуль1/scriptdb.sql"
```

## 4. Подготовка служебных таблиц Django

Нужна таблица сессий для входа пользователей:

```bash
cd shoesproject
python manage.py migrate sessions
```

## 5. Запуск backend (Django)

```bash
cd shoesproject
python manage.py runserver
```

Сайт будет доступен по адресу:

- http://127.0.0.1:8000/

## 6. Тестовые учетные записи (из дампа)

- Администратор: `94d5ous@gmail.com` / `uzWC67`
- Менеджер: `1diph5e@tutanota.com` / `8ntwUp`
- Также доступен вход как гость на странице логина.

## 7. Если «не работает CSS»

1. Запускайте проект через Django-сервер, а не открытием HTML-файла напрямую.
2. Проверьте, что CSS открывается в браузере:  
   http://127.0.0.1:8000/static/css/style.css
3. Сделайте hard refresh (`Ctrl+F5` / `Cmd+Shift+R`).
