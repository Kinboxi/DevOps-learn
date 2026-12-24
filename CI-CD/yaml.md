# YAML та actionlint

YAML — текстовий файл налаштувань (ключ: значення), де вкладеність задається відступами у **2 пробіли** (без `Tab`).

## Ключові правила та символи

```text
key: value                 — пара ключ/значення (після ':' обов'язково пробіл)
2 пробіли                  — рівень вкладеності (Tab заборонений)
- name: <step>             — новий елемент списку (новий крок у steps)
run: |                     — багаторядковий блок (зберігає переноси рядків)
run: >                     — багаторядковий блок (склеює рядки в один через пробіл)
ключі конфігу (-)          — через дефіс: runs-on, timeout-minutes
події в on: (_)            — через підкреслення: pull_request, workflow_dispatch
```

## 3 підступні пастки YAML

```yaml
# 1. Двокрапка з пробілом ': ' у рядку — обгортай у '...' або пиши через |
run: 'echo "Status: ready"'

# 2. Версії без лапок (3.10 -> 3.1) — завжди в лапках
python-version: '3.10'

# 3. Слова yes / no / on / off у YAML 1.1 -> true / false
country: 'NO'
```

## 3 рівні помилок і локальна перевірка

```text
Рівень 1 (YAML)       — синтаксис: пробіли, Tab, незакриті лапки, ': '
Рівень 2 (Схема)      — правила GitHub Actions: pull-request, steps не в job
Рівень 3 (Команда)    — впала сама команда Bash на раннері (exit != 0)
```

```bash
# Перевірка синтаксису YAML (Рівень 1)
python3 -c "import yaml, sys; yaml.safe_load(open(sys.argv[1]))" .github/workflows/<file>.yml

# Повна перевірка YAML + схеми Actions (Рівні 1 і 2)
/home/resh/Courses/ci-cd-course/.tools-bin/actionlint -shellcheck= .github/workflows/<file>.yml
```

Якщо `actionlint` нічого не вивів і повернув код `0` — рівні 1 і 2 чисті.
