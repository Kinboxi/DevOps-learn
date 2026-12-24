# Docker Network

Docker networks забезпечують взаємодію контейнерів між собою.

## Основні команди

```text
docker network ls                                — показати всі мережі
docker network create <network>                 — створити мережу
docker network rm <network>                    — видалити мережу
docker network inspect <network>               — переглянути інформацію
docker network connect <network> <container>   — під'єднати контейнер
docker network disconnect <network> <container> — від'єднати контейнер
```

## Запуск контейнера в мережі

```bash
docker run --network <network> -d nginx
```

Перед використанням `--network` переконайся, що мережа вже існує: `docker network ls`.

