# 🐧 Installation
* sudo apt install cifs-utils

# 🐧 Création des lecteurs
* sudo mkdir /mnt/Freebox
* sudo mkdir /mnt/FreeboxSSD

# 🐧 Stockage du mot de passe
* sudo nano /root/.smbcredentials 

* username=freebox
* password=`Mot de passe`

* sudo chmod 400 /root/.smbcredentials 

# 🐧 Montage des lecteurs
* sudo mount -t cifs -o rw,vers=3.0,credentials=/root/.smbcredentials //192.168.2.1/FreeboxSSD /mnt/FreeboxSSD
* sudo mount -t cifs -o rw,vers=3.0,credentials=/root/.smbcredentials //192.168.2.1/Freebox /mnt/Freebox

# 🐧 Conserver le montage après reboot
* sudo nano /etc/fstab

> Sur une Freebox Delta
* //192.168.2.1/FreeboxSSD /mnt/FreeboxSSD cifs vers=3.0,credentials=/root/.smbcredentials
* //192.168.2.1/Freebox /mnt/Freebox cifs vers=3.0,credentials=/root/.smbcredentials

