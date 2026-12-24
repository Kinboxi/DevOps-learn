# YAML & actionlint

YAML описує конфігурацію у форматі `key: value`, де вкладеність задається відступами у 2 пробіли без `Tab`.

## Основні правила

```text
key: value          — пара ключ/значення (після ':' потрібен пробіл)
2 пробіли           — рівень вкладеності (Tab заборонений)
- name: <step>      — новий елемент списку (крок у steps)
run: |              — багаторядковий блок (зберігає переноси рядків)
run: >              — багаторядковий блок (склеює рядки через пробіл)
ключі конфігу (-)   — runs-on, timeout-minutes
події в on: (_)     — pull_request, workflow_dispatch
```

## Приклад

```yaml
# 1. ': ' у рядку — обгортай у '...' або пиши через |
run: 'echo "Status: ready"'

# 2. Версії завжди в лапках (3.10 -> 3.1)
python-version: '3.10'

# 3. Слова yes / no / on / off у YAML 1.1 стають true / false
country: 'NO'
```

## Локальна перевірка

```bash
python3 -c "import yaml, sys; yaml.safe_load(open(sys.argv[1]))" .github/workflows/<file>.yml
actionlint -shellcheck= .github/workflows/<file>.yml
```

Рівні помилок: 1 — синтаксис YAML, 2 — схема GitHub Actions, 3 — падіння Bash-команди на раннері.
