# Практическая работа № 8 - Анастасиади Д.Е. ПИМО-01-25

Тема: Работа с MongoDB - подключение, создание коллекции, CRUD-операции

## Требования

- Go ≥ 1.21
- Docker или установленный MongoDB Server (и MongoDB Shell)
- curl/Postman для тестирования API

## Структура проекта

```
pz8-mongo/
├── cmd/
│   └── api/
│       └── main.go
├── internal/
│   ├── db/
│   │   └── mongo.go
│   └── notes/
│       ├── handler.go
│       ├── model.go
│       └── repo.go
├── misc/
├── .env.example
├── go.mod
└── README.md
```

---

## Настройка переменных окружения

Создайте файл `.env` на основе `.env.example` и укажите параметры подключения к MongoDB:

```env
MONGO_URI=mongodb://localhost:27017
MONGO_DB=pz8
MONGO_USER=root
MONGO_PASS=secret
HTTP_ADDR=:8080

# Если требуется подключение с аутентификацией, файл .env должен выглядеть так:
# MONGO_URI=mongodb://root:secret@localhost:27017/?authSource=admin
# MONGO_DB=pz8
# MONGO_USER=root
# MONGO_PASS=secret
# HTTP_ADDR=:8080
```

- `MONGO_URI` — строка подключения к MongoDB (обычно `mongodb://localhost:27017` для локального запуска или через Docker).
- `MONGO_DB` — имя базы данных для хранения заметок.
- `MONGO_USER` — имя пользователя MongoDB (если требуется).
- `MONGO_PASS` — пароль пользователя MongoDB (если требуется).
- `HTTP_ADDR` — порт, на котором заупщено приложение.

---

## Команды запуска

### Запуск MongoDB в Docker

```sh
docker compose up -d
```

### Копирование файла переменных окружения

```sh
cp .env.example .env
```
**PowerShell:**
```powershell
Copy-Item .env.example .env
```

### Запуск приложения

```sh
go run ./cmd/api
```

---

## Скриншоты

Создание заметки
```sh
curl -Method POST http://localhost:8080/api/v1/notes `
  -ContentType "application/json" `
  -Body '{"title":"First note","content":"Hello Mongo!"}'
```
![](misc/create.png)

Создание заметки с TTL
```sh
curl -Method POST http://localhost:8080/api/v1/notes `
  -ContentType "application/json" `
  -Body '{"title":"Expiring note","content":"I am dying!","ttl_seconds":60}'
```
![](misc/create_with_ttl.png)

Получение списка заметок с фильтрацией и пагинацией
```sh
curl "http://localhost:8080/api/v1/notes?limit=5&skip=0&q=first"
```
![](misc/get.png)

Получение заметки по id
```sh
curl http://localhost:8080/api/v1/notes/<id>
```
![](misc/get_by_id.png)

Обновление заметки
```sh
curl -Method PATCH http://localhost:8080/api/v1/notes/<id> `
  -ContentType "application/json" `
  -Body '{"content":"Hello Mongo! got updated"}'
```
![](misc/update.png)

Удаление заметки
```sh
curl -Method DELETE http://localhost:8080/api/v1/notes/<id>
```
![](misc/delete.png)


Получение статистики по коллекции
```sh
curl 'http://localhost:8080/api/v1/notes/stats'
```
![](misc/stats.png)

## Отладка и типовые ошибки

- **connection refused / i/o timeout** — проверьте, что контейнер с MongoDB запущен и порт 27017 проброшен.
- **Аутентификация** — используйте параметр подключения `?authSource=admin` и правильные значения `MONGO_USER`/`MONGO_PASS`.
- **duplicate key error** — сработал уникальный индекс по `title`. В случае такой ошибки API возвращает HTTP 409 при создании заметки.
- **invalid ObjectID** — при неверном id возвращается HTTP 404 (ошибка мапится на ErrNotFound).
- **CORS** (если тестируете из браузера) — добавьте middleware CORS или используйте curl/Postman.

---