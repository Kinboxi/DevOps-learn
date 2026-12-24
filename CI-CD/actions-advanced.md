# GitHub Actions: Просунуте

Складні пайплайни керуються через залежності між `jobs`, черги `concurrency`, ліміти часу та передачу змінних.

## Основні ключі

```text
needs: [a, b]              — чекати jobs a і b (впала хоч одна -> skipped)
if: always()               — виконати навіть при падінні (лише для summary)
needs.<job>.result         — статус залежної job (success, failure, skipped)
timeout-minutes: 5         — жорсткий ліміт часу для job
concurrency:               — одна черга на групу (workflow + ref)
cancel-in-progress: true   — скасувати старий запуск PR (для prod строго false)
>> "$GITHUB_ENV"           — передати змінну у наступні кроки тієї самої job
>> "$GITHUB_OUTPUT"        — передати значення через outputs між jobs
```

## Приклад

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

`${{ inputs.<name> }}` завжди передавай у `run:` через `env:`. Пріоритет `env:`: workflow → job → step (перемагає найближчий).
