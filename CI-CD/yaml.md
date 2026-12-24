# YAML

YAML — це текстовий формат для файлів налаштувань (GitHub Actions, `docker-compose.yml`). Вкладеність задається відступами у **2 пробіли** (клавіша `Tab` заборонена).

## 4 основні структури

### 1. Словник (`ключ: значення`)

```yaml
name: CI
retries: 3
enabled: true
```

### 2. Список (`- елемент`)

```yaml
branches:
  - main
  - dev
```

### 3. Список словників (найчастіше в `steps:`)

```yaml
steps:
  - name: Завантажити код
    uses: actions/checkout@v6.0.2
  - name: Запустити тести
    run: pytest
```

### 4. Вкладений словник / список (2 пробіли на рівень)

```yaml
on:
  pull_request:
    branches:
      - main
```

## Багаторядковий текст

- `|` — зберігає переноси рядків (для кількох команд підряд).
- `>` — склеює рядки в один через пробіл.

```yaml
run: |
  echo "Status: ready"
  python3 -m unittest
```

## 3 типові пастки

```yaml
# 1. Двокрапка з пробілом ': ' у рядку — обгорни в лапки '...'
msg: 'Status: ok'

# 2. Число на кшталт 3.10 без лапок стає 3.1
python-version: '3.10'

# 3. Слова yes / no / on / off у старому YAML стають true / false
country: 'NO'
```

## Локальна перевірка

```bash
# Лише синтаксис YAML
python3 -c "import yaml, sys; yaml.safe_load(open(sys.argv[1]))" <file>.yml

# YAML + правила GitHub Actions
actionlint -shellcheck= .github/workflows/<file>.yml
```

Якщо команда нічого не вивела — файл написаний без помилок.
