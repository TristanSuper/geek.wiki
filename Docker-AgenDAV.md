# 🐳 Image
* docker pull ghcr.io/nagimov/agendav-docker:latest

# 🐳 Volumes
> *Pas de volume.*

# 🐳 Ports
* 96 : 80
* 97 : 8080

# 🐳 .env
* AGENDAV_TIMEZONE=Europe/Paris
* AGENDAV_CALDAV_SERVER=https://dav.`domain.com`/cal.php
* AGENDAV_CALDAV_PUBLIC_URL=https://dav.`domain.com`
* AGENDAV_SERVER_NAME=calendar.`domain.com`
* AGENDAV_ENC_KEY=my_encrypt10n_k3y
* AGENDAV_LANG=fr
* AGENDAV_LOG_DIR=/tmp/
