🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · **🇫🇷 Français** · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt)

# Désinstallation

Sur toutes les plateformes, **supprimer le programme** et **supprimer vos données** (connexion, sauvegardes
de cartes, réglages, historique) sont deux choses distinctes. Supprimer le programme laisse vos données intactes, à dessein, pour qu'une
réinstallation reprenne là où vous en étiez. Supprimer les données est une étape délibérée et séparée — et
elle est **irréversible**.

> **Désinstaller le Toolkit ne touche pas à votre tondeuse.** Vos cartes, vos zones et les réglages propres à la
> tondeuse vivent sur la tondeuse et dans votre compte Lymow. Les programmations que vous avez créées *dans le Toolkit*
> cessent de se déclencher, parce qu'elles s'exécutent depuis votre ordinateur — mais toute programmation faite dans l'application
> Lymow officielle n'est pas concernée.

## Windows

1. Paramètres → **Applications** → **Lymow Toolkit** → **Désinstaller**.

Cela arrête et supprime le service `LymowToolkit`, les fichiers du programme, les raccourcis et la
règle de pare-feu.

2. Pour supprimer aussi vos données — **irréversible** :

```
C:\ProgramData\Lymow
```

Supprimez ce dossier. Le désinstalleur le conserve volontairement.

## macOS

À partir de la **v1.44.0**, macOS installe un service d'arrière-plan et une application sur le Bureau, la désinstallation nécessite donc
`sudo` — et doit être lancée depuis le **vrai dossier d'installation**, c'est-à-dire `/usr/local/lymow-toolkit` si
l'installateur s'y est déplacé lors de l'installation.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Supprimez ensuite le dossier d'installation lui-même.

Sauter `uninstall.sh` laisse le service d'arrière-plan en place : il est configuré pour se relancer tout seul, il
continuerait donc à démarrer à chaque démarrage de l'ordinateur depuis un dossier que vous avez supprimé.

Sur les **versions plus anciennes** (avant la v1.44.0), il n'y avait pas de service — `bash uninstall.sh` sans `sudo`
suffisait, et vous supprimiez simplement le dossier `lymow-mac`.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Supprimez ensuite le dossier `lymow-ubuntu` si vous voulez qu'il disparaisse entièrement.

## Docker

Arrêtez et supprimez le conteneur ainsi que les images qu'il a construites :

```bash
docker compose down --rmi all
```

Votre dossier **`./data`** n'est pas touché par cette opération. Pour supprimer aussi votre connexion enregistrée, vos cartes et vos
réglages — **irréversible**, et `docker compose down` ne le fait volontairement *pas* à votre place :

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Pour repartir de zéro, videz aussi les couches de construction en cache :

```bash
docker builder prune
```

## Home Assistant

Sur la page de l'application Lymow Toolkit, cliquez sur **Désinstaller**. Cela supprime l'application et ses données en même temps.

Pour cesser aussi de suivre le dépôt : **Paramètres → Applications → Installer une application → ⋮ → Dépôts** →
supprimez `https://github.com/AppGuy77/lymow-toolkit-v2-beta`.

*(Home Assistant 2026.2 a renommé les **Modules complémentaires** en **Applications**. Sur une version plus ancienne, ce menu est
**Paramètres → Modules complémentaires → Boutique des modules complémentaires → ⋮ → Dépôts**.)*

## Sauvegarder d'abord

S'il y a la moindre chance que vous reveniez, ce qui vaut la peine d'être conservé, ce sont vos **sauvegardes de cartes**. Dans
**[Réglages](Settings-Tab-fr)** → Cartes, utilisez **Sauvegarder la carte actuelle** pour enregistrer un point de restauration cloud
pour chaque carte avant de supprimer quoi que ce soit — elles restent sur votre compte et peuvent être restaurées plus tard,
même sur une nouvelle installation. Voir **[Cartes, zones et sauvegardes](Maps-Zones-and-Backups-fr)**.
