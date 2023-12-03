# 🐳 Détails
* Websockets support : activé

# 🐳 Custom locations
* Location : `/api`
* Scheme : `http`
* Forward hostname IP : `Adresse IP du serveur Lemmy`
* Forward port : `8536`

# 🐳 SSL
* Force SSL : activé
* HTTP/2 support : activé

# 🐳 Advanced
location / {
<br>set \$proxpass "http://`Adresse IP du serveur Lemmy`:1234";
<br>if (\$http_accept ~ "^application/.*\$") {
<br>set $proxpass "http://`Adresse IP du serveur Lemmy`:8536";
<br>}
<br>if (\$request_method = POST) {
<br>set \$proxpass "http://`Adresse IP du serveur Lemmy`:8536";
<br>}
<br>proxy_pass \$proxpass;
<br>rewrite ^(.+)/+\$ \$1 permanent;
<br>proxy_set_header X-Real-IP \$remote_addr;
<br>proxy_set_header Host \$host;
<br>proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
<br>}

# 🐳 Références
* https://lemmyhelp.tet42.org/proxy/2023/06/26/proxy-npm-setup.html