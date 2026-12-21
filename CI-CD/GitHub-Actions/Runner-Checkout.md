# Runner, Checkout та Діагностика

Кожна `job` запускається на **чистому раннері** з порожньою папкою. Коду репозиторію там немає, поки ти не викличеш `actions/checkout`.

---

## Checkout та `permissions`

| Параметр | Що робить |
| --- | --- |
| `actions/checkout@v6.0.2` | Завантажує код репозиторію у workspace (на всю `job`) |
| `persist-credentials: false` | Видаляє GitHub-токен із `.git/config` після checkout |
| `fetch-depth: 0` | Завантажити всю історію Git (дефолт `1` — останній коміт) |
| `permissions: { contents: read }` | Мінімальні права: тільки читання коду |
| `permissions: {}` | Нуль прав (коли `checkout` не потрібен) |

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

`uses:` викликає готовий action, `with:` передає йому параметри.

---

## Команди діагностики в Bash

| Команда | Що робить |
| --- | --- |
| `git rev-parse --short HEAD` | Короткий SHA коміту у workspace |
| `test -f <file>` | `0`, якщо файл існує (навіть порожній) |
| `test -s <file>` | `0`, якщо файл існує **і не порожній** (`> 0` байт) |
| `uname -s` | Назва ОС раннера (наприклад, `Linux`) |
| `date -u` | Поточний час у UTC |
| `printf 'Target: %s\n' "$V"` | Надійний вивід тексту (`%s` — рядок, `\n` — перенос) |

```bash
git rev-parse --short HEAD
test -s notes.txt
```

> У PR на GitHub Actions SHA може відрізнятися від локального коміту: Actions тестує тимчасовий merge-коміт `refs/pull/<N>/merge`.
