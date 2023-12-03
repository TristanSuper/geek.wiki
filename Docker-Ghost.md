# 🐳 Image
* ghost:latest

# 🐳 Volumes
* /docker/ghost/content:/var/lib/ghost/content

> Si besoin de modifier le fichier de configuration : /docker/ghost/config.production.json:/var/lib/ghost/config.production.json

# 🐳 Ports
* 82:2368

# 🐳 .env
* NODE_ENV=production
* GHOST_INSTALL=/var/lib/ghost
* GHOST_CONTENT=/var/lib/ghost/content
* database__client=mysql
* database__connection__host=`Adresse IP du serveur de bases de données`
* database__connection__user=root
* database__connection__password=`Mot de passe MySQL`
* database__connection__database=`Nom de la base de données`
* url=https://`URL du blog`
