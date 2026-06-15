# devops-netology
Благодаря добавленному .gitignore в репозитории будут проигнорированы следующие файлы и директории Terraform:

- **.terraform/** - локальные директории с модулями и плагинами
- **\*.tfstate, \*.tfstate.\*** - файлы состояния Terraform
- **crash.log, crash.\*.log** - логи аварийных завершений
- **\*.tfvars, \*.tfvars.json** - файлы с переменными окружения
- **override.tf, \*\_override.tf** - файлы переопределения ресурсов
- **.terraform.tfstate.lock.info** - файлы блокировки состояния
- **.terraformrc, terraform.rc** - конфигурации CLI
