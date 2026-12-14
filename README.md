# Домашнее задание к занятию «Системы контроля версий»

[Условие задания](https://github.com/netology-code/sysadm-homeworks/blob/devsys10/02-git-01-vcs/README.md)

## Создание репозитория и первого коммита

После изменения README.md команда `git status --short` показывает ` M README.md`. В этом состоянии изменения видны в `git diff`, а `git diff --staged` пуст.

После `git add README.md` метка переходит в первый столбец (`M  README.md`). Теперь изменения видны в `git diff --staged`. Именно эта версия файла попадает в коммит `First commit`.
