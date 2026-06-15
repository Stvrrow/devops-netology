#Fix branch change test line
#Edit README from PyCharm
# devops-netology
## Игнорируемые файлы:

После добавления данного `.gitignore` Git не будет отслеживать:

- директорию `.terraform` и всё её содержимое;
- все файлы с расширением `.tfstate`;
- все файлы, имя которых начинается с имени файла `.tfstate` и содержит дополнительные расширения (например, `terraform.tfstate.backup`);
- файл `crash.log`;
- файлы вида `crash.<любое_имя>.log`;
- все файлы с расширением `.tfvars`;
- все файлы с расширением `.tfvars.json`;
- файл `override.tf`;
- файл `override.tf.json`;
- любые файлы, имя которых оканчивается на `_override.tf`;
- любые файлы, имя которых оканчивается на `_override.tf.json`;
- файл `.terraform.tfstate.lock.info`;
- файл `.terraformrc`;
- файл `terraform.rc`.

Также в файле присутствуют закомментированные правила, которые при необходимости могут быть включены для игнорирования файлов `.dot` и `planout`.
