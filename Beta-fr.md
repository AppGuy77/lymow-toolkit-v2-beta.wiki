🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · **🇫🇷 Français** · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt)

# Lymow Toolkit v2 Bêta

**Ce wiki et ses téléchargements concernent la BÊTA v2 de la Lymow Toolkit.** La Toolkit stable (v1.54.x) a ses propres pages : https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## À qui s'adresse la bêta

La v2, c'est le **mode flotte** : faire fonctionner deux tondeuses ou plus comme une seule. Elle marche aussi avec une seule tondeuse, mais elle est pour l'instant recommandée aux personnes ayant **deux tondeuses ou plus** — ce sont elles qui profitent des nouveautés, et elles qui peuvent nous dire si ça tient. Avec une seule tondeuse, on ne perd rien à rester sur la Toolkit stable jusqu'à ce que la v2 devienne la Toolkit stable.

## Ce que « bêta » veut dire

- La ligne v2 est complète et testée sur la flotte de l'auteur. Il lui faut maintenant de vraies flottes, de vrais réseaux et de vraies erreurs.
- Les versions bêta sont publiées sur **ce** dépôt et se mettent à jour depuis la Toolkit comme n'importe quelle version — mais seulement vers des bêtas plus récentes. La Toolkit stable ne voit jamais une bêta, et une bêta ne voit jamais le canal stable.
- Quand assez de personnes en seront satisfaites, la v2 deviendra la Toolkit stable et ce canal bêta fermera. La dernière bêta vous dira où aller.

## Ce qui change sur votre machine

- La bêta **s'installe par-dessus** votre Toolkit actuelle — même programme, même service d'arrière-plan, même dossier de données. Votre connexion, vos cartes, réglages, programmes, historique et cartes de chaleur sont conservés.
- **Revenir en arrière :** réinstallez la Toolkit stable depuis https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. Vos données sont conservées dans les deux sens.
- **Home Assistant :** la bêta est un **dépôt d'add-on séparé** (https://github.com/AppGuy77/lymow-toolkit-v2-beta). Home Assistant le traite comme un second add-on avec ses propres données : vous vous y reconnectez, et vous devez **arrêter l'add-on v1** pendant que la bêta tourne — les deux utilisent le réseau hôte sur le port 8787. Voir [Installation — Home Assistant](Install-Home-Assistant-fr).
- **Docker :** l'image bêta est `ghcr.io/appguy77/lymow-toolkit-v2-beta`. Les fichiers compose du paquet bêta pointent déjà dessus.
- Il n'y a **pas de dossier Google Drive** pour les bêtas ; les téléchargements sont uniquement sur la page des versions.

## Numéros de version

Les bêtas sont `2.0.0-beta`, puis `2.1.0-beta` pour les nouvelles fonctions et `2.0.1-beta` (et ainsi de suite) pour les correctifs — toujours avec le suffixe `-beta`. L'avis de mise à jour de la Toolkit les ordonne correctement.

## Signaler un problème

1. Ouvrez **Données avancées → Journal des événements** et copiez les lignes autour du moment concerné — chaque commande envoyée par la Toolkit, chaque défaut signalé par la tondeuse et chaque écriture confirmée ou rejetée y figure par son nom.
2. Notez la tondeuse (nom), ce que vous avez fait (quelle page, quel bouton) et ce que vous attendiez.
3. Ouvrez un ticket : https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues — ou postez dans le [groupe Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/).

Problèmes de sécurité : voir [Signaler des bugs et la sécurité](Reporting-Bugs-and-Security-fr).

## Limites connues de cette bêta

- La grille des caméras fait tourner un relais par caméra sur votre ordinateur ; une très grande flotte sur une petite machine (un Pi) peut peiner avec beaucoup de caméras WiFi à la fois.
- Les tondeuses d'un autre emplacement n'apparaissent que si cet emplacement (ou « Tous les emplacements ») est choisi dans l'en-tête.
- Un programme créé en mode flotte est enregistré par tondeuse ; supprimer la copie propre d'une tondeuse la retire du programme.
