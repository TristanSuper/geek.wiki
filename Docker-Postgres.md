# 🐳 Image
* postgres:latest

# 🐳 Port
* 5432:5432

# 🐳 Volume
* postgres : /var/lib/postgresql/data

# 🐳 .env
* PGDATA=/var/lib/postgresql/data
* POSTGRES_PASSWORD=`Mot de passe root`
* POSTGRES_USER=root

# 🐳 Commande de création de base
`sudo docker exec -it postgres psql -U postgres -c "CREATE DATABASE ma_base;"`

# 🐳 MacOS
* PGDATA si Mac OS : /Users/`login`/Documents/docker/postgres
