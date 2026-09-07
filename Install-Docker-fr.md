🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · **🇫🇷 Français** · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt)

# Installer avec Docker

Fait tourner le toolkit dans un conteneur sur Linux, un NAS (Synology/QNAP), un Raspberry Pi, macOS ou
Windows. L'image se construit **nativement pour votre processeur** — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) et Apple Silicon.

Vous utilisez Home Assistant OS ? Utilisez plutôt l'**[add-on Home Assistant](Install-Home-Assistant-fr)**.

## La seule chose à ne pas rater : quel fichier compose

Il y a **deux** fichiers compose, et choisir le mauvais est de loin le problème Docker le plus
fréquent.

| Votre système | Commande |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Pourquoi :** le `docker-compose.yml` par défaut utilise `network_mode: host`, la configuration fiable
sur Linux/NAS/Pi — le réseau bridge de Docker n'y transmet souvent pas un port publié au reste de
votre réseau local, d'où le symptôme classique « ça marche sur `localhost`, refusé depuis mon téléphone ».
Sur Docker Desktop (Mac/Windows), le mode host se limite à localhost ; ces systèmes utilisent donc
`docker-compose.desktop.yml`, qui publie correctement le port 8787 (et le 8788, UDP + TCP, pour l'image de la
caméra WiFi sur les autres PC de votre réseau).

Astuce pour éviter de taper `-f` à chaque fois :
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Installer Docker

- **Linux :** Docker Engine + le plugin Compose — https://docs.docker.com/engine/install/
- **macOS :** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows :** Docker Desktop (backend WSL 2) — https://docs.docker.com/desktop/install/windows-install/

> **Permissions Linux :** si votre utilisateur n'est pas root et n'appartient pas au groupe `docker`, préfixez chaque
> commande `docker` par `sudo`. Pour éviter cela : `sudo usermod -aG docker $USER`, puis déconnectez-vous
> et reconnectez-vous.

## 2. Télécharger et décompresser

Depuis la **[dernière version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**,
téléchargez **`lymow-docker-vX.Y.Z.tar.gz`**, décompressez-le et faites `cd` dans le dossier.

## 3. Démarrer

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

Le premier lancement construit l'image, ce qui prend quelques minutes (plus sur un Pi). Ensuite, il
démarre instantanément.

## 4. Ouvrir

**http://localhost:8787** sur l'hôte, ou **http://\<IP-de-l'hôte\>:8787** depuis un téléphone ou un autre
ordinateur sur le même réseau. Puis suivez **[Premier démarrage et connexion](First-Run-and-Sign-In-fr)**.

**Se connecter avec Google** fonctionne ici sans aucune configuration supplémentaire : le conteneur embarque Chromium,
donc le navigateur de connexion s'ouvre directement dans le tableau de bord et se termine tout seul — rien à copier ni coller.

## Vos données

Tout ce qui compte pour vous — identifiants, sauvegardes de carte, réglages, historique — se trouve dans le dossier
**`./data`** à côté de `docker-compose.yml` (monté dans le conteneur sous `/app/data`). Il survit à
`docker compose down`, `up` et aux reconstructions d'image.

## Commandes du quotidien

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Ajoutez `-f docker-compose.desktop.yml` à chacune sur Mac/Windows.)

## Le conteneur tourne mais la page ne se charge pas

Suivez ces étapes dans l'ordre. `0B / 0B` sous NET I/O dans `docker stats` est normal et ne
veut **pas** dire qu'il est arrêté.

1. **L'hôte peut-il l'atteindre ?**
   ```bash
   curl -v http://localhost:8787
   ```
   Ça marche en local mais pas depuis les autres appareils → pare-feu ou mauvaise IP (étapes 3–4).
   Ça échoue aussi en local → étape 2.
2. **A-t-il démarré proprement, et sur quoi s'est-il lié ?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Pare-feu** —
   - Linux : `sudo ufw status verbose` ; si 8787 n'est pas autorisé,
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
     (8788, UDP + TCP, transporte l'image de la caméra WiFi vers les navigateurs des autres PC de votre réseau)
   - Windows : autorisez le TCP 8787 et l'UDP + TCP 8788 entrants (acceptez les invites de Docker, ou dans un PowerShell administrateur :
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`)
   - macOS : acceptez l'invite, ou Réglages Système → Réseau → Coupe-feu.
4. **La bonne IP ?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows), ou Réglages Système →
   Wi-Fi → Détails (macOS). Puis ouvrez `http://<cette-IP>:8787`.
5. **Port déjà utilisé ?** Sur Docker Desktop, modifiez `docker-compose.desktop.yml` et changez le
   nombre de gauche, par ex. `- "8888:8787"`, puis utilisez `http://localhost:8888`.

## Mises à jour automatiques

Le Toolkit affiche un ⚠️ quand une nouvelle version est sortie, mais un conteneur ne peut pas se remplacer lui-même — il
lui faudrait le socket Docker, c'est-à-dire root sur l'hôte. Mettez-le à jour avec :

```bash
docker compose pull
docker compose up -d
```

Pour que cela se fasse à votre place, lancez [Watchtower](https://containrrr.dev/watchtower/) à côté :

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Votre dossier `./data` — identifiants, réglages, sauvegardes de carte — n'est touché par rien de tout cela.

## Désinstaller / repartir de zéro

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
Votre `./data` n'est pas touché par cela.

Pour supprimer aussi vos identifiants enregistrés, vos cartes et vos réglages — **irréversible**, et `docker compose
down` ne le fait volontairement *pas* :
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
Et pour vider aussi les couches de build en cache : `docker builder prune`.

## Boutiques d'applications NAS : Unraid, UGREEN, Synology, QNAP

Depuis la **v1.45.0**, l'image est aussi publiée sur Docker Hub, donc elle apparaît quand vous **recherchez**
au lieu de devoir coller un chemin de registre.

- **Unraid** — onglet **Apps**, recherchez **lymow**, puis Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — dans l'application Docker, recherchez **lymow** dans le registre, ou récupérez
  `appguy77/lymow-toolkit` par son nom.
- **Docker Desktop / ligne de commande** :

```bash
docker pull appguy77/lymow-toolkit
```

Épinglez une version si vous préférez : `appguy77/lymow-toolkit:1.45.1`.

**Réglez le mode réseau sur `host`** sur chacun d'eux, comme le fichier compose par défaut — les bridges des NAS
ne transmettent très souvent pas un port publié au reste de votre réseau local, et le Toolkit paraît alors
« démarré mais injoignable ». Voir la note en haut de cette page.

`ghcr.io/appguy77/lymow-toolkit-v2-beta` fonctionne toujours et c'est ce qu'utilisent le fichier compose et l'add-on
Home Assistant — les deux registres portent une image identique, mêmes empreintes. Docker Hub n'existe que
parce que les interfaces des NAS ne savent chercher que là.

## Avancé : une seule image pour tous les processeurs

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
La plupart des gens n'en ont pas besoin — un simple `docker compose up -d` construit déjà pour votre processeur.
