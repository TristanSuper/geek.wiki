# 🐳 Image
* mauricenino/dashdot:latest

# 🐳 Ports
* 88:3001

# 🐳 Volumes
* /:/mnt/host ro (bind)

# 🐳 .env
* DASHDOT_ALWAYS_SHOW_PERCENTAGES=true

# 🐳 Installation sur Synology
* `docker run -d --name dashdot -p 3001:3001 -v /volume1:/mnt/host:ro -e DASHDOT_ALWAYS_SHOW_PERCENTAGES=true mauricenino/dashdot:latest`