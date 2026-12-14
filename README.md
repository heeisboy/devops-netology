# Домашнее задание к занятию «Системы контроля версий»

[Условие задания](https://github.com/netology-code/sysadm-homeworks/blob/devsys10/02-git-01-vcs/README.md)

## Первый коммит

Создал репозиторий с README и поправил текст. Сначала посмотрел изменения через `git diff`. Потом выполнил `git add README.md` и проверил через `git diff --staged`, что попадёт в коммит.

На скриншоте видно, как после `git add` буква `M` сдвинулась на одну позицию влево.

![README до и после git add](screenshots/first.png)

## Что добавил в .gitignore

В [корневой .gitignore](.gitignore) добавил резервные копии редактора (`*~`) и временные файлы Vim (`*.swp`).

Для Terraform сделал [отдельный .gitignore](terraform/.gitignore). Вот что Git будет пропускать в этой папке.

- `.terraform/` — скачанные модули и провайдеры.
- `*.tfstate` и `*.tfstate.*` — файлы состояния и их копии.
- `crash.log` и `crash.*.log` — логи сбоев.
- `*.tfvars` и `*.tfvars.json` — файлы с переменными. В них могут быть пароли и ключи.
- `override.tf`, `*_override.tf` и их версии с `.json` — локальные изменения настроек.
- `.terraform.tfstate.lock.info` — временный файл блокировки.
- `.terraformrc` и `terraform.rc` — личные настройки Terraform.

Проверил правила через `git check-ignore -v`. В выводе видно, какое правило сработало для каждого файла.

![Состав коммита Added gitignore и проверка правил Terraform](screenshots/ignore.png)

## Удаление и переименование

Создал два файла и сохранил их в одном коммите.

```bash
echo will_be_deleted > will_be_deleted.txt
echo will_be_moved > will_be_moved.txt
git add will_be_deleted.txt will_be_moved.txt
git commit -m "Prepare to delete and move"
```

Затем удалил первый файл и переименовал второй. Перед коммитом проверил оба изменения.

```bash
git rm will_be_deleted.txt
git mv will_be_moved.txt has_been_moved.txt
git diff --staged --name-status
git commit -m "Moved and deleted"
```

Git отметил удаление буквой `D`, а переименование — `R100`. Содержимое [has_been_moved.txt](has_been_moved.txt) осталось прежним — `will_be_moved`.

![Удаление файла и переименование с сохранением содержимого](screenshots/move.png)

## Что получилось

Проверил историю через `git log`. Всего пять коммитов, включая начальный коммит GitHub.

![Пять коммитов в порядке создания](screenshots/history.png)

[История коммитов](https://github.com/heeisboy/devops-netology/commits/main/)
