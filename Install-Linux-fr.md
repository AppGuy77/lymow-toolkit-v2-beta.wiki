🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · **🇫🇷 Français** · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt)

# Installer sur Linux / Ubuntu / Raspberry Pi

S'installe comme **service d'arrière-plan 24 h/24** sur Ubuntu, Debian, Raspberry Pi OS et similaires.
Fonctionne sur les machines Intel/AMD et ARM. C'est la meilleure configuration pour la programmation, parce que
la machine est en général toujours allumée.

Vous préférez un conteneur ? Utilisez plutôt **[Docker](Install-Docker-fr)** — même application.

## 1. Télécharger et décompresser

Depuis la **[dernière version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)** :

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Installer

```bash
sudo bash install.sh
```

C'est toute l'installation. Elle met en place un environnement Python local, installe le petit assistant caméra **go2rtc**
(nécessaire pour la caméra en direct en Wi-Fi), installe le service d'arrière-plan, ouvre le pare-feu, récupère
facultativement l'assistant d'accès à distance, puis affiche votre **lien local et un code QR**.

Chaque étape rapporte ce qui s'est réellement passé — si quelque chose n'a pas pu être installé, elle le dit et
montre la vraie erreur plutôt qu'un message générique. Le lien affiché est vérifié avant d'être montré.

L'assistant d'accès à distance se télécharge en arrière-plan pour ne jamais retarder l'installation, et ce qu'il
a fait est consigné dans `vendor/cloudflared/install.log`. Si ce téléchargement n'aboutit pas, le toolkit installe
l'assistant lui-même au prochain démarrage (v1.46.3 et plus récent) — pas besoin de réinstaller.

Vous pouvez le relancer sans risque — il est idempotent, et le relancer est exactement la façon de mettre à jour.

## 3. Ouvrir

- Sur cette machine : **http://127.0.0.1:8787**
- Depuis un téléphone ou un autre appareil sur le même Wi-Fi : le lien `http://<cette-ip>:8787` affiché par
  `install.sh`.

Sur votre téléphone, utilisez **Sur l'écran d'accueil** pour le garder comme bouton d'application. Puis suivez
**[Premier démarrage et connexion](First-Run-and-Sign-In-fr)**.

## Se connecter avec Google — sur un bureau *comme* sur un serveur sans écran

La connexion par e-mail/mot de passe fonctionne de la même façon partout, sans étape supplémentaire. **« Se connecter
avec Google »** a besoin d'un vrai navigateur pour capter la réponse de Google, et `install.sh` configure le cas
qui est le vôtre :

- **Ubuntu de bureau** (cette machine a un environnement graphique) : il enregistre un gestionnaire de connexion,
  donc la connexion Google se termine toute seule — cliquez, choisissez votre compte, terminé. Vous verrez
  `[2b] Desktop detected — Google sign-in handler registered`.
  Ouvrir le tableau de bord depuis votre **téléphone ou un autre PC** fonctionne aussi : le toolkit remarque que
  le visiteur n'est pas sur cette machine et affiche le navigateur de connexion directement dans le tableau de bord.
- **Serveur sans écran** (Ubuntu Server, un Pi sans bureau) : il n'y a pas de navigateur local pour capter la
  réponse, donc `install.sh` installe un petit navigateur sur la machine (Chromium) et « Se connecter avec Google »
  s'ouvre **directement dans le tableau de bord** — vous vous y connectez et cela se termine tout seul, rien à
  copier ni coller. Vous verrez
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Si Chromium ne peut pas être installé, il se rabat sur le collage de l'adresse renvoyée — et
  **la connexion par e-mail/mot de passe évite tout cela** sur un serveur.

## Le service

L'installateur crée un service systemd qui démarre au démarrage de la machine et se relance en cas d'échec :

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Laissez-le tourner.** Les tontes programmées, les protections de sécurité et la capture de l'historique se
déclenchent toutes depuis cette machine — l'onglet du navigateur n'a pas besoin d'être ouvert, mais le service doit
être actif.

## Options

| Variable | Effet |
|---|---|
| `LYMOW_PORT=8791` | Change le port d'écoute — la règle de pare-feu, le lien affiché et le service suivent tous |
| `LYMOW_NO_REMOTE=1` | Ne pas télécharger l'assistant d'accès à distance pendant l'installation |

Par exemple : `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Mise à jour

Depuis la **v1.44.0**, le Toolkit vous prévient quand une nouvelle version est disponible et peut l'installer pour
vous — **Réglages → Mises à jour**, ou le ⚠️ dans l'en-tête. Pour mettre à jour à la main, téléchargez la version
plus récente, décompressez-la par-dessus ou à côté de l'ancien dossier, et relancez `sudo bash install.sh`. Il
réutilise vos identifiants et vos sauvegardes. Voir **[Mise à jour](Updating-fr)**.

## L'arrêter

Utilisez le bouton **Éteindre** du Toolkit, à côté de Se déconnecter. Il demande confirmation, parce que tant que
le Toolkit est éteint, rien ne surveille la tondeuse.

Sur un serveur sans écran, souvenez-vous qu'il vous faudra un accès terminal ou SSH pour le relancer :

```bash
sudo systemctl start lymow
```

Redémarrer la machine le relance aussi — l'éteindre ne désactive pas le service.

## Désinstallation

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Voir **[Désinstallation](Uninstalling-fr)**.

## Un problème ?

- **Accessible sur `localhost` mais refusé depuis les autres appareils** → pare-feu. Vérifiez avec
  `sudo ufw status verbose` ; si 8787 n'est pas autorisé :
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (8788, UDP + TCP, transporte l'image de la caméra WiFi vers les navigateurs des autres PC de votre réseau.)
- **Pas accessible du tout** → vérifiez `sudo systemctl status lymow` et
  `sudo journalctl -u lymow -n 50`.

Plus de détails dans **[Dépannage](Troubleshooting-fr)**.
