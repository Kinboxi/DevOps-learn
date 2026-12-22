# GitHub Actions

Кожна `job` запускається на чистій віртуальній машині (Runner) з порожньою робочою папкою.

## Основні ключі workflow

```text
name:                      — назва workflow у вкладці Actions
on:                        — коли запускається workflow (тригер)
permissions:               — права GitHub-токена ({} або { contents: read })
jobs:                      — список задач (кожна на окремому раннері)
runs-on: ubuntu-24.04      — ОС віртуальної машини (раннера)
steps:                     — кроки всередині job (виконуються по черзі)
uses: / with:              — виклик готового action і його параметри
env:                       — змінні середовища для кроку
run:                       — bash-команди (| для кількох рядків)
needs: / if:               — залежність між jobs / умова запуску
```

## Тригери та checkout

```text
push                       — запуск при пуші в указані гілки
pull_request               — запуск при відкритті/оновленні PR у цільову гілку
workflow_dispatch          — ручний запуск кнопкою Run workflow
schedule                   — запуск за розкладом (cron у UTC)
branches: [main]           — фільтр гілки (для PR це цільова гілка)
paths: ['app/**']          — запуск тільки якщо змінилися файли за цим шляхом
actions/checkout@v6.0.2    — завантажити код у workspace (діє на всю job)
persist-credentials: false — видалити GitHub-токен після checkout (безпека)
fetch-depth: 0             — завантажити всю історію Git (дефолт 1)
```

`branches` і `paths` працюють разом через «І». `workflow_dispatch` і `schedule` з'являються лише після мерджу файлу в `main`.

## Приклад workflow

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

`test -f` перевіряє існування файлу (навіть порожнього), а `test -s` — що файл існує і не порожній.

## Ручний запуск (`workflow_dispatch`)

```yaml
on:
  workflow_dispatch:
    inputs:
      target_env:
        type: choice
        options: [dev, staging]
        default: dev
        required: true

permissions: {}

jobs:
  diag:
    runs-on: ubuntu-24.04
    steps:
      - env:
          TARGET_ENV: ${{ inputs.target_env }}
        run: printf 'Target: %s\n' "$TARGET_ENV"
```

`${{ inputs.<name> }}` завжди передавай у `run:` через блок `env:`, а не напряму в команду.

## Граф, `concurrency` та змінні

```text
needs: [a, b]              — чекати jobs a і b (впала хоч одна -> skipped)
if: always()               — виконати job навіть при падінні (для summary, не для deploy!)
needs.<job>.result         — статус залежної job (success, failure, cancelled, skipped)
timeout-minutes: 5         — жорсткий ліміт часу для job
concurrency:               — одна черга на групу (group: ${{ github.workflow }}-${{ github.ref }})
cancel-in-progress: true   — скасувати старий запуск PR (для production строго false!)
>> "$GITHUB_ENV"           — передати змінну у наступні кроки тієї самої job
>> "$GITHUB_OUTPUT"        — передати значення з кроку (id) -> job outputs: -> needs.<job>.outputs
```

`env:` перекривається зверху вниз: workflow → job → step (перемагає найближчий до `run:`).
