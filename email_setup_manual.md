# Complete Self-Hosted Mail Server Setup
# Stalwart + RainLoop + Caddy + Cloudflare
# Full Production Manual

---

# 1. Create Cloudflare Account

Open:

https://dash.cloudflare.com

Create account or login.

---

# 2. Add Your Domain To Cloudflare

Click:

Add a Site

Enter your domain:

example.com

Choose:

Free Plan

Cloudflare will scan DNS records.

Continue.

---

# 3. Change Nameservers At Registrar

Cloudflare will generate nameservers.

Example:

jake.ns.cloudflare.com
mary.ns.cloudflare.com

Open your domain registrar.

Replace old nameservers with Cloudflare nameservers.

Wait until Cloudflare status becomes:

Active

---

# 4. Create Cloudflare API Token

Open:

Profile
→ API Tokens
→ Create Token

Choose template:

Edit zone DNS

Permissions:

Zone → DNS → Edit
Zone → Zone → Read

Zone Resources:

Include → Specific zone → example.com

Create token.

Example:

cf_xxxxxxxxxxxxxxxxxxxxxxxxx

COPY TOKEN NOW.

---

## All your next steps will be with yuor own server

# 5. Install Docker

Ubuntu/Debian:

```bash
apt update
apt install -y docker.io docker-compose-plugin
systemctl enable docker
systemctl start docker
```

Verify:

```bash
docker --version
docker compose version
```

---

# 6. Install Caddy

```bash
apt install -y debian-keyring debian-archive-keyring apt-transport-https curl

curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' \
| gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg

curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' \
| tee /etc/apt/sources.list.d/caddy-stable.list

apt update
apt install -y caddy
```

Verify:

```bash
systemctl status caddy
```

---

# 7. Create Project Structure

```bash
mkdir -p /root/mail-server
mkdir -p /root/mail-data/etc
mkdir -p /root/mail-data/lib
mkdir -p /root/mail-data/opt
mkdir -p /root/mail-data/rainloop
```

---

# 8. Create Docker Network

```bash
docker network create mailer_network
```

---

# 9. Create docker-compose.yml

Path:

```
nano /root/mail-server/docker-compose.yml
```

Content:

```yaml
services:
  stalwart:
    image: stalwartlabs/stalwart:latest
    container_name: stalwart
    hostname: mail.example.com
    restart: unless-stopped

    environment:
      - CLOUDFLARE_API_TOKEN=cf_xxxxxxxxxxxxxxxxx

    ports:
      - "25:25"
      - "465:465"
      - "587:587"
      - "143:143"
      - "993:993"
      - "110:110"
      - "995:995"
      - "4190:4190"
      - "9000:8080"

    volumes:
      - /root/mail-data/etc:/etc/stalwart
      - /root/mail-data/lib:/var/lib/stalwart
      - /root/mail-data/opt:/opt/stalwart

    networks:
      - mailer_network

  rainloop:
    image: hardware/rainloop
    container_name: rainloop
    restart: unless-stopped

    ports:
      - "9001:8888"

    volumes:
      - /root/mail-data/rainloop:/rainloop/data

    depends_on:
      - stalwart

    networks:
      - mailer_network

networks:
  mailer_network:
    external: true
```

---

# 10. Fix Permissions

```bash
chmod -R 777 /root/mail-data
```

---

# 11. Configure Caddy

Path:

```text
nano /etc/caddy/Caddyfile
```

Content:

```caddy
{
    email admin@example.com
}

mail.example.com {
    reverse_proxy 127.0.0.1:9001
}

admin.mail.example.com {
    reverse_proxy 127.0.0.1:9000
}
```

Restart:

```bash
systemctl restart caddy
```

Check:

```bash
journalctl -u caddy -n 50 --no-pager
```

---

# 12. Start Mail Stack

```bash
cd /root/mail-server
docker compose up -d
```

Verify:

```bash
docker compose ps
```

---

# 13. Open Admin Panel

Open:

https://admin.mail.example.com/admin

You will see:

Welcome to Stalwart
Let's get your server set up.

---

# 14. Configure Stalwart

Recommended settings:

Hostname:

mail.example.com

Primary Domain:

example.com

Storage:

RocksDB

Storage path:

/var/lib/stalwart/

Create administrator account:

admin@example.com

Set strong password.

Complete setup.

---

# 15. Automatic DNS Provisioning

With Cloudflare API token configured the server can automatically create:

- mail.example.com
- admin.mail.example.com
- MX records
- SPF
- DKIM
- DMARC
- SSL challenge records

Verify DNS inside Cloudflare dashboard.

IMPORTANT:

Mail-related records must remain:

DNS ONLY

NOT proxied.

---

# 16. Create Email Accounts

Open:

Directory
→ Accounts

Create:

- info@example.com
- postmaster@example.com
- admin@example.com

Set passwords.

---

# 17. Open RainLoop Admin

Open:

https://mail.example.com/?admin

Default login:

admin
12345

CHANGE PASSWORD IMMEDIATELY.

---

# 18. Add Domain In RainLoop

Open:

Domains

Add domain:

example.com

---

# 19. Configure IMAP

IMAP Server:

stalwart

Port:

993

Encryption:

SSL/TLS

Use short login:

OFF

Use full email:

ON

---

# 20. Configure SMTP

SMTP Server:

stalwart

Port:

587

Encryption:

STARTTLS

Authentication:

ON

Use short login:

OFF

Alternative:

Port 465
SSL/TLS

---

# 21. Login To Webmail

Open:

https://mail.example.com

Login example:

info@example.com

Password:

your_password

---

# 22. SMTP Settings For Partners

Client SMTP:

Host:

mail.example.com

Port:

587

Encryption:

STARTTLS

Alternative:

465
SSL/TLS

Server-to-server SMTP:

25
Opportunistic TLS

IMAP:

993
SSL/TLS

---

# 23. Verify Ports

```bash
netstat -tlnp | grep -E "25|465|587|993|995|9000|9001"
```

---

# 24. Test SMTP TLS

```bash
openssl s_client -starttls smtp -connect mail.example.com:587
```

```bash
openssl s_client -connect mail.example.com:465
```

---

# 25. Useful Commands

Start:

```bash
docker compose up -d
```

Restart:

```bash
docker compose restart
```

Stop:

```bash
docker compose down
```

Logs:

```bash
docker logs stalwart --tail=100
```

```bash
docker logs rainloop --tail=100
```

Shell:

```bash
docker exec -it stalwart sh
```

---

# 26. Backup

Create backup:

```bash
mkdir -p /root/mail-backups/$(date +%F-%H%M)

BACKUP_DIR=/root/mail-backups/$(date +%F-%H%M)

cd /root/mail-server

docker stop stalwart rainloop

cp docker-compose.yml $BACKUP_DIR/docker-compose.yml
cp /etc/caddy/Caddyfile $BACKUP_DIR/Caddyfile

cp -r /root/mail-data $BACKUP_DIR/

tar -czf /root/mail-backup-$(date +%F-%H%M).tar.gz \
-C /root/mail-backups $(basename $BACKUP_DIR)

docker start stalwart rainloop
```

---

# 27. Download Backup

From local machine:

```bash
scp root@YOUR_SERVER_IP:/root/mail-backup-YYYY-MM-DD-HHMM.tar.gz ~/Downloads/
```

---

# 28. Common Problems

## Domain is not allowed

Solution:

Add domain in RainLoop admin.

---

## Permission denied /var/lib/stalwart/LOG

```bash
chmod -R 777 /root/mail-data
```

---

## HTTP ERROR 502

Check:

```bash
docker compose ps
```

and:

```bash
systemctl status caddy
```

---

## Welcome to Stalwart appears again

Persistent storage not mounted correctly.

Verify mounts:

- /etc/stalwart
- /var/lib/stalwart
- /opt/stalwart

---

# 29. Security Recommendations

- Change RainLoop admin password
- Configure DKIM
- Configure SPF
- Configure DMARC
- Configure PTR/rDNS
- Restrict admin panel by IP
- Enable backups
- Enable firewall

Example:

```bash
ufw allow 25
ufw allow 465
ufw allow 587
ufw allow 993
ufw allow 995
ufw allow 80
ufw allow 443
ufw enable
```

---

# 30. Monitoring

Container status:

```bash
docker ps
```

Mail logs:

```bash
docker logs stalwart --tail=200
```

Caddy logs:

```bash
journalctl -u caddy -f
```

---

# 31. Important Notes

NEVER proxy mail DNS records through Cloudflare.

Always use:

DNS ONLY

for:

- mail
- admin.mail
- MX

---

END OF MANUAL
