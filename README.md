# Self-Hosted Mail Server Guide / Guide de serveur courriel auto-hébergé

Complete step-by-step guide for deploying a self-hosted mail server using **Mailcow** on a **Contabo VPS** running Ubuntu 24.04 LTS.

Guide complet étape par étape pour déployer un serveur de courriel auto-hébergé avec **Mailcow** sur un **VPS Contabo** sous Ubuntu 24.04 LTS.

## What's Inside / Contenu

- **[English Guide](guide_eng.md)** — Full guide in English
- **[Guide en français](guide_fr.md)** — Guide complet en français

## Topics Covered / Sujets couverts

- VPS selection and setup / Sélection et configuration du VPS
- DNS configuration (MX, SPF, DKIM, DMARC)
- Mailcow installation and configuration
- Mailbox creation (UI + API)
- Email deliverability testing / Test de délivrabilité
- Migration from Zoho Mail
- Server security (SSH, Fail2ban, firewall)
- Client configuration (Gmail, Outlook, Apple Mail)
- Maintenance, backups, and troubleshooting

## Stack

| Component | Role |
|-----------|------|
| **Mailcow** | Dockerized mail server suite |
| **Postfix** | SMTP (send/receive) |
| **Dovecot** | IMAP (mailbox storage) |
| **SOGo** | Webmail + calendar + contacts |
| **rspamd** | Anti-spam + DKIM signing |
| **ClamAV** | Antivirus |
| **Nginx** | Reverse proxy + TLS |
| **Let's Encrypt** | SSL certificates |

## Cost / Coût

~**$5.88/month** (~70.56 $/year) on Contabo Cloud VPS 10 with auto-backup.

## Author / Auteur

Hadrien Gayap — March 2026
