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

# 🐳 MacOS
* PGDATA si Mac OS : /Users/`login`/Documents/docker/postgres
