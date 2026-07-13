# 🐳 Volumes
* `sudo docker create volume portainer`

# 🐳 Container
* `sudo docker run -d --name portainer --restart always -p 91:9000 -p 9443:9443 -v portainer:/data -v /var/run/docker.sock:/var/run/docker.sock portainer/portainer-ce:latest`

# 🐳 Container Synology
* `sudo docker run -d --name portainer --restart always -p 91:9000 -p 9443:9443 -v /volume1/docker/portainer:/data -v /var/run/docker.sock:/var/run/docker.sock portainer/portainer-ce:latest`

# 🐳 Premier lancement
* `sudo docker logs portainer`
* Identifier le `Setup Token` dans les logs pour le copier coller à la création du premier compte utilisateur.
