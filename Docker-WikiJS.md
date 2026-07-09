# 🐳 Image
* requarks/wiki:latest

# 🐳 Ports
* 93:3000
* 94:3443

# 🐳 Volumes
* docker/wikijs/config:/config
* docker/wikijs/data:/data
* docker/wikijs/db:/db
* docker/wikijs/content:/wiki/data/content

# 🐳 .env
* DB_TYPE=sqlite

# 🐳 Premier lancement
* Dans le docker : `cp /wiki/database.sqlite /db/database.sqlite` ou dans un terminal :
`sudo docker exec wikijs cp /wiki/database.sqlite /db/database.sqlite`
* Ajouter en variable d'environnement : `DB_FILEPATH=/db/database.sqlite`
* Relancer le container

# 🐳 Ressources
* https://medium.com/@marius.rad/docker-host-wiki-js-sqlite-with-persistent-data-5afd24f34f2d

***

# 🐳 .env (Postgres)
* DB_TYPE=postgres
* DB_HOST=`Adresse IP du serveur de base de données`
* DB_PORT=5432
* DB_USER=root
* DB_PASS=`Mot de passe root`
* DB_NAME=wikijs

> Créer préalablement une base `wikijs`.
