# 🐳 Volumes
* `sudo docker create volume nginx && sudo docker create volume nginx_certs`

# 🐳 Container
* `sudo docker run -d --name nginx -p 80:80 -p 443:443 -p 81:81 -v nginx:/data -v nginx_certs:/etc/letsencrypt jc21/nginx-proxy-manager:latest`

# 🐳 Premier login
* http://`Adresse IP du serveur`:81
* Username : admin@example.com
* Password : changeme

# 🐳 Note
> La connexion en HTTP (non SSL) pour le premier login ne fonctionne pas sur Google Chrome. Microsoft Edge recommandé.
{.is-warning}

# 🐳 Références
* https://nginxproxymanager.com/setup/#initial-run

