# Self-Hosted Mail Server with Stalwart, RainLoop, Caddy and Cloudflare

This repository contains a production-oriented setup guide for running a self-hosted mail server using:

- Stalwart Mail Server
- RainLoop Webmail
- Caddy Reverse Proxy
- Cloudflare DNS
- DKIM / SPF / DMARC
- Persistent Docker storage
- Backup & restore workflow

## Example Domain Setup

Replace the following placeholders:

```text
example.com              -> your domain
mail.example.com         -> your mail hostname
admin.mail.example.com   -> your admin hostname
YOUR_SERVER_IP           -> your VPS public IP
PARTNER_SMTP_IP_RANGE    -> optional partner SMTP IP range
```

## Install Docker

```bash
apt update
apt install -y docker.io docker-compose-plugin
systemctl enable docker
systemctl start docker
```

## Install Caddy

```bash
apt install -y debian-keyring debian-archive-keyring apt-transport-https curl

curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg

curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | tee /etc/apt/sources.list.d/caddy-stable.list

apt update
apt install -y caddy
```

## Create Project Structure

```bash
mkdir -p /root/mail-server
mkdir -p /root/mail-data/etc
mkdir -p /root/mail-data/lib
mkdir -p /root/mail-data/opt
mkdir -p /root/mail-data/rainloop
docker network create mailer_network
```

## docker-compose.yml

```yaml
services:
  stalwart:
    image: stalwartlabs/stalwart:latest
    container_name: stalwart
    hostname: mail.example.com
    restart: unless-stopped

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

## Permissions

```bash
chmod -R 777 /root/mail-data
```

## Start

```bash
cd /root/mail-server
docker compose up -d
docker compose ps
```

## Caddyfile

```caddy
mail.example.com {
    reverse_proxy 127.0.0.1:9001
}

admin.mail.example.com {
    reverse_proxy 127.0.0.1:9000
}
```

Restart Caddy:

```bash
systemctl restart caddy
journalctl -u caddy -n 50 --no-pager
```

## Cloudflare DNS

Use DNS only, not proxy.

### A Records

```text
mail.example.com        -> YOUR_SERVER_IP
admin.mail.example.com  -> YOUR_SERVER_IP
```

### MX

```text
example.com -> mail.example.com priority 10
```

### SPF

```txt
v=spf1 ip4:YOUR_SERVER_IP ip4:PARTNER_SMTP_IP_RANGE ~all
```

### DMARC

```txt
v=DMARC1; p=quarantine; rua=mailto:postmaster@example.com
```

## Initial Stalwart Setup

Open:

```text
https://admin.mail.example.com/admin
```

## RainLoop Admin

Open:

```text
https://mail.example.com/?admin
```

Default credentials:

```text
admin
12345
```

## SMTP Settings

```text
SMTP host: mail.example.com
Port: 587
Encryption: STARTTLS
```

Alternative:

```text
SMTP host: mail.example.com
Port: 465
Encryption: SSL/TLS
```

## IMAP Settings

```text
IMAP host: mail.example.com
Port: 993
Encryption: SSL/TLS
```

## Useful Commands

```bash
docker compose ps
docker logs stalwart --tail=100
docker logs rainloop --tail=100
journalctl -u caddy -f
```

## Backup

```bash
mkdir -p /root/mail-backups/$(date +%F-%H%M)
```

## Common Problems

### Domain is not allowed

Add the domain in RainLoop admin.

### HTTP 502

Check:

```bash
docker compose ps
systemctl status caddy
```
