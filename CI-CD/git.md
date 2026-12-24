# Git для DevOps

Git зберігає історію версій локально у 4 зонах: **робоча папка → індекс (`add`) → локальний коміт (`commit`) → GitHub (`push`)**.

## Основні команди

```text
git status -sb                       — короткий стан гілки та файлів
git diff                             — построчна різниця змін на диску
git add <file>                       — додати конкретний файл в індекс (не git add .)
git commit -m "<msg>"                — зберегти знімок в локальну історію
git switch -c <branch>               — створити нову гілку й переключитись на неї
git switch main                      — повернутись на main
git push -u origin <branch>          — перший пуш гілки + прив'язка upstream (-u)
git push                             — наступні пуші прив'язаної гілки
git pull                             — стягнути оновлення в поточну гілку
git log --oneline -n <N>             — показати останні N комітів стисло
git log --oneline --graph --all      — показати дерево гілок
git show --stat HEAD                 — список змінених файлів в останньому коміті
git show <SHA>:<file>                — прочитати стару версію файлу без зміни диска
git revert -m 1 HEAD --no-edit       — безпечно скасувати merge-коміт новим комітом
git branch -d <branch>               — безпечно видалити вже влиту локальну гілку
git push origin --delete <branch>    — видалити гілку на GitHub
```

## Pull Request і `refs/pull/N/merge`

- `head SHA` — останній коміт твоєї гілки з локального `git log`.
- `refs/pull/N/merge` — тимчасове пробне злиття (`свіжий main + твоя гілка`), на якому GitHub Actions ганяє перевірки в PR ще до натискання **Merge**.

## Приклад командного циклу

```bash
git switch main && git pull
git switch -c <branch>
git add <file>
git commit -m "Add <change>"
git push -u origin <branch>
```

Після Merge на GitHub повернись на `main`, зроби `git pull` і видали стару гілку.
