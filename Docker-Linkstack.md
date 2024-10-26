# 🐳 Image
* linkstackorg/linkstack

# 🐳 Volumes
* linkstack:/htdocs

# 🐳 Ports
* 85(HTTPS):443

# 🐳 .env
* SERVER_ADMIN=`user@domain.com`
* HTTP_SERVER_NAME=`domain.com`
* HTTPS_SERVER_NAME=`domain.com`
* LOG_LEVEL=info
* TZ=Europe/Paris
* PHP_MEMORY_LIMIT=256M
* UPLOAD_MAX_FILESIZE=8M

# 🐳 Administration
* https://`domain.com`/login

# 🐳 Synology
docker run -d --name linkstack --restart always -e HTTP_SERVER_NAME=social.XXX.synology.me -p 83:443 -p 84:80 -v linkstack:/htdocs linkstackorg/linkstack:latest


# 🐳 Références
* https://github.com/LinkStackOrg/linkstack-docker#5
