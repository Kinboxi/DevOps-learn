# Git

Git зберігає історію версій у 4 зонах: робоча папка → індекс (`add`) → локальний коміт (`commit`) → GitHub (`push`).

## Основні команди

```text
git status -sb                       — короткий стан гілки та файлів
git diff                             — різниця змін на диску
git add <file>                       — додати конкретний файл в індекс
git commit -m "<msg>"                — зберегти знімок у локальну історію
git switch -c <branch>               — створити гілку й переключитись на неї
git switch main                      — повернутись на main
git push -u origin <branch>          — перший пуш гілки + прив'язка upstream
git push                             — наступні пуші прив'язаної гілки
git pull                             — стягнути оновлення в поточну гілку
git log --oneline -n <N>             — показати останні N комітів стисло
git log --oneline --graph --all      — показати дерево гілок
git show --stat HEAD                 — файли, змінені в останньому коміті
git show <SHA>:<file>                — прочитати стару версію файлу
git revert -m 1 HEAD --no-edit       — безпечно скасувати merge-коміт
git branch -d <branch>               — видалити вже влиту локальну гілку
git push origin --delete <branch>    — видалити гілку на GitHub
```

## Приклад

```bash
git switch main && git pull
git switch -c <branch>
git add <file>
git commit -m "Add <change>"
git push -u origin <branch>
```

У Pull Request GitHub ганяє перевірки на тимчасовому пробному злитті `refs/pull/<N>/merge`, а після Merge видаляй стару гілку.
