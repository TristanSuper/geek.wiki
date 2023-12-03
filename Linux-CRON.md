# 🐧 Editer la crontab
* SSH : `sudo apt-get install cron` (Si pas installé)
* SSH : `sudo crontab -e`

# 🐧 Updates à minuit
* 0 22 * * * apt-get update && apt-get upgrade -y

# 🐧 Reboot à minuit
* 0 22 * * * /sbin/shutdown -r now

# 🐧 Chargement des modifications
* SSH : `sudo systemctl restart rsyslog && sudo systemctl restart cron`

# 🐧 Avertissement
>  L'horaire du VPS est l'heure GMT. +2h donc.

# 🐧 Ressources
* CRONTAB generator : https://crontab-generator.org/
