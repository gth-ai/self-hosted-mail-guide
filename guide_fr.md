# Guide de serveur de courriel auto-hébergé

## De zéro à la production — Mailcow sur VPS Contabo

**Organisation :** John LeBlanc
**Domaine :** johnleblanc.ca
**Auteur :** Hadrien Gayap
**Date :** 28 mars 2026
**Stack :** Mailcow (Dockerisé) sur Ubuntu 24.04 LTS
**Fournisseur VPS :** Contabo

---

## Table des matières

1. [Vue d'ensemble et architecture](#1-vue-densemble-et-architecture)
2. [Sélection et achat du VPS](#2-sélection-et-achat-du-vps)
3. [Configuration initiale du serveur](#3-configuration-initiale-du-serveur)
4. [Configuration DNS](#4-configuration-dns)
5. [Installation de Mailcow](#5-installation-de-mailcow)
6. [Configuration post-installation](#6-configuration-post-installation)
7. [Création des boîtes courriel](#7-création-des-boîtes-courriel)
8. [Test de délivrabilité](#8-test-de-délivrabilité)
9. [Migration depuis Zoho Mail](#9-migration-depuis-zoho-mail)
10. [Sécurité du serveur](#10-sécurité-du-serveur)
11. [Configuration des clients](#11-configuration-des-clients)
12. [Maintenance et opérations](#12-maintenance-et-opérations)
13. [Dépannage](#13-dépannage)

---

## 1. Vue d'ensemble et architecture

### Comment fonctionne le courriel

Quand quelqu'un envoie un courriel à `contact@johnleblanc.ca`, voici ce qui se passe :

1. Le serveur de l'expéditeur interroge le DNS pour l'enregistrement **MX** de `johnleblanc.ca`
2. Le DNS retourne `mail.johnleblanc.ca` (qui résout vers l'IP du VPS via l'enregistrement A)
3. Le serveur de l'expéditeur se connecte au port 25 (SMTP) du VPS
4. Postfix reçoit le courriel et vérifie l'authentification **SPF**, **DKIM** et **DMARC**
5. rspamd analyse le spam, ClamAV analyse les virus
6. Dovecot livre le courriel dans la boîte de l'utilisateur
7. L'utilisateur lit le courriel via **IMAP** (port 993) ou le **webmail SOGo**

### La pile Mailcow

Mailcow est une suite de serveur de courriel basée sur Docker qui regroupe tous les composants nécessaires :

| Conteneur | Rôle | Port(s) |
|-----------|------|---------|
| Postfix | MTA — envoie et reçoit le courriel via SMTP | 25, 587, 465 |
| Dovecot | MDA — stocke le courriel, sert via IMAP | 993, 143 |
| SOGo | Webmail + calendrier + contacts | 443 (via Nginx) |
| rspamd | Anti-spam + signature DKIM | Interne |
| ClamAV | Analyse antivirus | Interne |
| Nginx | Proxy inverse + terminaison TLS | 80, 443 |
| MariaDB | Base de données pour la configuration Mailcow | Interne |
| Redis | Cache et stockage de sessions | Interne |
| Unbound | Résolveur DNS local | Interne |
| ACME | Gestion des certificats Let's Encrypt | Interne |

### Prérequis pour un serveur de courriel

Un serveur de courriel auto-hébergé nécessite :

- **Adresse IPv4 statique** — les serveurs de courriel doivent avoir une IP fixe
- **Port 25 ouvert** — requis pour le relais SMTP entre serveurs
- **DNS inversé (enregistrement PTR)** — Gmail et Outlook rejettent les courriels provenant d'IP sans PTR valide
- **Réputation IP propre** — l'IP ne doit pas être sur des listes noires de spam
- **DNS correctement configuré** — enregistrements MX, SPF, DKIM, DMARC

---

## 2. Sélection et achat du VPS

### Comparaison des fournisseurs

Nous avons évalué plusieurs fournisseurs VPS selon les exigences d'un serveur de courriel :

| Critère | Contabo | Hetzner | RackNerd |
|---------|---------|---------|----------|
| Prix 4 Go RAM | 4,95 $/mois | 10,59 $/mois | 24,59 $/mois (régulier) |
| Port 25 | Ouvert par défaut | Bloqué ~1 mois | Ouvert par défaut |
| DNS inversé | Via panneau de contrôle | Via console | Via SolusVM |
| IPv4 incluse | Oui (gratuit) | +0,60 $/mois | Oui (gratuit) |
| Centre de données US | NYC, St. Louis, Seattle | Ashburn VA | Multiple |
| Bande passante | Illimitée | 1 To | 3 To |
| Coût sur 3 ans | ~178 $ | ~381 $ | ~886 $ |

### Pourquoi Contabo

Le Cloud VPS 10 de Contabo a été sélectionné car :

- **8 Go de RAM** à 4,95 $/mois — le double de RAM des concurrents à la moitié du prix
- Port 25 ouvert par défaut — pas d'attente ni de ticket de support
- DNS inversé configurable directement dans le panneau de contrôle
- Centre de données US Est (NYC) disponible pour la latence en Amérique du Nord
- Bande passante illimitée incluse
- Fournisseur établi depuis 2003

### Commander le VPS

1. Aller sur `https://contabo.com/en-us/vps/`
2. Sélectionner **Cloud VPS 10** (4 vCPU, 8 Go RAM, 75 Go NVMe ou 150 Go SSD)
3. Configuration :
   - **Durée :** 12 mois (meilleur prix) ou mensuel
   - **Région :** Union Européenne (gratuit) — la différence de latence est imperceptible pour le courriel
   - **Stockage :** 150 Go SSD (plus d'espace, performance adéquate pour le courriel)
   - **Image :** Ubuntu 24.04
   - **Sauvegarde auto :** Activée (+0,93 $/mois) — essentiel pour un serveur de courriel
4. Définir un mot de passe root fort
5. Compléter le paiement

**Coût total :** ~5,88 $/mois (facturation mensuelle avec sauvegarde)

Après la commande, Contabo provisionne le VPS en 30 minutes et envoie un courriel avec :
- L'adresse IP
- Les identifiants root
- Le sous-réseau IPv6

---

## 3. Configuration initiale du serveur

### 3.1 Vérifier la réputation de l'IP

Avant toute configuration, vérifier que l'IP attribuée n'est pas sur une liste noire :

1. Aller sur `https://mxtoolbox.com/blacklists.aspx`
2. Entrer l'adresse IP du VPS
3. Vérifier que tous les tests retournent « OK »

Si l'IP est sur une liste noire, ouvrir un ticket de support Contabo pour demander une IP différente.

### 3.2 Générer une clé SSH (sur votre machine locale)

```bash
# Vérifier si vous avez déjà une clé
ls ~/.ssh/id_ed25519.pub

# Sinon, en générer une
ssh-keygen -t ed25519 -C "johnleblanc"

# Copier la clé sur le serveur
ssh-copy-id root@IP_DE_VOTRE_VPS
```

### 3.3 Première connexion

```bash
ssh root@IP_DE_VOTRE_VPS
```

### 3.4 Vérifier les spécifications du serveur

```bash
cat /etc/os-release && free -h && df -h
```

Résultat attendu :
- Ubuntu 24.04 LTS
- ~7,8 Go de RAM disponibles
- ~143 Go d'espace disque libre (pour 150 Go SSD)

### 3.5 Configurer le nom d'hôte

```bash
hostnamectl set-hostname mail.johnleblanc.ca
echo "IP_DE_VOTRE_VPS mail.johnleblanc.ca" >> /etc/hosts
```

### 3.6 Configurer le DNS inversé (enregistrement PTR)

Dans le **Panneau de contrôle client Contabo** :

1. Aller dans **Services réseau → Gestion du DNS inversé**
2. Cliquer sur l'icône d'édition à côté de votre adresse IPv4
3. Définir l'enregistrement PTR à : `mail.johnleblanc.ca`
4. Cliquer sur **Mettre à jour**
5. Répéter pour IPv6 si listé

### 3.7 Installer Docker

```bash
apt update && apt upgrade -y
curl -fsSL https://get.docker.com | sh
systemctl enable --now docker
docker --version
```

### 3.8 Corriger la résolution DNS (si nécessaire)

Si `docker compose pull` échoue avec des erreurs de délai DNS :

```bash
echo "nameserver 8.8.8.8" > /etc/resolv.conf
echo "nameserver 1.1.1.1" >> /etc/resolv.conf
```

---

## 4. Configuration DNS

### 4.1 Comprendre les enregistrements DNS

| Enregistrement | Objectif |
|----------------|----------|
| A `mail` | Pointe `mail.johnleblanc.ca` vers l'IP du VPS |
| MX `@` | Indique aux autres serveurs où livrer le courriel pour le domaine |
| TXT SPF | Déclare quelles IP sont autorisées à envoyer du courriel pour le domaine |
| TXT DKIM | Clé publique pour la vérification de signature du courriel |
| TXT DMARC | Politique de traitement du courriel non authentifié |
| CNAME autodiscover | Auto-configuration pour les clients Outlook |
| CNAME autoconfig | Auto-configuration pour les clients Thunderbird |

### 4.2 Configuration DNS pré-migration

Ces enregistrements sont ajoutés **avant** de changer le MX de l'ancien fournisseur. Ajoutez-les dans votre panneau de gestion DNS (IONOS, Namecheap, Cloudflare, etc.) :

```
Type      Hôte              Valeur                                         TTL
A         mail              IP_DE_VOTRE_VPS                                1 minute
TXT       _dmarc            v=DMARC1; p=quarantine; rua=mailto:postmaster@johnleblanc.ca; pct=100    1 minute
CNAME     autodiscover      mail.johnleblanc.ca                            1 minute
CNAME     autoconfig        mail.johnleblanc.ca                            1 minute
```

**Ne PAS modifier les enregistrements MX existants pour l'instant** — l'ancien fournisseur de courriel doit continuer à recevoir les courriels jusqu'à ce que Mailcow soit entièrement testé.

### 4.3 Basculement MX (après que Mailcow est testé)

Quand tout est prêt :

1. **Supprimer** tous les anciens enregistrements MX (ex. : `mx.zohocloud.ca`, `mx2.zohocloud.ca`, `mx3.zohocloud.ca` de Zoho)
2. **Ajouter** le nouvel enregistrement MX :

```
Type      Hôte    Valeur                      Priorité    TTL
MX        @       mail.johnleblanc.ca         10          1 minute
```

3. **Mettre à jour** l'enregistrement SPF :

```
Type      Hôte    Valeur
TXT       @       v=spf1 mx a ip4:IP_DE_VOTRE_VPS -all
```

### 4.4 Enregistrement DKIM (après que Mailcow génère la clé)

La clé DKIM est générée dans Mailcow après l'installation. L'enregistrement ressemble à :

```
Type      Hôte                Valeur
TXT       dkim._domainkey     v=DKIM1;k=rsa;t=s;s=email;p=MIIBIjANBgkq... (longue clé)
```

---

## 5. Installation de Mailcow

### 5.1 Cloner et configurer

```bash
cd /opt
git clone https://github.com/mailcow/mailcow-dockerized
cd mailcow-dockerized
./generate_config.sh
```

Le script demande :

1. **Nom d'hôte du serveur de courriel (FQDN) :** `mail.johnleblanc.ca`
2. **Fuseau horaire :** `America/Moncton`
3. **Branche :** `1` (master — stable, recommandé)
4. **Paramètres Docker IPv6 :** `Y` (créer daemon.json avec IPv6)

Note : La vérification ASN de Spamhaus peut échouer avec « Check failed! Maybe a DNS or Network problem? » — ce n'est pas critique si vous avez déjà vérifié l'IP manuellement.

### 5.2 Télécharger les images Docker

```bash
docker compose pull
```

Cela télécharge ~20 images de conteneurs. Prend 2 à 5 minutes.

### 5.3 Démarrer Mailcow

```bash
docker compose up -d
```

Tous les conteneurs doivent afficher « Started » ou « Healthy ».

### 5.4 Forcer IPv4 pour le courriel sortant

Gmail rejette les courriels provenant d'adresses IPv6 sans enregistrement PTR valide. Forcer Postfix à utiliser IPv4 :

```bash
echo 'inet_protocols = ipv4' > /opt/mailcow-dockerized/data/conf/postfix/extra.cf
docker compose restart postfix-mailcow
```

### 5.5 Accéder au panneau d'administration

1. Ouvrir `https://mail.johnleblanc.ca`
2. Basculer vers **Connexion Administrateur** (en bas de la page)
3. Se connecter avec `admin` / `moohoo`
4. **Changer immédiatement le mot de passe admin** dans les paramètres Système

---

## 6. Configuration post-installation

### 6.1 Ajouter votre domaine

1. Aller dans **Courriel → Configuration → Domaines**
2. Cliquer sur **Ajouter un domaine**
3. Domaine : `johnleblanc.ca`
4. Définir le quota du domaine (ex. : 40 Go au total)
5. Enregistrer

### 6.2 Générer la clé DKIM

1. Dans la liste des domaines, cliquer sur le bouton bleu **DNS** à côté de votre domaine
2. La clé DKIM est auto-générée
3. Copier la valeur complète de l'enregistrement TXT
4. L'ajouter comme enregistrement TXT dans votre DNS :
   - Hôte : `dkim._domainkey`
   - Valeur : la chaîne complète `v=DKIM1;k=rsa;...`

### 6.3 Vérifier l'état DNS

Cliquer sur le bouton **DNS** à côté de votre domaine dans Mailcow. Il affiche une liste de vérification :

- Enregistrement A : devrait être vert
- Enregistrement PTR : devrait être vert
- Enregistrement MX : affichera l'ancien fournisseur jusqu'au basculement
- SPF : affichera l'ancien fournisseur jusqu'à la mise à jour
- DKIM : devrait être vert après la propagation DNS
- DMARC : devrait être vert
- autodiscover / autoconfig : devrait être vert

---

## 7. Création des boîtes courriel

### Via l'interface d'administration

1. Aller dans **Courriel → Configuration → Boîtes courriel**
2. Cliquer sur **Ajouter une boîte courriel**
3. Remplir :
   - **Nom d'utilisateur :** partie locale (ex. : `contact`, `hadrien.gayap`)
   - **Nom complet :** nom d'affichage
   - **Domaine :** `johnleblanc.ca`
   - **Mot de passe :** mot de passe fort
   - **Quota :** limite par boîte en Mo (ex. : 5120 pour 5 Go)
4. Enregistrer

### Via l'API (pour la création en lot)

```bash
MAILCOW_API_KEY="votre-cle-api"  # Générer dans Admin → API
HOST="https://mail.johnleblanc.ca"

curl -X POST "${HOST}/api/v1/add/mailbox" \
  -H "X-API-Key: ${MAILCOW_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "local_part": "alice",
    "domain": "johnleblanc.ca",
    "name": "Alice Tremblay",
    "password": "MotDePasseSecurise123!",
    "password2": "MotDePasseSecurise123!",
    "quota": "5120",
    "active": "1"
  }'
```

### Création d'alias

Les alias redirigent le courriel sans créer une boîte complète :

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

## 8. Test de délivrabilité

### 8.1 Tester l'envoi (avant le basculement MX)

Vous pouvez envoyer du courriel depuis Mailcow même avant de basculer le MX :

1. Se connecter à SOGo : `https://mail.johnleblanc.ca/SOGo`
2. Composer et envoyer un courriel test à une adresse Gmail
3. Vérifier qu'il arrive dans la **Boîte de réception** (pas dans le spam)
4. Dans Gmail, cliquer sur les trois points → **Afficher l'original** et vérifier :
   - `dkim=pass` — la signature DKIM est valide
   - `spf=pass` ou `spf=softfail` — SPF (softfail est OK avant le basculement)
   - `dmarc=pass` — la politique DMARC passe

### 8.2 Tester la réception (après le basculement MX)

1. Envoyer un courriel depuis Gmail à `contact@johnleblanc.ca`
2. Vérifier dans SOGo — le courriel devrait apparaître dans la boîte de réception
3. S'il rebondit, vérifier les journaux Postfix :

```bash
cd /opt/mailcow-dockerized
docker compose logs postfix-mailcow | tail -30
```

### 8.3 Test complet de délivrabilité

Envoyer un courriel test à `check-auth@verifier.port25.com` ou utiliser `https://www.mail-tester.com`. Viser un score de 9/10 ou plus.

### 8.4 Vérifier les enregistrements DNS

```bash
dig MX johnleblanc.ca +short
dig TXT johnleblanc.ca +short
dig TXT dkim._domainkey.johnleblanc.ca +short
dig TXT _dmarc.johnleblanc.ca +short
dig -x IP_DE_VOTRE_VPS +short
```

---

## 9. Migration depuis Zoho Mail

### 9.1 Prérequis

- Accès IMAP activé dans Zoho (Paramètres → Comptes de messagerie → IMAP → activer)
- Mot de passe d'application généré dans Zoho (Mon compte → Sécurité → Mots de passe d'application) si la 2FA est activée
- Le bon nom d'hôte du serveur IMAP pour votre région Zoho :
  - Global : `imappro.zoho.com`
  - Canada : `imap.zohocloud.ca`
  - UE : `imappro.zoho.eu`
  - Inde : `imappro.zoho.in`
- 2FA temporairement désactivée sur la boîte Mailcow cible (ou utiliser un mot de passe d'application)

### 9.2 Installer imapsync

imapsync n'est pas dans les dépôts Ubuntu 24.04. L'installer manuellement :

```bash
# Installer les dépendances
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

# Télécharger imapsync
curl -L https://raw.githubusercontent.com/imapsync/imapsync/master/imapsync \
  -o /usr/local/bin/imapsync
chmod +x /usr/local/bin/imapsync

# Vérifier
imapsync --version
```

### 9.3 Lancer la migration

```bash
imapsync \
  --host1 imap.zohocloud.ca \
  --port1 993 --ssl1 \
  --user1 "hadrien.gayap@johnleblanc.ca" \
  --password1 "MOT_DE_PASSE_APP_ZOHO" \
  --host2 127.0.0.1 \
  --port2 993 --ssl2 \
  --user2 "hadrien.gayap@johnleblanc.ca" \
  --password2 "MOT_DE_PASSE_MAILCOW" \
  --automap \
  --exclude "^Trash$|^Junk$|^Spam$"
```

**Notes importantes :**
- `--automap` mappe les noms de dossiers Zoho aux noms standards
- `--exclude` ignore les dossiers corbeille et spam
- imapsync est idempotent — vous pouvez le relancer plusieurs fois en toute sécurité
- Pour Zoho Canada, utiliser `imap.zohocloud.ca` (pas `imappro.zoho.com`)

### 9.4 Liste de vérification post-migration

- Vérifier que les anciens courriels apparaissent dans SOGo
- Réactiver la 2FA sur la boîte Mailcow
- Changer le mot de passe Mailcow pour un mot de passe fort
- Garder le compte Zoho actif pendant 2-3 semaines comme filet de sécurité
- Relancer imapsync après quelques jours pour rattraper les retardataires

---

## 10. Sécurité du serveur

### 10.1 Authentification SSH par clé uniquement

```bash
# Vérifier d'abord que la connexion par clé SSH fonctionne (ouvrir un second terminal)
ssh root@IP_DE_VOTRE_VPS

# Si la connexion se fait sans mot de passe, désactiver l'authentification par mot de passe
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

### 10.3 Mises à jour de sécurité automatiques

```bash
apt install -y unattended-upgrades
echo 'Unattended-Upgrade::Automatic-Reboot "false";' > /etc/apt/apt.conf.d/51myconfig
dpkg-reconfigure -plow unattended-upgrades
# Répondre « Oui » quand demandé
```

### 10.4 Pare-feu (optionnel)

Contabo offre un pare-feu gratuit dans leur panneau de contrôle. Alternativement, utiliser `ufw` :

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

## 11. Configuration des clients

### Paramètres IMAP/SMTP

| Paramètre | Valeur |
|-----------|--------|
| Serveur entrant (IMAP) | `mail.johnleblanc.ca` |
| Port entrant | 993 |
| Sécurité entrante | SSL/TLS |
| Serveur sortant (SMTP) | `mail.johnleblanc.ca` |
| Port sortant | 587 |
| Sécurité sortante | STARTTLS |
| Nom d'utilisateur | Adresse courriel complète (ex. : `hadrien.gayap@johnleblanc.ca`) |
| Mot de passe | Votre mot de passe de boîte Mailcow (ou mot de passe d'application si la 2FA est activée) |

### Application mobile Gmail

1. Paramètres → Ajouter un compte → Autre
2. Entrer votre adresse courriel
3. Sélectionner IMAP
4. Entrer les paramètres ci-dessus

### Outlook Bureau

1. Fichier → Ajouter un compte
2. Entrer votre adresse courriel
3. Sélectionner « Configuration avancée » → IMAP
4. Entrer les paramètres ci-dessus

### Apple Mail (macOS / iOS)

1. Préférences Système → Comptes Internet → Ajouter un autre → Compte Mail
2. Entrer votre courriel et mot de passe
3. macOS devrait détecter automatiquement les paramètres via les enregistrements CNAME `autodiscover` et `autoconfig`

### 2FA et mots de passe d'application

Si la 2FA est activée sur la boîte Mailcow, les mots de passe normaux ne fonctionneront pas pour les clients IMAP/SMTP. Vous devez générer un **mot de passe d'application** dans l'interface utilisateur Mailcow :

1. Se connecter à `https://mail.johnleblanc.ca` en tant qu'utilisateur (pas admin)
2. Aller dans Paramètres → Mots de passe d'application
3. Générer un nouveau mot de passe d'application pour chaque client
4. Utiliser le mot de passe généré au lieu de votre mot de passe habituel

---

## 12. Maintenance et opérations

### 12.1 Mettre à jour Mailcow

```bash
cd /opt/mailcow-dockerized
./update.sh
```

Exécuter régulièrement (mensuellement) pour obtenir les correctifs de sécurité et les nouvelles fonctionnalités.

### 12.2 Consulter les journaux

```bash
cd /opt/mailcow-dockerized

# Tous les services
docker compose logs -f --tail=50

# Services spécifiques
docker compose logs -f postfix-mailcow       # SMTP (envoi/réception)
docker compose logs -f dovecot-mailcow       # IMAP (connexions clients)
docker compose logs -f rspamd-mailcow        # Filtrage spam
docker compose logs -f nginx-mailcow         # Web/TLS
docker compose logs -f acme-mailcow          # Certificats Let's Encrypt
```

### 12.3 Redémarrer les services

```bash
# Redémarrer un seul service
docker compose restart postfix-mailcow

# Tout redémarrer
docker compose down && docker compose up -d
```

### 12.4 Sauvegardes

La sauvegarde automatique Contabo fournit des sauvegardes quotidiennes avec 10 points de restauration. Pour des sauvegardes manuelles supplémentaires :

```bash
# Sauvegarde de la base de données
docker compose exec mysql-mailcow \
  mysqldump --all-databases --single-transaction \
  > /root/backups/mailcow-db-$(date +%Y%m%d).sql

# Sauvegarde des données courriel (volume vmail)
docker run --rm \
  -v mailcowdockerized_vmail-vol-1:/source:ro \
  -v /root/backups:/backup \
  alpine tar czf /backup/vmail-$(date +%Y%m%d).tar.gz -C /source .
```

### 12.5 Tâche cron de sauvegarde automatisée

```bash
# Ajouter au crontab (crontab -e)
0 3 * * * cd /opt/mailcow-dockerized && ./helper-scripts/backup_and_restore.sh backup all --delete-days 30
```

### 12.6 Surveiller l'utilisation du disque

```bash
# Utilisation globale du disque
df -h

# Spécifique à Mailcow
docker system df

# Utilisation par boîte (via l'interface admin)
# Courriel → Boîtes courriel affiche l'utilisation du quota par boîte
```

---

## 13. Dépannage

### Gmail rejette le courriel — « IP does not have a PTR record »

**Cause :** Postfix envoie via IPv6, qui n'a pas d'enregistrement PTR configuré.

**Solution :**
```bash
echo 'inet_protocols = ipv4' > /opt/mailcow-dockerized/data/conf/postfix/extra.cf
docker compose restart postfix-mailcow
```

### Le courriel arrive dans le spam

Vérifier les en-têtes d'authentification dans le courriel reçu :
- `spf=fail` → Mettre à jour l'enregistrement SPF pour inclure l'IP de votre VPS
- `dkim=fail` → Vérifier que l'enregistrement DNS DKIM correspond à la clé générée par Mailcow
- `dmarc=fail` → S'assurer que SPF ou DKIM passe avec l'alignement du domaine

### La résolution DNS échoue sur le VPS

**Symptôme :** `docker compose pull` échoue avec des erreurs de délai d'attente.

**Solution :**
```bash
echo "nameserver 8.8.8.8" > /etc/resolv.conf
echo "nameserver 1.1.1.1" >> /etc/resolv.conf
```

### Échec d'authentification imapsync

Causes courantes :
- **Serveur source :** Mauvais nom d'hôte IMAP (utiliser `imap.zohocloud.ca` pour Zoho Canada, pas `imappro.zoho.com`)
- **Serveur source :** Accès IMAP non activé dans les paramètres du fournisseur source
- **Serveur source :** 2FA activée mais sans utiliser un mot de passe d'application
- **Serveur destination :** 2FA bloquant la connexion IMAP — désactiver temporairement ou utiliser un mot de passe d'application
- **Les deux :** Utilisation de l'auth `PLAIN` quand le serveur attend `LOGIN` — supprimer les drapeaux `--authmech` et laisser imapsync négocier

### « Domain quota exceeded » lors de la création de boîtes

Le quota total alloué à toutes les boîtes dépasse le quota du domaine.

**Solution :** Modifier le domaine → augmenter le quota total du domaine (ex. : 40960 Mo pour 40 Go).

### Impossible d'accéder au panneau admin

Si vous voyez la page de connexion utilisateur au lieu de admin :
- Chercher un bouton bascule en **bas** de la page de connexion pour passer à « Connexion Administrateur »
- La connexion admin utilise `admin` comme nom d'utilisateur (pas une adresse courriel)

### Certificat Let's Encrypt non émis

Vérifier que l'enregistrement A pour `mail.johnleblanc.ca` est propagé :
```bash
dig A mail.johnleblanc.ca +short
```

Vérifier les journaux ACME :
```bash
docker compose logs acme-mailcow | tail -20
```

L'enregistrement A doit résoudre vers l'IP du VPS avant que Mailcow puisse obtenir un certificat.

---

## Référence rapide

### URLs

| Service | URL |
|---------|-----|
| Admin Mailcow | `https://mail.johnleblanc.ca` (connexion admin) |
| Webmail (SOGo) | `https://mail.johnleblanc.ca/SOGo` |
| Interface rspamd | `https://mail.johnleblanc.ca/rspamd` |

### Résumé des enregistrements DNS

```
A         mail                    167.86.84.73
MX        @                       mail.johnleblanc.ca (priorité 10)
TXT       @                       v=spf1 mx a ip4:167.86.84.73 -all
TXT       dkim._domainkey         v=DKIM1;k=rsa;t=s;s=email;p=MIIBIj...
TXT       _dmarc                  v=DMARC1; p=quarantine; rua=mailto:postmaster@johnleblanc.ca; pct=100
CNAME     autodiscover            mail.johnleblanc.ca
CNAME     autoconfig              mail.johnleblanc.ca
PTR       167.86.84.73            mail.johnleblanc.ca (configuré chez Contabo)
```

### Commandes essentielles

```bash
# Se connecter au serveur en SSH
ssh root@167.86.84.73

# Naviguer vers Mailcow
cd /opt/mailcow-dockerized

# Vérifier l'état des services
docker compose ps

# Voir les journaux en temps réel
docker compose logs -f --tail=50

# Redémarrer un service
docker compose restart postfix-mailcow

# Mettre à jour Mailcow
./update.sh

# Vérifier l'espace disque
df -h

# Vérifier l'utilisation mémoire
free -h
```

### Ventilation des coûts

| Élément | Mensuel | Annuel |
|---------|---------|--------|
| VPS Contabo (Cloud VPS 10) | 4,95 $ | 59,40 $ |
| Sauvegarde auto | 0,93 $ | 11,16 $ |
| **Total** | **5,88 $** | **70,56 $** |

---

*Guide créé lors de la session de configuration initiale le 28 mars 2026.*
*Courriel auto-hébergé : contrôle total, apprentissage total, propriété totale.*
