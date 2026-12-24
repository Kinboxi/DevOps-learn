# GitHub Actions: Основи

Кожна `job` запускається на чистій віртуальній машині (Runner) з порожньою робочою папкою.

## Основні ключі та тригери

```text
name:                      — назва workflow у вкладці Actions
on:                        — тригер запуску workflow
permissions:               — права GitHub-токена ({} або { contents: read })
jobs:                      — список задач (кожна на окремому раннері)
runs-on: ubuntu-24.04      — ОС раннера
steps:                     — кроки всередині job (виконуються по черзі)
uses: / with:              — виклик готового action і його параметри
run:                       — bash-команди (| для кількох рядків)
push / pull_request        — запуск при пуші або оновленні PR
workflow_dispatch          — ручний запуск кнопкою Run workflow
schedule                   — запуск за розкладом (cron у UTC)
branches: [main]           — фільтр гілки (для PR це цільова гілка)
paths: ['app/**']          — фільтр шляхів файлів
actions/checkout@v6.0.2    — завантажити код у workspace
persist-credentials: false — видалити GitHub-токен після checkout
fetch-depth: 0             — завантажити всю історію Git (дефолт 1)
```

## Приклад

```yaml
on:
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v6.0.2
        with:
          persist-credentials: false
      - run: |
          git rev-parse --short HEAD
          test -s notes.txt
```

`branches` і `paths` працюють разом через «І». `workflow_dispatch` і `schedule` з'являються лише після мерджу файлу в `main`.
