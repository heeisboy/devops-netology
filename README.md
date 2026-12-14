# Домашнее задание к занятию «Системы контроля версий»

[Условие задания](https://github.com/netology-code/sysadm-homeworks/blob/devsys10/02-git-01-vcs/README.md)

## Создание репозитория и первого коммита

После изменения README.md команда `git status --short` показывает ` M README.md`. В этом состоянии изменения видны в `git diff`, а `git diff --staged` пуст.

После `git add README.md` метка переходит в первый столбец (`M  README.md`). Теперь изменения видны в `git diff --staged`. Именно эта версия файла попадает в коммит `First commit`.

## Создание файлов .gitignore и второго коммита

Корневой [файл исключений](.gitignore) скрывает резервные копии редактора (`*~`) и временные файлы Vim (`*.swp`). В каталоге [terraform](terraform/.gitignore) действуют дополнительные правила.

| Шаблон | Что Git пропустит |
| --- | --- |
| `.terraform/` | Локальные копии провайдеров и модулей |
| `*.tfstate`, `*.tfstate.*` | Состояние инфраструктуры и его резервные копии |
| `crash.log`, `crash.*.log` | Журналы аварийного завершения Terraform |
| `*.tfvars`, `*.tfvars.json` | Значения переменных, в том числе пароли и ключи |
| `override.tf`, `*_override.tf` и их варианты с окончанием `.json` | Локальные переопределения конфигурации |
| `.terraform.tfstate.lock.info` | Данные о временной блокировке состояния |
| `.terraformrc`, `terraform.rc` | Личные настройки Terraform CLI |

Git проверяет имена и пути файлов. Например, `terraform/prod.tfvars` попадёт под правило, а `terraform/main.tf` останется видимым, даже если в нём записан пароль. Правила не исключают файлы, которые Git уже отслеживает.

## Эксперимент с удалением и перемещением файлов

Команды для двух последних коммитов

```bash
echo will_be_deleted > will_be_deleted.txt
echo will_be_moved > will_be_moved.txt
git add will_be_deleted.txt will_be_moved.txt
git commit -m "Prepare to delete and move"

git rm will_be_deleted.txt
git mv will_be_moved.txt has_been_moved.txt
git diff --staged --name-status
git commit -m "Moved and deleted"
```

Команда `git show --name-status HEAD` показывает удаление (`D`) и переименование без изменения содержимого (`R100`). Из двух файлов остался только [has_been_moved.txt](has_been_moved.txt) с текстом `will_be_moved`.

[История коммитов](https://github.com/heeisboy/devops-netology/commits/main/)
