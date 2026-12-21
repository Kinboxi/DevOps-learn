# CI/CD

Нотатки зібрані за темами курсу. Кожна сторінка має однакову структуру: короткий опис, команди/правила та приклади.

![Шпаргалка Глави 1](01-CI-CD-Git-YAML.png)

## Розділи

| Розділ | Опис |
| --- | --- |
| [Basics](Basics/Commands.md) | Механіка CI/CD, 3 машини, exit codes та `pipefail` |
| [Git](Git/Commands.md) | 4 зони, гілки, PR (`refs/pull/N/merge`), `git show` та `git revert` |
| [YAML & actionlint](YAML/Commands.md) | Правила YAML, пастки, 3 рівні помилок та локальна перевірка |
| [Runner & Checkout](GitHub-Actions/Runner-Checkout.md) | Runner, `actions/checkout`, `permissions`, `test -f/-s` і діагностика |
| [Triggers & Dispatch](GitHub-Actions/Triggers.md) | `on`/`needs`/`if`, тригери, `branches`/`paths`, `workflow_dispatch` і `env:` |

## Правила оформлення

- змінні позначаються як `<name>`;
- шпаргалки команд оформлюються у блоках `text` із коротким поясненням через `—`;
- робочі приклади оформлюються у блоках `bash` або `yaml`;
- пояснення пишуться коротко, одразу після команди або прикладу.
