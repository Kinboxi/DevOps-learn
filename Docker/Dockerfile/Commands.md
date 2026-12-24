# Dockerfile

Dockerfile описує, як зібрати образ: базовий образ, файли, залежності та команду запуску.

## Основні інструкції

```text
FROM <image>:<tag>           — вибрати базовий образ
WORKDIR /app                 — задати робочий каталог
COPY <source> <destination>  — скопіювати файли з контексту збірки
RUN <command>                — виконати команду під час збірки
ENV <name>=<value>           — задати змінну середовища
ARG <name>=<value>           — задати параметр збірки
EXPOSE <port>                — зазначити порт застосунку
USER <user>                  — задати користувача для наступних інструкцій
ENTRYPOINT ["executable"]    — задати основну програму контейнера
CMD ["argument"]             — задати стандартні аргументи або команду
```

`RUN` працює під час збірки. `CMD` та `ENTRYPOINT` визначають запуск контейнера. `EXPOSE` самостійно не публікує порт — для цього потрібен `-p`.

## Приклад

```dockerfile
FROM nginx:alpine
COPY ./site/ /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Папка `site` з HTML-файлами має лежати поруч із Dockerfile.

## Збірка та запуск

```text
docker build -t <image>:<tag> .                            — зібрати образ із поточного каталогу
docker build -f <file> -t <image>:<tag> .                  — вказати інший Dockerfile
docker build --build-arg <name>=<value> .                  — передати параметр ARG
docker run -d -p 8080:80 --name <container> <image>:<tag>  — запустити контейнер
```

Крапка `.` задає контекст збірки. `.dockerignore` виключає з нього зайві файли.
