# Taski

Для локальной установки требуется Docker Compose. В корне Taski создайте .env из .env.example, если файла ещё нет. Задайте разные случайные значения для POSTGRES_PASSWORD и SECRET_KEY. Внутренний адрес базы задаёт DB_HOST=db.

```bash
docker compose up -d --build
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py collectstatic --noinput
docker compose ps -a
```

Приложение доступно на http://localhost:8000/. Для сборки интерфейса на компьютере можно выполнить `(cd frontend && npm ci && npm run build)`, затем `docker compose -f docker-compose.yml -f docker-compose.local.yml up -d --build`. Данные PostgreSQL находятся в томе pg_data16. Команда `docker compose stop` остановит сервисы и сохранит тома.

В облегчённой конфигурации docker-compose.local.yml Taski использует отдельный том SQLite для экономии места. Для миграций, сбора статики и перезапуска в этом режиме используйте тот же набор файлов Compose.

```bash
docker compose -f docker-compose.yml -f docker-compose.local.yml exec backend python manage.py migrate
docker compose -f docker-compose.yml -f docker-compose.local.yml exec backend python manage.py collectstatic --noinput
```

Основная конфигурация рассчитана на PostgreSQL 16. Для перехода со старого PostgreSQL 13 используйте новый том и перенос данных через дамп.
