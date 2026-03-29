# Self-Hosted Mail Server Guide

## From Zero to Production — Mailcow on Contabo VPS

**Organization:** John LeBlanc  
**Domain:** johnleblanc.ca  
**Author:** Hadrien Gayap  
**Date:** March 28, 2026  
**Stack:** Mailcow (Dockerized) on Ubuntu 24.04 LTS  
**VPS Provider:** Contabo  

---

## Table of Contents

1. [Overview and Architecture](#1-overview-and-architecture)
2. [VPS Selection and Purchase](#2-vps-selection-and-purchase)
3. [Initial Server Setup](#3-initial-server-setup)
4. [DNS Configuration](#4-dns-configuration)
5. [Mailcow Installation](#5-mailcow-installation)
6. [Post-Installation Configuration](#6-post-installation-configuration)
7. [Creating Mailboxes](#7-creating-mailboxes)
8. [Testing Deliverability](#8-testing-deliverability)
9. [Migration from Zoho Mail](#9-migration-from-zoho-mail)
10. [Server Security](#10-server-security)
11. [Client Configuration](#11-client-configuration)
12. [Maintenance and Operations](#12-maintenance-and-operations)
13. [Troubleshooting](#13-troubleshooting)

---

## 1. Overview and Architecture

### How Email Works

When someone sends an email to `contact@johnleblanc.ca`, the following happens:

1. The sender's mail server queries DNS for the **MX record** of `johnleblanc.ca`
2. DNS returns `mail.johnleblanc.ca` (which resolves to the VPS IP via the A record)
3. The sender's server connects to port 25 (SMTP) on the VPS
4. Postfix receives the mail and checks **SPF**, **DKIM**, and **DMARC** authentication
5. rspamd scans for spam, ClamAV scans for viruses
6. Dovecot delivers the mail to the user's mailbox
7. The user reads the mail via **IMAP** (port 993) or the **SOGo webmail**

### The Mailcow Stack

Mailcow is a Docker-based mail server suite that bundles all necessary components:

| Container | Role | Port(s) |
|-----------|------|---------|
| Postfix | MTA — sends and receives mail via SMTP | 25, 587, 465 |
| Dovecot | MDA — stores mail, serves via IMAP | 993, 143 |
| SOGo | Webmail + calendar + contacts | 443 (via Nginx) |
| rspamd | Anti-spam + DKIM signing | Internal |
| ClamAV | Antivirus scanning | Internal |
| Nginx | Reverse proxy + TLS termination | 80, 443 |
| MariaDB | Database for Mailcow config | Internal |
| Redis | Cache and session storage | Internal |
| Unbound | Local DNS resolver | Internal |
| ACME | Let's Encrypt certificate management | Internal |

### Requirements for a Mail Server

A self-hosted mail server requires:

- **Static IPv4 address** — mail servers must have a fixed IP
- **Open port 25** — required for SMTP relay between servers
- **Reverse DNS (PTR record)** — Gmail and Outlook reject mail from IPs without valid PTR
- **Clean IP reputation** — the IP must not be on spam blacklists
- **Properly configured DNS** — MX, SPF, DKIM, DMARC records

---

## 2. VPS Selection and Purchase

### Provider Comparison

We evaluated several VPS providers against mail server requirements:

| Criteria | Contabo | Hetzner | RackNerd |
|----------|---------|---------|----------|
| 4GB RAM Price | $4.95/mo | $10.59/mo | $24.59/mo (regular) |
| Port 25 | Open by default | Blocked ~1 month | Open by default |
| Reverse DNS | Via control panel | Via console | Via SolusVM |
| IPv4 included | Yes (free) | +$0.60/mo | Yes (free) |
| US Datacenter | NYC, St. Louis, Seattle | Ashburn VA | Multiple |
| Bandwidth | Unlimited | 1 TB | 3 TB |
| 3-year cost | ~$178 | ~$381 | ~$886 |

### Why Contabo

Contabo Cloud VPS 10 was selected because:

- **8 GB RAM** at $4.95/mo — double the RAM of competitors at half the price
- Port 25 open by default — no waiting period or support tickets
- Reverse DNS configurable directly in the control panel
- US East (NYC) datacenter available for North American latency
- Unlimited bandwidth included
- Established provider since 2003

### Ordering the VPS

1. Go to `https://contabo.com/en-us/vps/`
2. Select **Cloud VPS 10** (4 vCPU, 8 GB RAM, 75 GB NVMe or 150 GB SSD)
3. Configuration:
   - **Term:** 12 months (best price) or monthly
   - **Region:** European Union (free) — latency difference is imperceptible for email
   - **Storage:** 150 GB SSD (more space, adequate performance for email)
   - **Image:** Ubuntu 24.04
   - **Auto Backup:** Enabled (+$0.93/mo) — essential for a mail server
4. Set a strong root password
5. Complete payment

**Total cost:** ~$5.88/month (monthly billing with backup)

After ordering, Contabo provisions the VPS within 30 minutes and sends an email with:
- IP address
- Root credentials
- IPv6 subnet

---

## 3. Initial Server Setup

### 3.1 Verify IP Reputation

Before any setup, check that the assigned IP is not blacklisted:

1. Go to `https://mxtoolbox.com/blacklists.aspx`
2. Enter the VPS IP address
3. Verify all checks return "OK"

If the IP is blacklisted, open a Contabo support ticket to request a different IP.

### 3.2 Generate SSH Key (on your local machine)

```bash
# Check if you already have a key
ls ~/.ssh/id_ed25519.pub

# If not, generate one
ssh-keygen -t ed25519 -C "johnleblanc"

# Copy the key to the server
ssh-copy-id root@YOUR_VPS_IP
```

### 3.3 First Connection

```bash
ssh root@YOUR_VPS_IP
```

### 3.4 Verify Server Specs

```bash
cat /etc/os-release && free -h && df -h
```

Expected output:
- Ubuntu 24.04 LTS
- ~7.8 GB RAM available
- ~143 GB disk free (for 150 GB SSD)

### 3.5 Configure Hostname

```bash
hostnamectl set-hostname mail.johnleblanc.ca
echo "YOUR_VPS_IP mail.johnleblanc.ca" >> /etc/hosts
```

### 3.6 Configure Reverse DNS (PTR Record)

In the **Contabo Customer Control Panel**:

1. Go to **Network Services → Reverse DNS Management**
2. Click the edit icon next to your IPv4 address
3. Set PTR Record to: `mail.johnleblanc.ca`
4. Click **Update**
5. Repeat for IPv6 if listed

### 3.7 Install Docker

```bash
apt update && apt upgrade -y
curl -fsSL https://get.docker.com | sh
systemctl enable --now docker
docker --version
```

### 3.8 Fix DNS Resolution (if needed)

If `docker compose pull` fails with DNS timeout errors:

```bash
echo "nameserver 8.8.8.8" > /etc/resolv.conf
echo "nameserver 1.1.1.1" >> /etc/resolv.conf
```

---

## 4. DNS Configuration

### 4.1 Understanding the DNS Records

| Record | Purpose |
|--------|---------|
| A `mail` | Points `mail.johnleblanc.ca` to the VPS IP |
| MX `@` | Tells other servers where to deliver mail for the domain |
| TXT SPF | Declares which IPs are authorized to send mail for the domain |
| TXT DKIM | Public key for email signature verification |
| TXT DMARC | Policy for handling unauthenticated mail |
| CNAME autodiscover | Auto-configuration for Outlook clients |
| CNAME autoconfig | Auto-configuration for Thunderbird clients |

### 4.2 Pre-Migration DNS Setup

These records are added **before** switching the MX from the old provider. Add them in your DNS management panel (IONOS, Namecheap, Cloudflare, etc.):

```
Type      Host              Value                                          TTL
A         mail              YOUR_VPS_IP                                    1 minute
TXT       _dmarc            v=DMARC1; p=quarantine; rua=mailto:postmaster@johnleblanc.ca; pct=100    1 minute
CNAME     autodiscover      mail.johnleblanc.ca                      1 minute
CNAME     autoconfig        mail.johnleblanc.ca                      1 minute
```

**Do NOT modify the existing MX records yet** — the old mail provider must continue receiving mail until Mailcow is fully tested.

### 4.3 MX Cutover (after Mailcow is tested)

When ready to switch:

1. **Delete** all old MX records (e.g., Zoho's `mx.zohocloud.ca`, `mx2.zohocloud.ca`, `mx3.zohocloud.ca`)
2. **Add** new MX record:

```
Type      Host    Value                        Priority    TTL
MX        @       mail.johnleblanc.ca    10          1 minute
```

3. **Update** the SPF record:

```
Type      Host    Value
TXT       @       v=spf1 mx a ip4:YOUR_VPS_IP -all
```

### 4.4 DKIM Record (after Mailcow generates the key)

The DKIM key is generated inside Mailcow after installation. The record looks like:

```
Type      Host                Value
TXT       dkim._domainkey     v=DKIM1;k=rsa;t=s;s=email;p=MIIBIjANBgkq... (long key)
```

---

## 5. Mailcow Installation

### 5.1 Clone and Configure

```bash
cd /opt
git clone https://github.com/mailcow/mailcow-dockerized
cd mailcow-dockerized
./generate_config.sh
```

The script prompts for:

1. **Mail server hostname (FQDN):** `mail.johnleblanc.ca`
2. **Timezone:** `America/Moncton`
3. **Branch:** `1` (master — stable, recommended)
4. **IPv6 Docker settings:** `Y` (create daemon.json with IPv6)

Note: The Spamhaus ASN check may fail with "Check failed! Maybe a DNS or Network problem?" — this is non-critical if you already verified the IP manually.

### 5.2 Pull Docker Images

```bash
docker compose pull
```

This downloads ~20 container images. Takes 2-5 minutes.

### 5.3 Start Mailcow

```bash
docker compose up -d
```

All containers should show "Started" or "Healthy".

### 5.4 Force IPv4 for Outbound Mail

Gmail rejects mail from IPv6 addresses without valid PTR records. Force Postfix to use IPv4:

```bash
echo 'inet_protocols = ipv4' > /opt/mailcow-dockerized/data/conf/postfix/extra.cf
docker compose restart postfix-mailcow
```

### 5.5 Access the Admin Panel

1. Open `https://mail.johnleblanc.ca`
2. Switch to **Administrator Login** (at the bottom of the page)
3. Login with `admin` / `moohoo`
4. **Immediately change the admin password** in System settings

---

## 6. Post-Installation Configuration

### 6.1 Add Your Domain

1. Go to **Email → Configuration → Domains**
2. Click **Add Domain**
3. Domain: `johnleblanc.ca`
4. Set the domain quota (e.g., 40 GB total)
5. Save

### 6.2 Generate DKIM Key

1. In the Domains list, click the blue **DNS** button next to your domain
2. The DKIM key is auto-generated
3. Copy the full TXT record value
4. Add it as a TXT record in your DNS:
   - Host: `dkim._domainkey`
   - Value: the full `v=DKIM1;k=rsa;...` string

### 6.3 Verify DNS Status

Click the **DNS** button next to your domain in Mailcow. It shows a checklist:

- A record: should be green
- PTR record: should be green
- MX record: will show old provider until cutover
- SPF: will show old provider until updated
- DKIM: should be green after DNS propagation
- DMARC: should be green
- autodiscover / autoconfig: should be green

---

## 7. Creating Mailboxes

### Via the Admin Interface

1. Go to **Email → Configuration → Mailboxes**
2. Click **Add Mailbox**
3. Fill in:
   - **Username:** local part (e.g., `contact`, `hadrien.gayap`)
   - **Full Name:** display name
   - **Domain:** `johnleblanc.ca`
   - **Password:** strong password
   - **Quota:** per-mailbox limit in MB (e.g., 5120 for 5 GB)
4. Save

### Via the API (for batch creation)

```bash
MAILCOW_API_KEY="your-api-key"  # Generate in Admin → API
HOST="https://mail.johnleblanc.ca"

curl -X POST "${HOST}/api/v1/add/mailbox" \
  -H "X-API-Key: ${MAILCOW_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "local_part": "alice",
    "domain": "johnleblanc.ca",
    "name": "Alice Tremblay",
    "password": "SecurePassword123!",
    "password2": "SecurePassword123!",
    "quota": "5120",
    "active": "1"
  }'
```

### Creating Aliases

Aliases redirect mail without creating a full mailbox:

```bash
curl -X POST "${HOST}/api/v1/add/alias" \
  -H "X-API-Key: ${MAILCOW_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "address": "info@johnleblanc.ca",
    "goto": "contact@johnleblanc.ca",
    "active": "1"
  }'
```

---

## 8. Testing Deliverability

### 8.1 Test Outbound (Before MX Cutover)

You can send mail from Mailcow even before switching the MX:

1. Login to SOGo: `https://mail.johnleblanc.ca/SOGo`
2. Compose and send a test email to a Gmail address
3. Verify it arrives in the **Inbox** (not Spam)
4. In Gmail, click the three dots → **Show Original** and check:
   - `dkim=pass` — DKIM signature is valid
   - `spf=pass` or `spf=softfail` — SPF (softfail is OK before cutover)
   - `dmarc=pass` — DMARC policy passes

### 8.2 Test Inbound (After MX Cutover)

1. Send an email from Gmail to `contact@johnleblanc.ca`
2. Check SOGo — the mail should appear in the inbox
3. If it bounces, check Postfix logs:

```bash
cd /opt/mailcow-dockerized
docker compose logs postfix-mailcow | tail -30
```

### 8.3 Full Deliverability Test

Send a test email to `check-auth@verifier.port25.com` or use `https://www.mail-tester.com`. Aim for a score of 9/10 or higher.

### 8.4 Verify DNS Records

```bash
dig MX johnleblanc.ca +short
dig TXT johnleblanc.ca +short
dig TXT dkim._domainkey.johnleblanc.ca +short
dig TXT _dmarc.johnleblanc.ca +short
dig -x YOUR_VPS_IP +short
```

---

## 9. Migration from Zoho Mail

### 9.1 Prerequisites

- IMAP access enabled in Zoho (Settings → Mail Accounts → IMAP → enable)
- Application password generated in Zoho (My Account → Security → App Passwords) if 2FA is enabled
- The correct IMAP server hostname for your Zoho region:
  - Global: `imappro.zoho.com`
  - Canada: `imap.zohocloud.ca`
  - EU: `imappro.zoho.eu`
  - India: `imappro.zoho.in`
- 2FA temporarily disabled on the target Mailcow mailbox (or use an app password)

### 9.2 Install imapsync

imapsync is not in the Ubuntu 24.04 repositories. Install it manually:

```bash
# Install dependencies
apt install -y libauthen-ntlm-perl libcgi-pm-perl libcrypt-openssl-rsa-perl \
  libdata-uniqid-perl libencode-imaputf7-perl libfile-copy-recursive-perl \
  libfile-tail-perl libio-compress-perl libio-socket-inet6-perl \
  libio-socket-ssl-perl libio-tee-perl libhtml-parser-perl \
  libjson-webtoken-perl libmail-imapclient-perl libparse-recdescent-perl \
  libmodule-scandeps-perl libpar-packer-perl libreadonly-perl \
  libregexp-common-perl libsys-meminfo-perl libterm-readkey-perl \
  libtest-mockobject-perl libtest-pod-perl libunicode-string-perl \
  liburi-perl libwww-perl libtest-nowarnings-perl libtest-deep-perl \
  libtest-warn-perl make cpanminus

# Download imapsync
curl -L https://raw.githubusercontent.com/imapsync/imapsync/master/imapsync \
  -o /usr/local/bin/imapsync
chmod +x /usr/local/bin/imapsync

# Verify
imapsync --version
```

### 9.3 Run the Migration

```bash
imapsync \
  --host1 imap.zohocloud.ca \
  --port1 993 --ssl1 \
  --user1 "hadrien.gayap@johnleblanc.ca" \
  --password1 "ZOHO_APP_PASSWORD" \
  --host2 127.0.0.1 \
  --port2 993 --ssl2 \
  --user2 "hadrien.gayap@johnleblanc.ca" \
  --password2 "MAILCOW_PASSWORD" \
  --automap \
  --exclude "^Trash$|^Junk$|^Spam$"
```

**Key notes:**
- `--automap` maps Zoho folder names to standard names
- `--exclude` skips trash and spam folders
- imapsync is idempotent — you can run it multiple times safely
- For Zoho Canada, use `imap.zohocloud.ca` (not `imappro.zoho.com`)

### 9.4 Post-Migration Checklist

- Verify old emails appear in SOGo
- Re-enable 2FA on the Mailcow mailbox
- Change the Mailcow password to a strong one
- Keep the Zoho account active for 2-3 weeks as a safety net
- Run imapsync once more after a few days to catch any stragglers

---

## 10. Server Security

### 10.1 SSH Key-Only Authentication

```bash
# Verify SSH key login works first (open a second terminal)
ssh root@YOUR_VPS_IP

# If it connects without a password, disable password auth
sed -i 's/^#*PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
systemctl restart ssh
```

### 10.2 Fail2ban

```bash
apt install -y fail2ban

cat > /etc/fail2ban/jail.d/mailcow.conf << 'EOF'
[mailcow-auth]
enabled = true
port = smtp,submission,smtps,imap,imaps,pop3,pop3s
filter = mailcow-auth
logpath = /opt/mailcow-dockerized/data/logs/dovecot/auth.log
maxretry = 5
findtime = 3600
bantime = 86400
EOF

cat > /etc/fail2ban/filter.d/mailcow-auth.conf << 'EOF'
[Definition]
failregex = ^.*auth failed.*rip=<HOST>.*$
EOF

systemctl enable --now fail2ban
```

### 10.3 Automatic Security Updates

```bash
apt install -y unattended-upgrades
echo 'Unattended-Upgrade::Automatic-Reboot "false";' > /etc/apt/apt.conf.d/51myconfig
dpkg-reconfigure -plow unattended-upgrades
# Answer "Yes" when prompted
```

### 10.4 Firewall (Optional)

Contabo offers a free firewall in their control panel. Alternatively, use `ufw`:

```bash
ufw allow 22/tcp    # SSH
ufw allow 25/tcp    # SMTP
ufw allow 80/tcp    # HTTP (Let's Encrypt)
ufw allow 443/tcp   # HTTPS (Webmail)
ufw allow 465/tcp   # SMTPS
ufw allow 587/tcp   # Submission
ufw allow 993/tcp   # IMAPS
ufw allow 143/tcp   # IMAP
ufw allow 4190/tcp  # Sieve
ufw enable
```

---

## 11. Client Configuration

### IMAP/SMTP Settings

| Setting | Value |
|---------|-------|
| Incoming Server (IMAP) | `mail.johnleblanc.ca` |
| Incoming Port | 993 |
| Incoming Security | SSL/TLS |
| Outgoing Server (SMTP) | `mail.johnleblanc.ca` |
| Outgoing Port | 587 |
| Outgoing Security | STARTTLS |
| Username | Full email address (e.g., `hadrien.gayap@johnleblanc.ca`) |
| Password | Your Mailcow mailbox password (or app password if 2FA is enabled) |

### Gmail Mobile App

1. Settings → Add Account → Other
2. Enter your email address
3. Select IMAP
4. Enter the settings above

### Outlook Desktop

1. File → Add Account
2. Enter your email address
3. Select "Advanced Setup" → IMAP
4. Enter the settings above

### Apple Mail (macOS / iOS)

1. System Preferences → Internet Accounts → Add Other → Mail Account
2. Enter your email and password
3. macOS should auto-detect settings via `autodiscover` and `autoconfig` CNAME records

### 2FA and App Passwords

If 2FA is enabled on the Mailcow mailbox, regular passwords will not work for IMAP/SMTP clients. You must generate an **app password** in the Mailcow user interface:

1. Login to `https://mail.johnleblanc.ca` as the user (not admin)
2. Go to Settings → App Passwords
3. Generate a new app password for each client
4. Use the generated password instead of your regular password

---

## 12. Maintenance and Operations

### 12.1 Updating Mailcow

```bash
cd /opt/mailcow-dockerized
./update.sh
```

Run this regularly (monthly) to get security patches and new features.

### 12.2 Viewing Logs

```bash
cd /opt/mailcow-dockerized

# All services
docker compose logs -f --tail=50

# Specific services
docker compose logs -f postfix-mailcow       # SMTP (sending/receiving)
docker compose logs -f dovecot-mailcow       # IMAP (client connections)
docker compose logs -f rspamd-mailcow        # Spam filtering
docker compose logs -f nginx-mailcow         # Web/TLS
docker compose logs -f acme-mailcow          # Let's Encrypt certificates
```

### 12.3 Restarting Services

```bash
# Restart a single service
docker compose restart postfix-mailcow

# Restart everything
docker compose down && docker compose up -d
```

### 12.4 Backups

Contabo Auto Backup provides daily automated backups with 10 restore points. For additional manual backups:

```bash
# Database backup
docker compose exec mysql-mailcow \
  mysqldump --all-databases --single-transaction \
  > /root/backups/mailcow-db-$(date +%Y%m%d).sql

# Mail data backup (vmail volume)
docker run --rm \
  -v mailcowdockerized_vmail-vol-1:/source:ro \
  -v /root/backups:/backup \
  alpine tar czf /backup/vmail-$(date +%Y%m%d).tar.gz -C /source .
```

### 12.5 Automated Backup Cron Job

```bash
# Add to crontab (crontab -e)
0 3 * * * cd /opt/mailcow-dockerized && ./helper-scripts/backup_and_restore.sh backup all --delete-days 30
```

### 12.6 Monitoring Disk Usage

```bash
# Overall disk usage
df -h

# Mailcow-specific
docker system df

# Per-mailbox usage (via admin UI)
# Email → Mailboxes shows quota usage per mailbox
```

---

## 13. Troubleshooting

### Gmail Rejects Mail — "IP does not have a PTR record"

**Cause:** Postfix is sending via IPv6, which has no PTR record configured.

**Fix:**
```bash
echo 'inet_protocols = ipv4' > /opt/mailcow-dockerized/data/conf/postfix/extra.cf
docker compose restart postfix-mailcow
```

### Mail Lands in Spam

Check authentication headers in the received email:
- `spf=fail` → Update SPF record to include your VPS IP
- `dkim=fail` → Verify DKIM DNS record matches Mailcow's generated key
- `dmarc=fail` → Ensure SPF or DKIM passes with domain alignment

### DNS Resolution Fails on the VPS

**Symptom:** `docker compose pull` fails with timeout errors.

**Fix:**
```bash
echo "nameserver 8.8.8.8" > /etc/resolv.conf
echo "nameserver 1.1.1.1" >> /etc/resolv.conf
```

### imapsync Authentication Failed

Common causes:
- **Source server:** Wrong IMAP hostname (use `imap.zohocloud.ca` for Zoho Canada, not `imappro.zoho.com`)
- **Source server:** IMAP access not enabled in the source provider's settings
- **Source server:** 2FA enabled but not using an app password
- **Destination server:** 2FA blocking IMAP login — disable temporarily or use app password
- **Both:** Using `PLAIN` auth when the server expects `LOGIN` — remove `--authmech` flags and let imapsync negotiate

### "Domain quota exceeded" When Creating Mailboxes

The total quota allocated to all mailboxes exceeds the domain quota.

**Fix:** Edit the domain → increase the total domain quota (e.g., 40960 MB for 40 GB).

### Cannot Access Admin Panel

If you see the user login page instead of admin:
- Look for a toggle at the **bottom** of the login page to switch to "Administrator Login"
- The admin login uses `admin` as the username (not an email address)

### Let's Encrypt Certificate Not Issued

Verify the A record for `mail.johnleblanc.ca` is propagated:
```bash
dig A mail.johnleblanc.ca +short
```

Check ACME logs:
```bash
docker compose logs acme-mailcow | tail -20
```

The A record must resolve to the VPS IP before Mailcow can obtain a certificate.

---

## Quick Reference

### URLs

| Service | URL |
|---------|-----|
| Mailcow Admin | `https://mail.johnleblanc.ca` (admin login) |
| Webmail (SOGo) | `https://mail.johnleblanc.ca/SOGo` |
| rspamd UI | `https://mail.johnleblanc.ca/rspamd` |

### DNS Records Summary

```
A         mail                    167.86.84.73
MX        @                       mail.johnleblanc.ca (priority 10)
TXT       @                       v=spf1 mx a ip4:167.86.84.73 -all
TXT       dkim._domainkey         v=DKIM1;k=rsa;t=s;s=email;p=MIIBIj...
TXT       _dmarc                  v=DMARC1; p=quarantine; rua=mailto:postmaster@johnleblanc.ca; pct=100
CNAME     autodiscover            mail.johnleblanc.ca
CNAME     autoconfig              mail.johnleblanc.ca
PTR       167.86.84.73            mail.johnleblanc.ca (configured at Contabo)
```

### Essential Commands

```bash
# SSH into the server
ssh root@167.86.84.73

# Navigate to Mailcow
cd /opt/mailcow-dockerized

# Check service status
docker compose ps

# View real-time logs
docker compose logs -f --tail=50

# Restart a service
docker compose restart postfix-mailcow

# Update Mailcow
./update.sh

# Check disk space
df -h

# Check memory usage
free -h
```

### Cost Breakdown

| Item | Monthly | Annual |
|------|---------|--------|
| Contabo VPS (Cloud VPS 10) | $4.95 | $59.40 |
| Auto Backup | $0.93 | $11.16 |
| **Total** | **$5.88** | **$70.56** |

---

*Guide created during the initial setup session on March 28, 2026.*
*Self-hosted email: full control, full learning, full ownership.*