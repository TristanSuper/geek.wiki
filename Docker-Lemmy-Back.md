> [< Lemmy](/docker/lemmy)
{.is-info}

---

# Lemmy-back
## Domaine
> lemmyback.tristansuper.com

## Image
> dessalines/lemmy

## Ports
> 8536:8536

## Volumes
> /var/lib/docker/volumes/lemmy/_data/config.hjson:/config/config.hjson

## .env
> RUST_LOG="warn"

# 🐳 config.hjson
{
database: {
database: "lemmy"
host: "Adresse IP du serveur de bases de données"
user: "root"
password: "`Mot de passe Postgres`"
}
hostname: "`lemmy.domain.com`"
bind: "0.0.0.0"
port: 8536
tls_enabled: true
email: {
smtp_server: "`Serveur SMTP`:465"
smtp_login: "`user@domain.com`"
smtp_password: "`Mot de passe mail`"
smtp_from_address: "`noreply@domain.com`"
tls_type: "starttls"
}
}




