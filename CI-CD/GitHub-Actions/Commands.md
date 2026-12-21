# GitHub Actions: Runner, Checkout та Тригери

Кожна `job` у GitHub Actions запускається на **чистій віртуальній машині (Runner)** з порожньою робочою папкою. Коду репозиторію там немає, поки ти сам його не завантажиш.

## Runner, `actions/checkout` та `permissions`

```text
actions/checkout@v6.0.2    — завантажує код репозиторію у workspace раннера (діє на всю job)
persist-credentials: false — видаляє GitHub-токен з .git/config після checkout (безпека)
fetch-depth: 0             — завантажити всю історію комітів (за замовчуванням 1 — тільки останній)
permissions: { contents: read } — мінімальні права: тільки читання коду
permissions: {}            — нуль прав (коли job не читає репозиторій і не робить checkout)
```

```yaml
permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-24.04
    steps:
      - name: Checkout repository
        uses: actions/checkout@v6.0.2
        with:
          persist-credentials: false
```

- `uses:` викликає готовий action; `with:` передає йому параметри.
- У YAML `[...]` — це **список**, а `{ key: value }` — це **словник (mapping)** в один рядок.

## Діагностика файлів і коміту в Bash

```text
git rev-parse --short HEAD — короткий SHA (7 символів) коміту, який зараз у workspace
test -f <file>             — exit 0, якщо файл існує (навіть порожній!)
test -s <file>             — exit 0, якщо файл існує І не порожній (> 0 байт)
uname -s                   — назва ОС раннера (наприклад, Linux)
date -u                    — поточний час у UTC (-u = UTC)
printf 'Target: %s\n' "$V" — надійний вивід тексту (%s = рядок, \n = новий рядок)
```

```bash
# У PR на GitHub Actions SHA може відрізнятися від локального коміту:
# Actions тестує тимчасовий merge-коміт (refs/pull/<N>/merge), а не голий head гілки.
git rev-parse --short HEAD
test -s notes.txt
```

## Три рівні керування запуском: `on:`, `needs:`, `if:`

```text
on:                        — КОЛИ запускається весь workflow (подія)
needs:                     — У ЯКОМУ ПОРЯДКУ запускаються jobs (залежності)
if:                        — ЗА ЯКОЇ УМОВИ виконається конкретна job або step
```

## Тригери (`on:`) та фільтри `branches` / `paths`

```text
push                       — запуск при пуші комітів у вказані гілки
pull_request               — запуск при відкритті/оновленні PR у цільову гілку
workflow_dispatch          — ручний запуск через кнопку "Run workflow" на GitHub
schedule                   — запуск за розкладом (cron у UTC)
branches: [main]           — фільтр гілки (для PR це ЦІЛЬОВА гілка, куди мерджимо)
paths: ['app/**']          — запуск лише якщо змінилися файли за цим шляхом (** = будь-яка глибина)
paths-ignore: ['docs/**']  — ігнорувати зміни лише в цих шляхах (обережно з required checks!)
```

```yaml
on:
  pull_request:
    branches: [main]
    paths:
      - 'app/**'
```

- `branches` і `paths` працюють разом через **«І»** (мають збігтися обидва).
- `push` і `pull_request` працюють одразу з будь-якої нової гілки (ще до мерджу PR).
- `workflow_dispatch` і `schedule` з'являються **тільки після того, як файл потрапить у `main`** (основну гілку).

## Ручний запуск (`workflow_dispatch`), `inputs` та безпечний `env:`

```text
inputs                     — поля форми, які GitHub показує перед ручним запуском
type: choice               — випадаючий список варіантів (options)
required: true             — обов'язкове поле
default: dev               — значення за замовчуванням
${{ inputs.<name> }}       — вираз GitHub Actions, куди підставляється вибір користувача
env:                       — YAML-блок кроку, який передає значення в змінну середовища Bash
```

```yaml
on:
  workflow_dispatch:
    inputs:
      target_env:
        description: 'Цільове середовище'
        required: true
        default: dev
        type: choice
        options:
          - dev
          - staging

permissions: {}

jobs:
  diag:
    runs-on: ubuntu-24.04
    steps:
      - name: Print info
        env:
          TARGET_ENV: ${{ inputs.target_env }}
        run: |
          uname -s
          date -u
          printf 'Target: %s\n' "$TARGET_ENV"
```

- **Золоте правило безпеки:** ніколи не підставляй `${{ inputs.<name> }}` напряму всередину `run:` — завжди передавай через блок `env:` (на рівні кроку, поруч із `name:` і `run:`) і читай у Bash як `"$VAR"`.
