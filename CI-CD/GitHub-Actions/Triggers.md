# Тригери (`on:`) та Ручний запуск

## Три рівні керування

| Ключ | За що відповідає |
| --- | --- |
| `on:` | **Коли** запускається весь workflow (подія) |
| `needs:` | **У якому порядку** йдуть `jobs` (залежності) |
| `if:` | **За якої умови** виконається `job` або `step` |

---

## Основні тригери та фільтри

| Ключ | Призначення |
| --- | --- |
| `push` | Запуск при пуші в указані гілки |
| `pull_request` | Запуск при відкритті/оновленні PR у цільову гілку |
| `workflow_dispatch` | Ручний запуск кнопкою **Run workflow** на GitHub |
| `schedule` | Запуск за розкладом (`cron` у UTC) |
| `branches: [main]` | Фільтр гілки (для PR — **цільова** гілка) |
| `paths: ['app/**']` | Тільки якщо змінилися файли за цим шляхом |
| `paths-ignore: ['docs/**']` | Пропускати зміни лише в цих шляхах |

```yaml
on:
  pull_request:
    branches: [main]
    paths:
      - 'app/**'
```

- `branches` і `paths` працюють разом через **«І»** (мають збігтися обидва).
- `push` і `pull_request` працюють одразу з будь-якої гілки (ще до мерджу PR).
- `workflow_dispatch` і `schedule` з'являються **тільки після мерджу файлу в `main`**.

---

## `workflow_dispatch`, `inputs` та безпечний `env:`

| Ключ | Призначення |
| --- | --- |
| `inputs` | Поля форми перед ручним запуском |
| `type: choice` | Випадаючий список (`options`) |
| `required: true` | Обов'язкове поле |
| `default: dev` | Значення за замовчуванням |
| `${{ inputs.<name> }}` | Вибране користувачем значення |
| `env:` | Передає значення в змінну середовища для `run:` |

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

> **Правило безпеки:** ніколи не вставляй `${{ inputs.<name> }}` напряму в `run:` — завжди передавай через блок `env:` і читай у Bash як `"$VAR"`.
