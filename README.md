# КТ4 — Docker Compose: API + PostgreSQL

Автор: Abdulatipov
Группа: 3П2

## Тема проекта

Сервис онлайн-записи к врачу.

## Используемые технологии

- C# и .NET 8
- PostgreSQL 16
- Docker
- Docker Compose
- Npgsql

## Запуск проекта

docker compose up -d --build
docker compose ps

## Проверка API

curl --noproxy '*' http://127.0.0.1:8080/health

## Создание записи (POST)

curl --noproxy '*' -X POST http://127.0.0.1:8080/appointments -H "Content-Type: application/json" -d '{"doctor":"Терапевт","time":"10:00"}'

## Получение записей (GET)

curl --noproxy '*' http://127.0.0.1:8080/appointments

## Изменение записи (PUT)

curl --noproxy '*' -X PUT http://127.0.0.1:8080/appointments/1 -H "Content-Type: application/json" -d '{"doctor":"Терапевт","time":"11:00"}'

## Удаление записи (DELETE)

curl --noproxy '*' -X DELETE http://127.0.0.1:8080/appointments/2

В запросах PUT и DELETE нужно использовать ID существующих записей.

## Проверка сохранения данных

docker compose down
docker compose up -d
curl --noproxy '*' http://127.0.0.1:8080/appointments

docker compose exec db psql -U postgres -d app -c "SELECT * FROM appointments;"

## Просмотр логов

docker compose logs

## Хранение данных

Данные PostgreSQL сохраняются в volume db_data.
API подключается к базе данных через сеть backend
по имени сервиса db.

## Результат

Все CRUD-операции проверены.
После перезапуска контейнеров данные сохраняются.
