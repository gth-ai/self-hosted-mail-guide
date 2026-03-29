# Self-Hosted Mail Server Guide

Complete step-by-step guide for deploying a self-hosted mail server using **Mailcow** on a **Contabo VPS** running Ubuntu 24.04 LTS.

## Guides

- **[English Guide](guide_eng.md)**
- **[French Guide / Guide en français](guide_fr.md)**

## Topics Covered

- VPS selection and setup (Contabo)
- DNS configuration (MX, SPF, DKIM, DMARC)
- Mailcow installation and configuration
- Mailbox creation (UI + API)
- Email deliverability testing
- Migration from Zoho Mail
- Server security (SSH keys, Fail2ban, firewall)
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

## Cost

~**$5.88/month** (~$70.56/year) on Contabo Cloud VPS 10 with auto-backup.

## Author

Hadrien Gayap — March 2026
