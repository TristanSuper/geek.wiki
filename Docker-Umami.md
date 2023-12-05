# 🐳 Prérequis
* Installation de [MySQL](https://github.com/TristanSuper/geek/wiki/Docker-MySQL)
* Création de la base `umami`.

# 🐳 Image
* docker.umami.dev/umami-software/umami:mysql-latest

# 🐳 Ports
* 49154:3000

# 🐳 .env
* DATABASE_URL=mysql://root:`Mot de passe MySQL`@`Adresse IP du serveur MySQL`:3306/`Nom de la base de données`
* IGNORE_IP=192.168.2.1

