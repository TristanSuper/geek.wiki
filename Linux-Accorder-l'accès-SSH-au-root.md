# 🐧 Accorder l'accès root
* Modifier le mot de passe root : `sudo passwd`
* Se connecter en root : `su root`
* Répertoire du fichier de conf : `cd /etc/ssh`
* Editer le fichier de conf : nano sshd_config
* Modifier `PermitRootLogin without-password` en `PermitRootLogin yes`
* Enregistrer, quitter et reboot
# 🐧 Source
* https://cloriou.fr/2016/12/05/debian-autoriser-acces-root-via-ssh/

