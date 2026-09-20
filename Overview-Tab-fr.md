🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · **🇫🇷 Français** · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt)

# 📊 Onglet Aperçu

Votre écran principal : l'état en direct, la carte et les commandes qui font réellement bouger la tondeuse.

> **Deux étiquettes utilisées dans tout ce wiki**
> ✅ **Aussi dans l'application officielle** — cela modifie un vrai réglage de la tondeuse ou de votre compte, donc
> l'application Lymow officielle le voit aussi.
> 🧰 **Toolkit uniquement** — l'application officielle ne sait pas le faire. Cela agit quand même sur votre vraie tondeuse, mais
> seulement tant que le Toolkit est en marche.

## Barre d'état 🧰

Une barre compacte tout en haut, qui se superpose aussi à la caméra en plein écran et à la carte :

- **Épingle de précision RTK** — vert = Fixe (précision centimétrique), orange = Flottante (approximative), rouge = aucune position — avec la valeur en direct, p. ex. ±0,02 m. La couleur est le verdict du Toolkit à partir de deux lectures, l'indicateur de positionnement de la tondeuse et l'état récent du récepteur RTK lui-même ; quand ils divergent, le survol de l'épingle dit lequel a tranché.
- Jauge de **batterie** et pourcentage.
- Mot d'**état** — En tonte, En pause, Retour à la station, En charge, Erreur, etc.
- Icônes **Wi-Fi** et **4G** — la liaison que la tondeuse utilise réellement.

Les cartes d'état sous la carte affichent les mêmes informations en entier. La carte **État** porte le
bouton rond d'éclairage 💡, le même que sur la caméra (allumé = feux allumés, sombre = éteints, en pointillés = la tondeuse
n'a pas encore signalé son éclairage) ; appuyez dessus pour allumer ou éteindre, et consultez l'**[onglet Télécommande](Remote-Tab-fr)**
pour voir comment le Toolkit le confirme avec la tondeuse. **WiFi / 4G** est une seule carte : la ligne WiFi d'abord,
la ligne 4G en dessous.
- **% de progression** de la tonte en cours.
- **📡 débit de liaison** — les bits par seconde en direct sur la liaison radio RTK.

Si la connexion au cloud Lymow va mal, l'en-tête le dit honnêtement —
« reconnexion… », ou « une autre application utilise ce compte » quand quelque chose d'autre a pris
l'unique connexion autorisée pour votre compte (voir **[Dépannage](Troubleshooting-fr)**).

## La carte 🧰

Vos vraies zones RTK, dessinées sur une imagerie satellite ou un plan.

- **Satellite** et **Plan** s'activent indépendamment. Désactivez **les deux** pour masquer
  entièrement l'arrière-plan et n'afficher que vos zones — totalement hors ligne, et bien plus léger sur une
  connexion lente. Le même choix s'applique à la mini-carte des vues caméra.
- **🔓 Verrouiller / aligner l'imagerie** — les photos satellite sont généralement décalées d'un ou deux mètres. Déverrouillez,
  **faites glisser la photo** jusqu'à ce qu'elle coïncide avec vos vraies zones, puis verrouillez-la à nouveau. **Vos zones
  ne bougent jamais — seule l'image de fond bouge**. L'alignement est **un réglage unique par lieu** :
  toutes les tondeuses de ce jardin, tous les navigateurs, les mini-cartes des caméras et le lien téléphone utilisent le même
  (une tondeuse sans lieu attribué partage un alignement pour tout le compte).
- La tondeuse, la station et la base RTK sont dessinées à leur **taille réelle** (la tondeuse fait 56 cm
  de large) et restent à la bonne échelle quand vous zoomez. La tondeuse glisse en douceur entre deux mises à jour GPS
  au lieu de sauter.
- **📷 Icône caméra** (en haut à droite) ouvre la vue en direct sans quitter la carte. La caméra n'est plus seulement en lecture : **Reprendre / Pause**, **Station** (qui devient **⚠ Effacer l'erreur** en cas d'erreur) et **Annuler la tâche** se trouvent directement sur l'image, pour que vous puissiez agir sur ce que vous voyez — effacer une erreur, renvoyer à la station, annuler — sans fermer la caméra. Une bannière vous indique si la tondeuse s'est arrêtée sur une erreur. Un commutateur **Garder la caméra allumée** (dans la fenêtre pop-up et son plein écran) maintient la vue en direct active lorsque vous cliquez dans une autre fenêtre ou la réduisez, au lieu de s'arrêter pour économiser des données — il n'affecte que cette caméra, jamais la télécommande, et en 4G il continue d'utiliser les données cellulaires pendant que la fenêtre est masquée.
- **🎯 Centrer sur la tondeuse** (juste sous l'icône caméra) amène la carte sur la tondeuse et zoome
  dessus — pour quand vous vous êtes éloigné en regardant toute la propriété, ou que vous êtes zoomé dans une zone
  et ne retrouvez plus la machine. En mode flotte, avec plusieurs tondeuses sur la même carte, il ouvre un sélecteur pour que vous choisissiez la tondeuse à centrer ; une tondeuse qui n'a pas encore transmis de position en direct est affichée mais grisée. Cela ne déplace que la carte : la tondeuse n'est pas touchée, et vos calques et
  l'alignement de l'imagerie restent tels quels. Le zoom se fait **vers l'avant** uniquement, donc appuyer dessus alors que vous êtes déjà
  proche recentre sans vous ramener en arrière, et la carte ne continue pas à suivre ensuite.

### Calques de la carte

### Le sélecteur de tondeuse

La liste déroulante en haut choisit la tondeuse que le Toolkit pilote — tous les onglets la suivent. Le
mot après le nom est l'accessibilité de cette tondeuse. Depuis la **v1.48.2**, il est revérifié au fil de votre utilisation du
Toolkit, et tant que vous êtes connecté il provient des données qui arrivent réellement de cette tondeuse ; avant
cela, il était lu une seule fois au démarrage et plus jamais, si bien qu'une tondeuse endormie à cet instant pouvait
afficher **(hors ligne)** pendant toute la durée d'exécution du Toolkit, avec ses données en direct à l'écran. Si l'état
ne peut pas être confirmé, le nom est affiché seul plutôt qu'un mot que l'on ne peut pas garantir.

Une rangée d'interrupteurs contrôle ce qui est peint par-dessus. Chacun se souvient si vous l'avez laissé activé.

| Calque | Ce qu'il montre |
|---|---|
| **Tondue** | La surface réellement coupée, telle que la tondeuse elle-même la signale — zones oubliées comprises |
| **🛰 Carte de chaleur de précision** | La qualité de la position GPS/RTK sur l'ensemble de votre propriété |
| **📡 Carte de chaleur de liaison** | La santé de la liaison radio base RTK ↔ tondeuse à chaque endroit |
| **🌱 Fraîcheur** | Chaque zone colorée selon le temps écoulé depuis sa dernière tonte complète |
| **📍 Marquage sur erreur** | Dépose un repère à l'endroit où une tondeuse a rencontré un code de défaut que vous avez choisi — sur l'ensemble de la flotte |

**Carte de chaleur de précision** et **Carte de chaleur de liaison** ont leur propre page :
**[Cartes de chaleur RTK et de liaison](RTK-and-Link-Heat-Maps-fr)**. **Fraîcheur** est traitée dans
**[Calendrier et programmation](Calendar-and-Scheduling-fr)**.

### Le calque Tondue en détail

C'est celui qui vous montre **les bandes oubliées et les chevauchements**.

- Il peint **le terrain que la tondeuse déclare avoir coupé** — pas une estimation, ni une mince trace de
  points échantillonnés. Il utilise le propre compte rendu de la tondeuse sur la surface tondue, la même chose que dessine l'application
  Lymow, et cela inclut les **parcelles non tondues laissées à l'intérieur d'une zone**, qui restent visibles
  pour que vous voyiez exactement ce qui a été oublié.
- Il **se met à jour pendant que la tonte est encore en cours**, vous pouvez donc regarder la pelouse se remplir au lieu
  d'attendre la fin de la tonte.
- Uniquement là où la tondeuse tond réellement (à l'intérieur de vos zones), en **bleu** quand elle traverse un
  passage, et **jamais** dans les zones interdites ni en terrain ouvert.
- **La peinture ne montre que ce que votre tondeuse a déclaré avoir coupé.** Jusqu'à la v1.48.1, une zone était remplie
  entièrement dès que la tondeuse annonçait l'avoir terminée — ce qui couvrait du terrain que la tondeuse n'avait jamais atteint :
  autour des obstacles, les bandes qu'elle avait sautées, les coins où elle ne pouvait pas entrer. Depuis la **v1.48.2**, ce
  remplissage de zone entière a disparu, si bien qu'une zone terminée peut montrer de vrais trous. C'est voulu : un trou sur la
  carte est un trou sur la pelouse. Cela vaut aussi bien pour les tontes ordinaires que pour les tontes croisées.
- Il montre la **session de tonte en cours**, et survit aux pauses et aux recharges en cours de tonte.
- **Depuis la v1.47, une nouvelle tonte n'efface la peinture que pour les zones qu'elle va réellement couper** —
  qu'elle vienne du Toolkit, de l'application officielle ou d'une programmation. Tondez le devant et le
  derrière reste exactement comme vous l'aviez laissé. Avant la v1.47, toute tonte effaçait la carte entière de cette tondeuse.
- **Le second passage d'une tonte croisée est peint dans sa propre couleur** (orange par défaut), par-dessus le
  premier, de sorte qu'une bande qu'il n'a pas encore atteinte apparaît toujours tondue en dessous et se distingue.
  La couleur et sa transparence se règlent à côté de la case **Tonte croisée** — voir
  [Réglages de coupe](Cutting-Settings-Explained-fr). Les deux couleurs restent sur la carte après la tonte,
  y compris après une annulation et un retour à la station.
- La **pastille de couleur** à côté de l'interrupteur est le carré en direct qui montre la couleur de peinture choisie ;
  cliquez dessus pour la changer. Votre choix est conservé d'un navigateur à l'autre.
- Le **bouton 🗑️** efface la peinture à la main. Cet effacement est **définitif** — elle ne
  réapparaîtra pas plus tard, et cela survit aux redémarrages — jusqu'à votre prochaine tonte.
- Désactiver l'interrupteur **ne fait que masquer** la peinture. L'enregistrement continue en arrière-plan.
- Conservé **par tondeuse**, et survit aux déplacements, aux zooms, aux reconnexions, aux redémarrages de l'application et aux changements
  de tondeuse.

**Tontes lancées depuis l'application Lymow officielle.** Quand une tonte est lancée depuis l'application officielle — ou par une
programmation définie dedans — la tondeuse n'indique jamais au Toolkit quelles zones cette tonte va couvrir ; elle ne
signale les zones qu'à mesure qu'elle les termine. Les tontes lancées depuis le Toolkit ne sont pas concernées. Concrètement : si une
tonte lancée depuis l'application est annulée en cours de route, le Toolkit ne peut pas savoir à quelle zone appartient cette peinture partielle,
elle est donc effacée au démarrage de la tonte suivante plutôt que conservée. Les zones terminées sont enregistrées
correctement dans les deux cas.

### Le Marquage sur erreur en détail 🧰

Le bouton **📍 Marquage sur erreur** dépose un **repère coloré et cliquable sur la carte, à l'endroit exact où une tondeuse a rencontré un défaut** — vous pouvez ainsi vous rendre directement à l'endroit problématique de votre pelouse au lieu de deviner où une erreur s'est produite.

- Ouvrez son **⚙️** et choisissez les **codes d'erreur ou d'avertissement** qui vous intéressent (par exemple *E44 — Pare-chocs coincé*). La liste correspond au même catalogue de défauts que la tondeuse signale, elle ne dévie donc jamais. Appuyez sur **＋** pour ajouter un code, sur **✕** pour en retirer un, puis sur **Enregistrer**.
- Les codes et la couleur du repère sont **globaux — ils s'appliquent à chaque tondeuse**. C'est le Mode flotte : les défauts de chaque tondeuse apparaissent **en direct** sur la carte partagée unique, et chaque repère est **étiqueté avec la tondeuse** qui l'a déclenché (survolez un repère ou touchez-le pour voir laquelle) afin que des repères superposés ne soient jamais ambigus.
- Seuls les défauts survenus **après l'activation du calque** sont marqués — il n'y a pas de report rétroactif des défauts plus anciens. Le désactiver puis le réactiver remet le compteur à zéro.
- Si une tondeuse n'a **pas de position satellite active** au moment où le défaut survient — en veille, à la station ou juste au moment où elle s'est arrêtée —, le repère utilise la **dernière position connue** de cette tondeuse et est signalé comme **approximatif** (un contour en pointillés et un `~` sur l'étiquette). Il n'invente jamais de position.
- Chaque défaut marqué est aussi consigné dans le **Journal des événements** avec sa latitude et sa longitude, de sorte que les repères **réapparaissent après un rechargement**.
- Une seule **couleur de repère** pour tous les défauts, réglée dans le ⚙️ comme les autres couleurs de la carte, et enregistrée d'un navigateur à l'autre. Touchez un repère pour connaître la tondeuse, le code, l'heure et la position exacte.

### La carte se souvient d'où vous l'avez laissée *(v1.47)*

Votre position et votre zoom sont conservés **par tondeuse**, donc ouvrir le Toolkit vous remet là où vous étiez
au lieu de revenir à la vue du jardin entier. Le **bouton 🔄️**, juste sous le bouton
plein écran, remet la vue sur le jardin entier.

### Aperçu de l'angle de coupe ✔️

Quand vous sélectionnez plusieurs zones à la fois, les aperçus de l'angle de coupe et de la tonte croisée dessinent **l'angle
propre à chaque zone** au lieu d'imposer un seul angle commun à toutes — un aperçu en damier
multi-zones est donc réellement exact.

### Sélectionner les zones à tondre ✅

Touchez les zones sur la carte pour les sélectionner.

- **Aucune limite artificielle.** Le Toolkit vous laisse sélectionner et tondre **n'importe quelle** zone — y compris des zones
  réparties sur plusieurs cartes, et des zones que vous venez de fusionner dans l'application officielle et qui n'ont pas encore
  de nom. Il ne grise ni ne bloque aucune zone comme « inaccessible ». Une zone est tondable dès que
  la **tondeuse** l'a activée, et c'est exactement la règle qu'applique l'application officielle. Si la tondeuse
  ne peut vraiment pas atteindre un endroit, c'est *elle* qui signale « Zone inaccessible » — cette décision appartient au
  firmware Lymow, pas au Toolkit.
- **Renommer une zone — sans Bluetooth.** Sélectionnez une zone et appuyez sur **Renommer…**. Le nouveau nom
  part vers la tondeuse via le cloud (le même canal que l'application officielle), et le Toolkit
  **relit la carte** pour confirmer qu'il a bien été appliqué avant d'annoncer que c'est fait. Pratique pour nommer une zone fraîchement
  fusionnée. Le nouveau nom apparaît aussi dans l'application officielle.

Plus d'informations : **[Cartes, zones et sauvegardes](Maps-Zones-and-Backups-fr)**.

## Barre de commande flottante 🧰 — elle fait bouger la vraie tondeuse

Trois gros boutons épinglés en bas de l'écran, qui restent en place quand vous faites défiler :

- **Tondre / Pause / Reprendre** — un seul bouton qui suit l'état de la tondeuse. Si une tonte s'est **interrompue
  en cours de route** — elle est repartie se recharger, ou son propre retour sur erreur l'a ramenée à la station — il affiche
  **Reprendre**, et non Démarrer la tonte, parce que la tâche n'est pas terminée. (Démarrer la tonte à ce moment-là lancerait une
  tonte toute neuve et abandonnerait le reste de la coupe.) Tant que la tondeuse **roule vers la station**,
  le seul choix est **Pause**.
- **🏠 Station** — la renvoie à la station, en proposant *recharger et reprendre* ou *rentrer et annuler*. Il
  devient automatiquement **⚠ Effacer l'erreur** quand la tondeuse a une erreur, pour que vous puissiez l'effacer
  depuis le même endroit.
- **Annuler la tâche** — arrête la tonte là où elle est, sans retour à la station. Il reste disponible pour une
  tonte inachevée posée sur la station, pour que vous puissiez l'abandonner au lieu de la reprendre.

Une tonte inachevée apparaît aussi comme **Tonte en attente** avec sa progression, au lieu du résultat de la tonte
précédente.

**Les alertes de cette page ne concernent que les erreurs** — les erreurs et avertissements de la tondeuse, et les
tentatives du Toolkit pour les effacer et reprendre. Les événements de routine (tonte démarrée, à la station, réglages écrits) vont
dans le **[Journal des événements](Advanced-Data-Tab-fr)** sans vous interrompre.

Chaque action importante (Démarrer, Annuler, Station) demande d'abord une confirmation rapide, et
les confirmations apparaissent au **centre de l'écran** pour ne jamais se cacher derrière quoi que ce soit.

## Réglages de tonte ✂️

Le bouton **Réglages de tonte** sur la carte ouvre tout ce qui concerne la *façon* dont elle coupe — hauteur,
vitesse, espacement, vitesse des lames, motif, angle, ordre de tonte, tours de bordure, comportement face aux obstacles —
avec un aperçu en direct des bandes de tonte pendant que vous déplacez les curseurs. Un seul bouton **Enregistrer tous les réglages**
conserve le tout, et la tondeuse les utilise dès votre prochaine tonte.

Une seule règle décide si un réglage s'enregistre pour des zones précises ou pour tout, et
elle mérite d'être comprise avant de modifier quoi que ce soit :

👉 **[Réglages de coupe expliqués](Cutting-Settings-Explained-fr)**

## Tonte multi-passes (rattrapage) ⧉ 🧰

Pour une herbe haute ou envahissante : tondez les zones sélectionnées **plusieurs fois en une seule session**, chaque passe à
sa **propre hauteur de coupe**, afin de rabattre l'herbe progressivement au lieu de la scalper.

- Activez **⧉ Multi-passes (rattrapage)** sous les commandes de la carte.
- Déplacez **Nombre de passes** (1–9) — autant de barres de hauteur de coupe apparaissent, une par passe.
- Cochez éventuellement **Couper chaque passe à un angle différent** pour une finition croisée plus nette.
- **Périmètre (bordure)** contrôle le moment où la bordure est tondue : **Chaque passe** (par défaut),
  **Première passe seulement** ou **Dernière passe seulement**.
- Chaque passe peut aussi avoir son propre **espacement des passes**, sa **vitesse de tonte**, sa **vitesse des lames** et
  son **motif** — pas seulement la hauteur. Chaque passe est configurée sur la tondeuse et confirmée avant qu'elle ne commence à
  couper, et si une passe ne peut pas être configurée, la session **s'arrête et vous dit quel réglage a échoué**
  au lieu de tondre avec les réglages de la passe précédente.
- Appuyez sur **Démarrer la tonte**. Cela s'exécute **sur votre ordinateur** — vous pouvez fermer la page. La carte de
  progression affiche **Passe X/N** et le pourcentage global.
- **Elle ne rentre pas à la station entre les passes.** La tondeuse revient normalement à la station dès qu'une tonte
  se termine ; entre deux passes, ce trajet ne coupe rien, le Toolkit enchaîne donc la passe suivante là où
  la tondeuse se trouve. Si la batterie est vraiment faible, elle est autorisée à aller se recharger comme d'habitude.
- Votre hauteur de coupe et votre angle enregistrés sont **remis en place automatiquement** quand la session se termine ou est
  annulée.

## Utiliser plusieurs cartes 🧩 🧰

Superposez les zones d'une autre carte enregistrée sur la carte actuelle, touchez les zones des **deux** cartes dans
l'ordre voulu, et tondez-les toutes en une seule session. Les deux cartes doivent utiliser la même station et la même base RTK pour
se superposer correctement. L'application officielle ne peut pas du tout tondre sur plusieurs cartes.
Voir **[Cartes, zones et sauvegardes](Maps-Zones-and-Backups-fr)**.

## Sécurité multi-tondeuses 🔒 🧰

Si vous avez plusieurs tondeuses, la carte de chacune est conservée séparément. Changer de tondeuse affiche
**« Chargement de la carte actuelle de cette tondeuse… »** jusqu'à ce que la carte en direct de cette tondeuse soit arrivée, de sorte qu'une
commande ne peut jamais être envoyée sur la carte d'une autre tondeuse — ce qui pourrait faire perdre sa
position à un robot.

## Fin de tonte, historique et notifications 🧰

- **Fin de tonte exacte.** Quand une tonte se termine, le Toolkit lit le **propre rapport de fin de tâche**
  de la tondeuse — vous obtenez donc le pourcentage exact et le fait qu'elle soit **Terminée** ou
  **Annulée**, pas une estimation. Chaque tonte terminée (pourcentage, surface, durée) est enregistrée dans
  votre historique.
- **Notifications** à l'instant où la tondeuse commence à tondre, se met en pause, reprend, repart vers la
  station ou commence à charger — plus les alertes propres à la tondeuse, comme pluie détectée → retour à la
  station, problème de charge et nouveau firmware disponible.

## Diagnostics en direct 🧰

Sous la carte : **l'état des moteurs et des lames** (surchauffe, blocage/résistance, surintensité, tondeuse bloquée,
soulèvement/inclinaison) en langage clair, plus les relevés **RTK/GPS** et **réseau/cellulaire**. L'ensemble complet
se trouve dans **[Données avancées](Advanced-Data-Tab-fr)**.
