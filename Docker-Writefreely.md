# 🐳 Image
* algernon/writefreely

# 🐳 Volume
* writefreely:/data

# 🐳 Port
* 89:8080

# 🐳 .env
* WRITEFREELY_BIND_HOST=tristansuper.com
* WRITEFREELY_BIND_PORT=
* WRITEFREELY_SITE_NAME=TristanSuper
* WRITEFREELY_SINGLE_USER=true
* WRITEFREELY_OPEN_REGISTRATION=false
* WRITEFREELY_MIN_USERNAME_LEN=3
* WRITEFREELY_MAX_BLOG=
* WRITEFREELY_FEDERATION=true
* WRITEFREELY_PUBLIC_STATS=false
* WRITEFREELY_PRIVATE=false
* WRITEFREELY_LOCAL_TIMELINE=true 
* WRITEFREELY_USER_INVITES=false

# 🐳 Création de l'admin

> Connection en SSH sur la machine hôte
* sudo docker exec -it writefreely /bin/sh
* cd /data
* /writefreely/writefreely --create-admin `admin`:`Mot de passe`

# 🐳 Ressources
* https://mariushosting.com/how-to-install-writefreely-sqlite-on-your-synology-nas/
* https://write.as/themes/