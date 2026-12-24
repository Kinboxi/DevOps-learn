# Docker Compose

Docker Compose керує групою контейнерів, описаних у `compose.yaml` або `docker-compose.yml`.

## Основні команди

```text
docker compose up             — створити та запустити сервіси
docker compose up -d          — запустити у background-режимі
docker compose down           — зупинити та видалити проєкт
docker compose ps             — показати стан сервісів
docker compose logs -f        — показати логи в реальному часі
docker compose restart        — перезапустити сервіси
docker compose pull           — завантажити нові образи
```

## Приклади

```bash
docker compose up -d
docker compose logs -f <service>
docker compose down
```

Команди запускаються з каталогу, де лежить файл Compose. Для іншого шляху використовується `-f path/to/compose.yaml`.
