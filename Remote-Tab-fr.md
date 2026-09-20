🌐 [🇬🇧 English](Remote-Tab) · [🇳🇱 Nederlands](Remote-Tab-nl) · [🇩🇪 Deutsch](Remote-Tab-de) · **🇫🇷 Français** · [🇪🇸 Español](Remote-Tab-es) · [🇩🇰 Dansk](Remote-Tab-da) · [🇫🇮 Suomi](Remote-Tab-fi) · [🇸🇪 Svenska](Remote-Tab-sv) · [🇨🇿 Čeština](Remote-Tab-cs) · [🇸🇰 Slovenčina](Remote-Tab-sk) · [🇭🇺 Magyar](Remote-Tab-hu) · [🇪🇪 Eesti](Remote-Tab-et) · [🇱🇻 Latviešu](Remote-Tab-lv) · [🇱🇹 Lietuvių](Remote-Tab-lt) · [🇮🇹 Italiano](Remote-Tab-it) · [🇵🇹 Português](Remote-Tab-pt)

# 📷 Onglet Télécommande

Regardez à travers la caméra de la tondeuse et pilotez-la vous-même.

> ⚠️ **Lames.** La rotation manuelle des lames fait tourner de vraies lames. Tenez les personnes, les animaux et les mains à l'écart, et
> ne le faites jamais avec la tondeuse retournée ou soulevée. Voir
> **[Sécurité et avertissement](Safety-and-Disclaimer-fr)**.

## Caméra en direct et pilotage 🧰

Regardez la caméra en direct et pilotez avec un joystick à l'écran. Les **flèches ne se débloquent qu'une fois la
caméra réellement en direct**, pour que vous voyiez toujours où vous l'envoyez. Tournez votre téléphone —
ou cliquez sur le bouton **⛶** sur l'image depuis un ordinateur — pour une vue plein écran avec une mini-carte
de position. Sur téléphone, c'est le **vrai plein écran** de votre appareil (les barres du navigateur disparaissent ;
l'iPhone peut demander une touche). Si le téléphone sort du plein écran — clavier, notification, un
glissement accidentel — un bouton **⛶** centré sur l'image vous y ramène directement. Appuyer sur
**✕ Quitter** vous en laisse sorti jusqu'à ce que vous tourniez à nouveau l'appareil ou touchiez **⛶** vous-même.

La **vitesse de pilotage** se règle directement dans l'onglet Télécommande.

> **Note sur la « vitesse de déplacement » :** la vitesse de *tonte* de la tondeuse est définie au début d'une tonte, pas
> en direct. Il n'existe aucune commande cloud pour changer sa vitesse en cours de tonte — celle-là est
> uniquement Bluetooth dans l'application officielle — le Toolkit ne fait donc pas semblant de la proposer. La vitesse de pilotage
> de l'onglet Télécommande contrôle le pilotage manuel, et la vitesse de tonte se trouve dans
> **[Réglages de coupe](Cutting-Settings-Explained-fr)**.

## Wi-Fi ou 4G — et votre facture de données

La caméra diffuse que la tondeuse soit sur votre **Wi-Fi** domestique ou dehors en **4G/cellulaire**.

- Elle **utilise le Wi-Fi en priorité** (aucune donnée cellulaire) et bascule d'elle-même sur la 4G, en revenant
  au Wi-Fi dès que la tondeuse y est de nouveau joignable.
- L'état **vous indique toujours laquelle des deux vous utilisez**, pour que vous sachiez quand vous consommez
  des données cellulaires.
- **Hors de chez vous, ou quand la liaison directe ne s'établit pas, l'image arrive « via le Toolkit »** (v2.1.8) : le
  Toolkit récupère la caméra de la tondeuse sur votre réseau domestique et vous la retransmet par sa propre connexion
  authentifiée — à travers le lien distant, Home Assistant et Nabu Casa. Les pages sécurisées la décodent de façon
  logicielle, les iPhone la lisent en Apple HLS, et un PC Windows sur une page `http://` simple (Home Assistant sur le
  réseau local, `http://<address>:8787`) la lit en WebRTC via le port **8788** (UDP + TCP) de l'ordinateur du Toolkit,
  que l'installateur Windows ouvre. Quand le relais ne peut pas afficher d'image, l'état dit exactement pourquoi.
- Une commande **Liaison caméra** (**Auto / Wi-Fi / 4G**) vous permet de forcer le choix. Laissez-la sur **Auto**,
  ou choisissez **4G** si votre tondeuse ne fonctionne jamais qu'en cellulaire. Elle est présente sur les deux vues
  caméra, en plein écran et sur chaque caméra de la grille — un réglage par tondeuse, enregistré sur le serveur,
  donc identique sur chaque appareil depuis lequel vous vous connectez, et toujours votre dernier choix. Une
  tondeuse jamais réglée utilise Auto.
- **Les niveaux de signal sont les vôtres** (v2.1.5). Par défaut, l'image se reconnecte dès que le Wi-Fi de la tondeuse indique -70 dBm ou mieux, et Auto quitte le Wi-Fi quand l'image perd environ la moitié de ses images. Si votre tondeuse fonctionne avec un signal plus faible dans une partie du jardin, ouvrez **Réglages → Caméra** et déplacez les curseurs : le niveau de reconnexion Wi-Fi (-95 à -65 dBm), un signal 4G minimal facultatif avant chaque tentative 4G, la règle qu'Auto utilise pour quitter le Wi-Fi (images perdues par seconde, ou un niveau de signal Wi-Fi) et le niveau auquel Auto revient. Réglés par tondeuse et enregistrés sur le Toolkit, donc chaque appareil avec lequel vous vous connectez utilise les mêmes niveaux et une mise à jour les conserve. Une ligne en direct montre le signal actuel de la tondeuse pendant que vous choisissez.

> ### 📍 L'endroit où vous installez le Toolkit compte — pour la caméra uniquement
> Tout le reste passe par le cloud, le Toolkit peut donc vivre sur **n'importe quel ordinateur toujours allumé
> et connecté à Internet**. La seule exception est le **chemin caméra Wi-Fi gratuit**, qui ne fonctionne que lorsque
> le Toolkit est sur le **même réseau que la tondeuse**. Installez-le ailleurs et la caméra
> utilisera **toujours la 4G — c'est-à-dire des données cellulaires sur la carte SIM de votre tondeuse**. Pour la plupart des gens, le faire
> tourner à la maison, à côté de la tondeuse, est le mieux : caméra Wi-Fi gratuite à la maison, 4G seulement quand la tondeuse
> sort de la portée du Wi-Fi.

### Si la caméra ne démarre pas

- **La caméra Wi-Fi bascule toujours sur la 4G ? Vérifiez d'abord les réglages multicast de votre routeur.** L'image
  Wi-Fi est un lien direct entre votre téléphone/PC et la tondeuse, et ils se trouvent l'un l'autre
  par multicast. Activez le **multicast routing** (LAN → IPTV) *et* l'**IGMP Snooping**
  (Wireless → Professional). Si l'un des deux est désactivé, la caméra Wi-Fi ne pourra jamais se connecter — dans le
  Toolkit *comme* dans l'application Lymow officielle — tandis que la 4G continue de fonctionner. Voir
  **[Dépannage](Troubleshooting-fr)** pour un exemple de configuration qui fonctionne.
- La tondeuse doit être **réveillée**. Une caméra qui affiche « démarrage… » sans jamais arriver est le plus
  souvent une tondeuse endormie, ou à la station avec la caméra hors tension — réveillez-la, et essayez avec la
  tondeuse hors de la station.
- Le démarrage en 4G est surveillé : si aucune vidéo n'arrive, il réessaie **une fois** automatiquement puis
  vous dit clairement qu'il n'a pas pu démarrer, au lieu de tourner indéfiniment.
- Un flux qui se coupe en cours de diffusion affiche **« connexion perdue »** plutôt que de donner l'impression qu'il
  démarre encore.

Plus d'informations dans **[Dépannage](Troubleshooting-fr)**.

## Vous voyez toujours ce que fait la tondeuse 🧰

La tondeuse ne signale qu'**un seul** état à la fois, si bien qu'à l'instant où vous prenez la télécommande elle signale
« Télécommande » et rien d'autre — ce qui cachait autrefois si elle était en charge, ou si une tonte
attendait en suspens que vous la repreniez.

Le Toolkit affiche désormais l'état **réel** pendant que vous pilotez :

- **En charge** ou **Chargée** quand elle est posée sur la station et alimentée.
- **Retour à la station** quand elle rentre se recharger.
- **Tonte en attente** quand une tonte inachevée est en dessous — avec **Reprendre** toujours disponible.
- **En attente** quand il ne se passe vraiment rien d'autre.

Le code d'état brut reste affiché en dessous, rien ne vous est caché.

Un **éclair de charge ⚡** apparaît aussi à côté de la batterie partout où celle-ci est affichée. La tondeuse signale
la charge indépendamment de son état, l'éclair reste donc juste en télécommande, sur le chemin de la
station et en cours de tonte — il ne peut pas être masqué par le mode dans lequel vous êtes.

---

## Rotation manuelle des lames 🧰

Faites tourner les lames à la demande, à une vitesse choisie — **Éco, Standard, Puissance, Turbo** — ce qui est pratique
pour vérifier que le moteur des lames est en bonne santé.

> ### 🛟 Règle de sécurité intégrée
> **Dans l'onglet Télécommande, les lames ne tournent que tant qu'une image de caméra en direct arrive.** Si la
> vidéo s'arrête — connexion perdue, page fermée, panne de caméra — les lames s'arrêtent. C'est
> imposé par le Toolkit lui-même, pas par le navigateur, si bien que fermer votre ordinateur portable ou perdre le Wi-Fi
> ne peut pas laisser des lames tourner sur une machine que personne ne surveille.
>
> Cela ne s'applique qu'à la rotation **manuelle** des lames. La tonte autonome normale n'est pas concernée.

**La vitesse des lames est un niveau, pas un nombre de tours/min.** La tondeuse accepte quatre niveaux — Éco, Standard,
Puissance, Turbo — le Toolkit affiche donc des noms plutôt que des valeurs de tours/min inventées. (Le régime
*mesuré* auquel la lame tourne réellement est visible dans les diagnostics de
**[Données avancées](Advanced-Data-Tab-fr)**.)

**Ce que vous voyez est ce que font les lames.** L'affichage de la vitesse des lames montre l'état réel de la
tondeuse, pas ce qui se trouve sélectionné dans la liste — choisir Turbo sans appuyer sur Appliquer ne
prétend pas que les lames sont en Turbo. Quand la vitesse ne peut vraiment pas être connue pendant que les lames
tournent manuellement, le Toolkit **les arrête** plutôt que de vous afficher une inconnue.

### Commandes sur la caméra plein écran (onglet Télécommande uniquement)

Piloter à la main ne veut plus dire quitter l'image. Dans la vue plein écran de cet onglet, vous disposez de :

- **Boutons de vitesse des lames** sur la droite, à côté du joystick — Éco, Std, Puis., Turbo et **Désactivé**.
  Si les lames tournent déjà, toucher une vitesse la change immédiatement. Si elles sont arrêtées,
  en toucher une **les démarre**, il demande donc d'abord confirmation et exige toujours la caméra en direct.
- **Vitesse de pilotage** et **hauteur de coupe** le long du bas. La vitesse de pilotage s'applique instantanément (rien n'est
  envoyé à la tondeuse tant que vous ne pilotez pas réellement) ; la hauteur de coupe est envoyée quand vous relâchez le curseur.
- **Boutons de tâche** — **Reprendre / Pause**, **Station** et **Annuler la tâche** — pour arrêter la tondeuse, la renvoyer à la station ou la reprendre sans quitter la vidéo. Si la tondeuse s'est arrêtée sur une erreur, une bannière vous en indique la raison et le bouton Station devient **⚠ Effacer l'erreur**. Ces mêmes boutons se trouvent aussi sur la caméra en pop-up de la page Aperçu, qui n'est plus seulement en lecture.

**La télécommande efface une erreur pour vous.** Une tondeuse arrêtée sur une erreur ne bougera pas lorsque vous poussez le joystick tant que l'erreur n'est pas effacée. À partir de la **v1.53.0**, ouvrir la caméra pour piloter la tondeuse à la main efface automatiquement une erreur qui l'avait arrêtée, de sorte qu'elle bouge dès que vous la dirigez — un message vous indique que cela a eu lieu.

À partir de la **v1.50.2**, le curseur de hauteur de coupe **suit l'état de la tondeuse** — il montre la hauteur de tonte, de passage ou
de station que la tondeuse utilise réellement, et elle est appliquée sur la tondeuse au démarrage de la caméra de la télécommande. Un
interrupteur facultatif **Mémoriser mes réglages de Télécommande** utilise à la place la hauteur que vous avez appliquée ici en dernier. Le
plateau n'est jamais déplacé pendant qu'une tonte est activement en cours.

**Désactivé** arrête les lames et sort de la télécommande — la caméra continue de diffuser et le
joystick reste actif, donc le bouger vous y remet directement.

### Dégager les commandes de la vue *(v1.49)*

Après quelques secondes sans toucher l'écran, les interrupteurs de carte et la barre Pilotage/Plateau **s'estompent**, pour que vous ne voyiez
rien d'autre que la caméra. **Utiliser le joystick les efface immédiatement** — c'est le moment où vous avez le plus besoin de
voir où vous allez. Une touche sur l'image les fait revenir aussitôt, et **Garder les commandes visibles**
(avec les interrupteurs de carte) désactive l'estompage pour de bon.

Les **boutons des lames, Quitter et la ligne d'état en direct ne s'estompent jamais.** Une commande d'arrêt sur une machine aux
lames en rotation reste là où vous pouvez l'atteindre.

Quand la vidéo ne remplit pas l'écran, les interrupteurs de carte se placent dans la bande noire à côté plutôt que
sur l'herbe, et la barre Pilotage/Plateau se place tout en bas, là où le plateau de la tondeuse
bloque déjà la vue.

**Vitesse de pilotage max.** se trouve avec les autres réglages de la tondeuse, et c'est la vitesse à laquelle la tondeuse roule quand
vous poussez le joystick. Ce n'est pas la vitesse de tonte — celle-ci se règle par zone dans
**[Réglages de coupe](Cutting-Settings-Explained-fr)**.

## Connectivité ✅

Aussi dans l'application officielle, ce sont donc de vrais réglages de la tondeuse :

- **Liaison de secours 4G / cellulaire** — active ou désactive la liaison cellulaire de la tondeuse.
- **Éclairage** — le bouton rond 💡 sur la caméra allume ou éteint les feux. Il affiche ce que la
  **tondeuse elle-même** signale : votre appui est maintenu jusqu'à ce que le rapport suivant de la tondeuse le
  confirme, et si la tondeuse perd la commande, le Toolkit la renvoie, jusqu'à trois fois, avant d'afficher l'état
  de la tondeuse et de le signaler dans le journal des événements. Des appuis rapides se terminent là où votre dernier appui
  l'a laissé, et le bouton pulse pendant qu'une commande est en route. Un bouton en pointillés signifie que la tondeuse n'a pas
  encore signalé son éclairage et qu'on le lui demande. **Pendant que la tondeuse charge sur la station, elle garde son propre éclairage éteint** ;
  un appui répond alors « Les feux restent éteints pendant la charge » au lieu d'envoyer la commande ; En attente, en
  tonte et en télécommande, l'éclairage fonctionne. La tondeuse s'éclaire d'elle-même à chaque retour vers la
  station ; le Toolkit ne l'éteint jamais — la tondeuse en a besoin pour voir la station. *(v2.6-beta)*

Le même bouton se trouve à côté de l'état de la tondeuse dans l'**[Aperçu](Overview-Tab-fr)**. Pour des feux
programmés, voir **Rouler de nuit avec les feux** dans les **[Réglages](Settings-Tab-fr)** — cette programmation est
stockée sur la tondeuse elle-même.
