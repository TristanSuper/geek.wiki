# 🐳 Image
* gitlab/gitlab-ce

# 🐳 Ports
* 100 : 22
* 101 : 80
* 102 : 443

# 🐳 Volumes
* gitlab_config:/etc/gitlab
* gitlab_logs:/var/log/gitlab
* gitlab_data:/var/opt/gitlab

# 🐳 .env
* *Pas de variable d'environnement*

# 🐳 Première connexion
* Utilisateur : root
* Mot de passe : *le mot de passe est contenu dans le dossier config dans le fichier initial_root_password*

`sudo docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password`

# 🐳 Ressources
* https://www.journaldufreenaute.fr/comment-deployer-un-serveur-gitlab-avec-docker/
