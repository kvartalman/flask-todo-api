# Flask Todo API

Простой REST API для управления задачами (TODO list).

## Технологии

- Python 3
- Flask
- JSON

## Endpoints

- `GET /api/todos` - получить все задачи
- `GET /api/todos/<id>` - получить одну задачу
- `POST /api/todos` - создать задачу
- `PUT /api/todos/<id>` - обновить задачу
- `DELETE /api/todos/<id>` - удалить задачу

## Установка

1. Клонировать репозиторий
2. Установить зависимости: `pip install -r requirements.txt`
3. Запустить: `python app.py`
4. Открыть: `http://localhost:5000/api/todos`

## Автор

[Ваше имя]
```

**Сохраните!**

---

## Шаг 6: Сделайте первый commit

### 6.1. Добавьте все файлы

**В PyCharm, меню:** `Git` → `Commit` (или `Ctrl+K`)

**Откроется окно Commit.**

### 6.2. Выберите файлы для commit

**Поставьте галочки на:**
- ✅ `app.py`
- ✅ `.gitignore`
- ✅ `requirements.txt`
- ✅ `README.md`

**НЕ добавляйте:**
- ❌ `.idea/` (папка PyCharm)
- ❌ `__pycache__/`
- ❌ `venv/` или `env/`

(Они должны автоматически игнорироваться через .gitignore)

### 6.3. Напишите commit message

**В поле "Commit Message":**
```
Initial commit: Flask Todo API
```

### 6.4. Нажмите `Commit`

✅ **Первый commit создан!**

---

## Шаг 7: Подключите GitHub репозиторий

### 7.1. Вернитесь на страницу GitHub

Та страница где вы создали репозиторий. Там есть инструкции.

**Найдите раздел:** "…or push an existing repository from the command line"

**Скопируйте URL** — выглядит так:
```
https://github.com/ваш-username/flask-todo-api.git