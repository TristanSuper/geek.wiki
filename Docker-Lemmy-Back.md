# 🐳 Domaine
* `lemmyback.domain.com`

# 🐳 Image
* dessalines/lemmy

# 🐳 Ports
* 8536:8536

# 🐳 Volumes
* /var/lib/docker/volumes/lemmy/_data/config.hjson:/config/config.hjson

# 🐳 .env
* RUST_LOG="warn"

# 🐳 config.hjson

{
<br> &nbsp; database: {
<br> &nbsp; database: "lemmy"
<br> &nbsp; host: "Adresse IP du serveur de bases de données"
<br> &nbsp; user: "root"
<br> &nbsp; password: "`Mot de passe Postgres`"
<br>}
<br>hostname: "`lemmy.domain.com`"
<br>bind: "0.0.0.0"
<br>port: 8536
<br>tls_enabled: true
<br>email: {
<br> &nbsp; smtp_server: "`Serveur SMTP`:465"
<br> &nbsp; smtp_login: "`user@domain.com`"
<br> &nbsp; smtp_password: "`Mot de passe mail`"
<br> &nbsp; smtp_from_address: "`noreply@domain.com`"
<br> &nbsp; tls_type: "starttls"
<br>}
<br>}




