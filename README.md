# devops-netology
This is my DevOps Netology repository.

## Gitignore terraform

The .gitignore files exclude Terraform temporary files, state files, and variables:
- .terraform directory
- *.tfstate and backups
- *.tfvars with secrets
- override configuration files

Шаблоны gitignore, используемые в terraform/.gitignore:

.terraform/
*.tfstate
*.tfstate.*
crash.log
*.tfvars
*.tfvars.json
override.tf
override.tf.json
*_override.tf
*_override.tf.json
.terraformrc
terraform.rc

Расшифровка правил:

- .terraform/ — будут игнорироваться все каталоги с именем ".terraform"
- *.tfstate — будут игнорироваться все файлы, имена которых оканчиваются на ".tfstate"
- *.tfstate.* — будут игнорироваться все файлы, имена которых начинаются с ".tfstate." и имеют любое продолжение
- crash.log — будет игнорироваться файл с точным именем "crash.log"
- *.tfvars — будут игнорироваться все файлы, имена которых оканчиваются на ".tfvars"
- *.tfvars.json — будут игнорироваться все файлы, имена которых оканчиваются на ".tfvars.json"
- override.tf и override.tf.json — будут игнорироваться файлы с точными именами "override.tf" и "override.tf.json"
- *_override.tf и *_override.tf.json — будут игнорироваться все файлы, в имени которых перед "_override.tf" или "_override.tf.json" может быть любой набор символов
- .terraformrc и terraform.rc — будут игнорироваться файлы с точными именами ".terraformrc" и "terraform.rc"

Символ * в правилах gitignore означает любой набор любых символов.


