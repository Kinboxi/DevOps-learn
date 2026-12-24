# Docker Volumes

Volumes зберігають дані незалежно від контейнера.

## Основні команди

```text
docker volume create <name>     — створити volume
docker volume ls                — показати всі volumes
docker volume inspect <name>    — переглянути інформацію
docker volume rm <name>         — видалити volume
docker volume prune             — видалити невикористовувані volumes
```

## Підключення до контейнера

```bash
# Варіант --mount
docker run -d --name <container> --mount type=bind,source=/path/on/host,destination=/path/in/container nginx

# Короткий варіант -v
docker run -d --name <container> -v /path/on/host:/path/in/container nginx
```

`source` — шлях на хості. `destination` — шлях усередині контейнера.


