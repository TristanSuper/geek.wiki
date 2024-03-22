# 🐳 Image
* inovector/mixpost:latest

# 🐳 Prérequis
* REDIS
* MySQL

# 🐳 Ports
* 83:80

# 🐳 Volumes
* /var/www/html/storage/app
* /var/www/html/storage/logs

# 🐳 .env
* APP_URL=https://www.url.com
* APP_KEY= Key à générer ici : https://mixpost.app/tools/encryption-key-generator
* DB_DATABASE=mixpost
* DB_USERNAME= User de base de données
* DB_PASSWORD= Mot de passe de base de données
* REDIS_HOST= IP de REDIS
* DB_HOST= IP de base de données