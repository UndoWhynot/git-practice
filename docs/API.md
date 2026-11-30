# API

Описание REST API для TODO-приложения (учебный пример).

Базовый адрес: http://localhost:8000

## Аутентификация

Каждый запрос должен содержать заголовок:

Authorization: Bearer <token>
## GET /api/tasks

Возвращает список задач.

Query-параметры

| Параметр | Тип | Описание |
|---|---|---|
| done | boolean | Фильтр по статусу выполнения |
| limit | integer | Максимум задач в ответе (по умолчанию 20) |

Ответ 200

{
  "tasks": [
    { "id": 1, "title": "Buy milk", "done": false },
    { "id": 2, "title": "Write report", "done": true }
  ]
}
Пример

curl -H "Authorization: Bearer <token>" "http://localhost:8000/api/tasks?done=false&limit=10"
## POST /api/tasks

Создаёт задачу.

Тело запроса

{
  "title": "Buy milk"
}
Ответ 201

{
  "id": 3,
  "title": "Buy milk",
  "done": false
}
Пример

curl -X POST http://localhost:8000/api/tasks \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Buy milk"}'
## GET /api/tasks/{id}

Возвращает одну задачу.

Path-параметр: id — номер задачи (integer).

Ответ 200

{
  "id": 1,
  "title": "Buy milk",
  "done": false
}
Ответ 404

{
  "error": "Task not found"
}
Пример

curl -H "Authorization: Bearer <token>" http://localhost:8000/api/tasks/1
## Коды ответов

| Код | Значение |
|---|---|
| 200 | Успешно |
| 201 | Задача создана |
| 400 | Неверный запрос (например, нет поля title) |
| 401 | Нет или неверный токен |
| 404 | Задача не найдена |