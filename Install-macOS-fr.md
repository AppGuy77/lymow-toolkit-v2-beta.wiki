🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · **🇫🇷 Français** · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt)

# Installer sur macOS

Fonctionne sur les Mac **Apple Silicon** (puces M / A) comme sur les Mac **Intel**.

## 1. Télécharger et décompresser

Depuis la **[dernière version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**,
téléchargez **`lymow-mac-vX.Y.Z.tar.gz`** et décompressez-le (double-clic, ou `tar xzf`). Vous obtenez
un dossier `lymow-mac`.

## 2. Installer

Ouvrez le **Terminal**, faites un `cd` dans ce dossier, puis lancez :

```bash
sudo bash install.sh
```

### Pourquoi `sudo` est nécessaire

Personne ne devrait accorder des droits d'administrateur sans raison, alors voici la raison exacte.

macOS possède une fonction de confidentialité appelée **Accès au réseau local** qui empêche les applications
de communiquer avec les autres appareils de votre propre réseau tant que vous ne les avez pas autorisées. La caméra
en direct de votre tondeuse, c'est exactement cela : une connexion directe entre ce Mac et la tondeuse sur votre Wi-Fi.

macOS ne *demande* cette autorisation que pour certains types de connexion, et la caméra n'en fait pas partie.
Installée comme application d'arrière-plan ordinaire, la connexion du Toolkit à la tondeuse est refusée par le
système avant même de quitter le Mac — signalée comme **« No route to host »** — et il n'y a rien à activer dans
les Réglages Système. La caméra échoue alors indéfiniment sur un réseau qui fonctionne parfaitement.

Les services d'arrière-plan installés avec `sudo` ne sont pas soumis à cette restriction. C'est toute la raison.

`sudo` sert **uniquement** à installer le service d'arrière-plan (dans `/Library/LaunchDaemons`) et l'application
du Bureau. Rien n'est envoyé nulle part, aucun autre logiciel n'est installé au niveau du système, et
`sudo bash uninstall.sh` supprime tout cela.

### Il peut se déplacer tout seul, et c'est voulu

Si vous l'avez décompressé dans **Téléchargements**, **Bureau** ou **Documents**, l'installateur se copie dans
`/usr/local/lymow-toolkit` et poursuit depuis là. macOS interdit aux services d'arrière-plan de lire ces dossiers —
même en root — donc un Toolkit installé dans l'un d'eux ne pourrait jamais démarrer. Il vous prévient quand il se
déplace. Ensuite, la vraie installation se trouve là, et la copie que vous avez décompressée peut être supprimée.

L'installateur télécharge aussi le petit assistant caméra **go2rtc** (nécessaire pour la caméra en direct en Wi-Fi) et un
**Python** pris en charge si votre Mac n'en a pas. Rien d'autre n'est installé au niveau du système.

## 3. Ouvrir

Le Toolkit est **déjà en marche** — il démarre au démarrage du Mac et se relance s'il s'arrête, exactement
comme les versions Windows et Linux.

Double-cliquez sur **Lymow Toolkit** sur votre Bureau. Il ouvre **http://127.0.0.1:8787**, et démarre d'abord
le service s'il est arrêté. Puis suivez
**[Premier démarrage et connexion](First-Run-and-Sign-In-fr)**.

Depuis votre **iPhone/iPad** sur le même Wi-Fi, utilisez le lien `http://<IP-de-votre-Mac>:8787` affiché par
`install.sh`, puis utilisez le code QR de l'application → **Sur l'écran d'accueil** pour le garder comme bouton
d'application. (L'IP se trouve sous  → Réglages Système → Wi-Fi → Détails.) Si macOS demande d'autoriser
les connexions entrantes, cliquez sur **Autoriser**.

## L'arrêter

Utilisez le bouton **Éteindre** du Toolkit, à côté de Se déconnecter. Il demande confirmation, parce que tant que
le Toolkit est éteint, rien ne surveille la tondeuse — pas d'alertes, pas de reprise automatique, pas de pause
automatique de sécurité.

Relancez-le depuis l'application **Lymow Toolkit** sur votre Bureau. Redémarrer le Mac le relance aussi ;
l'éteindre ne le désactive pas.

## Se connecter avec Google ou Apple

La connexion par e-mail et mot de passe fonctionne sans rien faire. **« Se connecter avec Google »** et
**« Se connecter avec Apple »** ont besoin d'un navigateur pour capter la réponse de connexion, et `install.sh` s'en charge pour vous :

- Il construit une petite application auxiliaire — **« Lymow Sign-In.app »**, créée directement sur votre Mac
  pendant l'installation — qui capte la réponse. La première fois, votre navigateur demande la permission d'ouvrir
  **« Lymow Sign-In »** : autorisez-la, et cochez **Toujours autoriser** pour qu'il ne redemande plus jamais.
  `install.sh` affiche `[2b] macOS — Google/Apple sign-in handler registered`.
- Ouvrir le tableau de bord **depuis votre téléphone ou un autre ordinateur** fonctionne aussi : le toolkit
  remarque que vous n'êtes pas sur le Mac lui-même et affiche le navigateur de connexion directement dans le
  tableau de bord.

Plus de détails : **[Premier démarrage et connexion](First-Run-and-Sign-In-fr)**.

## Facultatif : une icône d'application cliquable

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Ouvrez le `.dmg` et faites glisser l'application dans Applications.

## Le garder en marche

Depuis la **v1.44.0**, macOS exécute le Toolkit comme service d'arrière-plan, comme Windows et Linux. Il démarre au
démarrage du Mac, se relance s'il s'arrête, et n'a pas besoin d'une fenêtre de Terminal ouverte. C'est important,
parce que **les tontes programmées et les protections de sécurité ne fonctionnent que tant que le Toolkit tourne**.

Avant la v1.44.0, il ne tournait que tant qu'une fenêtre de Terminal restait ouverte et ne revenait jamais après un
redémarrage, si bien que la surveillance s'arrêtait sans prévenir. Si vous êtes sur une version plus ancienne, la
mise à jour corrige cela.

Le Mac doit tout de même rester éveillé pour continuer à surveiller. Si le vôtre se met en veille, envisagez plutôt
de l'exécuter sur une machine toujours allumée : un Raspberry Pi, un NAS ou Home Assistant. Voir
**[Installer avec Docker](Install-Docker-fr)** et
**[Installer l'application HA (module complémentaire)](Install-Home-Assistant-fr)**.

Notez que le toolkit n'a plus besoin d'être sur le même réseau que la tondeuse — tout passe par le cloud, sauf
le chemin gratuit de la caméra en Wi-Fi. Voir **[Onglet Télécommande](Remote-Tab-fr)** pour ce que cela implique
pour la consommation de données de la caméra.

## Prérequis

Juste macOS et une connexion Internet. Le Toolkit a besoin de **Python 3.10 ou plus récent** et de l'assistant caméra **go2rtc** ;
`install.sh` les trouve si vous les avez et les télécharge sinon — rien n'est installé au niveau du système et on
ne vous demande jamais d'aller chercher quoi que ce soit.

(Apple fournit Python 3.9, qui est trop ancien. L'installateur s'en rend compte et télécharge une version prise en
charge dans son propre dossier plutôt que de toucher à votre système.)

Le lien d'accès hors du domicile a besoin d'un petit assistant, téléchargé de la même façon — en arrière-plan,
avec ce qu'il a fait consigné dans `vendor/cloudflared/install.log`. Si ce téléchargement n'aboutit pas, le
toolkit l'installe lui-même au prochain démarrage (v1.46.3 et plus récent), donc l'accès à distance n'est jamais
quelque chose à réinstaller. Voir **[Accès à distance et votre téléphone](Remote-Access-and-Phone-fr)**.

Vous préférez un conteneur ? Utilisez plutôt le téléchargement **[Docker](Install-Docker-fr)**.

## Mise à jour

Depuis la v1.44.0, le Toolkit vous prévient quand une nouvelle version est disponible et peut l'installer pour vous —
**Réglages → Mises à jour**, ou le ⚠️ dans l'en-tête. Pour mettre à jour à la main, téléchargez la version
`lymow-mac` plus récente et relancez `sudo bash install.sh` ; il réutilise vos identifiants et vos sauvegardes.
Voir **[Mise à jour](Updating-fr)**.

## Désinstallation

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Lancez-le depuis le vrai dossier d'installation — `/usr/local/lymow-toolkit` si l'installateur s'y est déplacé.
Il supprime le service d'arrière-plan et l'application du Bureau, ainsi que les fichiers.

Voir **[Désinstallation](Uninstalling-fr)**.
