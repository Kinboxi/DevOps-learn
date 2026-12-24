# GitHub Actions: Просунуте

Коли в пайплайні кілька `jobs`, їхній порядок, чергу, ліміти часу та передачу даних між кроками контролюють окремими ключами.

## Керування запуском (`jobs`)

| Ключ | Навіщо потрібен |
| --- | --- |
| `needs: [a, b]` | Чекати завершення `a` і `b` (якщо впала хоч одна — ця пропуститься) |
| `if: always()` | Виконати `job` навіть при падінні (для summary, **не** для deploy) |
| `needs.<job>.result` | Статус попередньої `job`: `success`, `failure`, `cancelled`, `skipped` |
| `timeout-minutes: 5` | Жорсткий ліміт часу, щоб завислий крок не спалив хвилини |
| `concurrency:` | Одна черга запусків на групу (напр. один PR) |
| `cancel-in-progress: true` | Скасувати старий запуск PR (для **production** строго `false`) |

## Передача змінних

| Спосіб | Куди передає |
| --- | --- |
| `>> "$GITHUB_ENV"` | У наступні **кроки** тієї самої `job` |
| `>> "$GITHUB_OUTPUT"` | У `job outputs:` → потім у `needs.<job>.outputs` (між різними `jobs`) |

Пріоритет `env:` зверху вниз: **workflow → job → step** (перемагає найближчий до `run:`).

## Повний приклад із поясненням

```yaml
name: Advanced Demo

on:
  workflow_dispatch:                         # Ручний запуск кнопкою Run workflow
    inputs:
      target_env:                            # Вхідний параметр
        type: choice                         # Випадаючий список
        options: [dev, staging]              # Дозволені значення
        default: dev                         # Значення за замовчуванням
        required: true                       # Обов'язкове поле

permissions: {}                              # Права не потрібні

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}  # Одна черга на гілку
  cancel-in-progress: true                   # Новий запуск скасовує старий

jobs:
  prepare:
    runs-on: ubuntu-24.04
    timeout-minutes: 5                       # Максимум 5 хвилин
    outputs:                                 # Відкриваємо значення для інших jobs
      chosen: ${{ steps.pick.outputs.env }}  # Беремо з кроку з id: pick
    steps:
      - id: pick                             # Даємо кроку id
        env:
          TARGET_ENV: ${{ inputs.target_env }}  # Безпечно передаємо через env:
        run: |
          echo "env=$TARGET_ENV" >> "$GITHUB_OUTPUT"  # Передаємо далі в outputs

  summary:
    needs: [prepare]                         # Чекати завершення prepare
    if: always()                             # Запустити навіть якщо prepare впав
    runs-on: ubuntu-24.04
    steps:
      - env:
          RESULT: ${{ needs.prepare.result }}         # Статус prepare
          CHOSEN: ${{ needs.prepare.outputs.chosen }} # Значення з prepare
        run: |
          printf 'Status: %s\n' "$RESULT"
          printf 'Target: %s\n' "$CHOSEN"
```

`${{ inputs.<name> }}` завжди передавай у `run:` через блок `env:`, а не вставляй напряму в shell-команду (захист від ін'єкцій).
