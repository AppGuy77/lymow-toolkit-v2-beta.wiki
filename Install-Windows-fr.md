🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · **🇫🇷 Français** · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt)

# Installer sur Windows

Windows 10 ou 11, 64 bits. C'est l'installation la plus simple — un seul fichier, et il se configure
lui-même comme service d'arrière-plan permanent.

## 1. Télécharger

Depuis la **[dernière version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**,
récupérez :

### ✅ `LymowToolkitSetup-vX.Y.Z.msi` — utilisez celui-ci

Le `.msi` est l'installateur recommandé. Windows Defender le laisse tranquille.

### `LymowToolkitSetup-vX.Y.Z.exe` — alternative

Même programme, format d'installateur différent. Il est **non signé**, donc Windows Defender peut afficher
un avertissement de virus (souvent `Trojan:Script/Wacatac.H!ml`). **C'est un faux positif.** C'est un travers
connu de l'apprentissage automatique qui touche les installateurs non signés de ce type dans toute l'industrie —
ce n'est pas propre à ce programme et rien dedans n'est malveillant. Le seul vrai remède est un certificat de
signature de code payant. Le `.msi` évite complètement l'avertissement, et c'est exactement pour cela qu'il est
le choix par défaut. Si vous n'avez pas de raison de préférer le `.exe`, utilisez le `.msi`.

## 2. Installer

Double-cliquez sur le `.msi` et suivez les instructions. Il a besoin des droits d'administrateur, parce qu'il
installe un service Windows.

Voici ce qu'il fait concrètement :

| Élément | Emplacement |
|---|---|
| Fichiers du programme | `C:\Program Files\Lymow Toolkit` |
| Vos données (identifiants, cartes, sauvegardes, réglages) | `C:\ProgramData\Lymow` |
| Journal du service | `C:\ProgramData\Lymow\logs\service.log` |
| Service Windows | **`LymowToolkit`** — démarre automatiquement au démarrage de l'ordinateur |
| Pare-feu | Des règles entrantes pour **TCP 8787** (le tableau de bord) et **UDP + TCP 8788** (l'image de la caméra WiFi pour les navigateurs des autres PC de votre réseau), pour que les téléphones et autres PC de votre Wi-Fi puissent y accéder |
| Raccourcis | Bureau + menu Démarrer : **Lymow Toolkit** (ouvre le tableau de bord), **Lymow Tray** |

Il embarque son propre Python, `go2rtc` (la caméra en direct) et `cloudflared` — vous n'avez rien d'autre à installer.

## 3. Ouvrir

Double-cliquez sur le raccourci **Lymow Toolkit**, ou rendez-vous à l'adresse :

```
http://localhost:8787
```

Puis suivez **[Premier démarrage et connexion](First-Run-and-Sign-In-fr)**.

Depuis votre **téléphone ou un autre PC** sur le même Wi-Fi, utilisez plutôt l'adresse locale de l'ordinateur —
lancez `ipconfig` dans PowerShell et utilisez l'**adresse IPv4**, par ex. `http://192.168.1.50:8787`.
Voir **[Accès à distance et votre téléphone](Remote-Access-and-Phone-fr)**.

## L'icône de la barre d'état

**Lymow Tray** est un petit gestionnaire dans la barre d'état système — il démarre avec Windows et vous permet
de démarrer, arrêter et redémarrer le service, et d'ouvrir le tableau de bord, sans passer par la console des
services. Ce n'est qu'un panneau de commande : **le toolkit continue de tourner que la barre d'état soit ouverte
ou non**, parce que le vrai travail est fait par le service `LymowToolkit`.

## Le garder en marche

Les tontes programmées, les protections de sécurité et la capture de l'historique s'exécutent toutes depuis cet
ordinateur. Le service s'en charge automatiquement — il démarre au démarrage de l'ordinateur et reste actif **sans
aucune fenêtre ouverte ni onglet de navigateur ouvert**. Évitez simplement d'éteindre l'ordinateur à l'heure d'une
tonte programmée, et ne le mettez pas en veille. (Une machine en veille ne déclenchera pas de programmation.)

## Gérer le service à la main

Si vous en avez un jour besoin, dans un PowerShell **élevé** (administrateur) :

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Les journaux se trouvent dans `C:\ProgramData\Lymow\logs\service.log`.

## Mise à jour

Téléchargez le `.msi` plus récent et lancez-le — installez directement par-dessus, n'importe quelle version sur
n'importe quelle autre. Vos identifiants, cartes et réglages dans `C:\ProgramData\Lymow` sont conservés. Voir
**[Mise à jour](Updating-fr)**.

> **Vous venez d'une ancienne version `.exe` ?** Désinstallez d'abord l'ancienne installation `.exe` depuis
> Ajouter/Supprimer des programmes, puis installez le `.msi`.

## Désinstallation

Paramètres → Applications → **Lymow Toolkit** → Désinstaller. Voir **[Désinstallation](Uninstalling-fr)** —
y compris comment supprimer vos données enregistrées, que le désinstallateur laisse volontairement en place.

## Un problème ?

- **La page ne se charge pas / « Ce site est inaccessible »** → le service n'est peut-être pas en marche. Vérifiez
  avec `Get-Service LymowToolkit`, et consultez **[Dépannage](Troubleshooting-fr)**.
- **Ça marche sur ce PC mais pas depuis votre téléphone** → pare-feu ou mauvaise adresse IP.
  **[Dépannage](Troubleshooting-fr)** passe les deux en revue.
- **Defender a signalé le `.exe`** → voir la remarque de l'étape 1 ; utilisez le `.msi`.
