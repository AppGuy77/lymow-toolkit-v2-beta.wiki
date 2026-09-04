🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · **🇫🇷 Français** · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt)

# Cartes de chaleur RTK et de liaison

Deux calques de chaleur indépendants sur la carte, chacun avec ses propres réglages ⚙️. Affichez l'un, les deux, ou
aucun. Ils sont 🧰 réservés au Toolkit, ils se construisent à partir de **chaque tonte que vous faites**, et ils n'ajoutent **aucune
consommation cloud supplémentaire** — les données circulent déjà.

Ils répondent à deux questions différentes, et savoir laquelle est laquelle évite bien des devinettes.

## D'abord, les deux choses qui peuvent mal tourner

Votre tondeuse se positionne avec le **GPS RTK** : elle reçoit les signaux satellites *et* un flux de
corrections depuis votre **station de base RTK**, envoyé par une **liaison radio LoRa**. Les deux doivent fonctionner.

| Calque | Question à laquelle il répond | Cause typique d'une mauvaise zone |
|---|---|---|
| 🛰 **Chaleur de précision** | *La tondeuse voit-elle assez bien le ciel ici ?* | Arbres, bâtiments, clôtures, signal qui rebondit sur les murs |
| 📡 **Chaleur de liaison** | *La tondeuse entend-elle encore la station de base ici ?* | Distance, terrain, un mur ou une pente entre la base et la tondeuse |

**Une tondeuse qui sort des limites a généralement un problème de liaison, pas un problème de précision.** Quand
la liaison radio est coupée, les corrections n'arrivent plus et la position dérive.

## 🛰 Chaleur de précision

Une grille colorée montrant la qualité de la **position satellite (RTK)** sur l'ensemble de votre propriété —
nette / dégradée / faible.

Utilisez-la pour :

- **Placer votre station de base RTK.** Déplacez-la, tondez, comparez. C'est le moyen le plus rapide de trouver un emplacement
  réellement meilleur plutôt que de deviner.
- **Trouver les coins à problème** — ce massif sous les arbres où elle devient toujours nerveuse.
- **Décider où assouplir ou resserrer les limites** (ci-dessous).

## 📡 Chaleur de liaison

L'état de santé de la **liaison radio base ↔ tondeuse** à chaque endroit. C'est celle qui repère les
**zones sans communication** et les vraies **limites de portée et de terrain** de votre installation.

Si un coin éloigné est systématiquement rouge ici, aucun réglage GPS n'y changera rien — la tondeuse n'entend pas
sa base à cet endroit. Placez la base plus haut ou plus au centre, ou acceptez que ce coin demande une autre
approche.

## Comment les lire

- Les deux donnent **plus de poids aux passages récents**, de sorte qu'une zone morte **persistante** ressort clairement
  tandis qu'un incident isolé s'estompe. C'est voulu — cela évite qu'un mauvais après-midi ne tache
  définitivement la carte.
- **Survolez n'importe quel endroit** pour lire les chiffres exacts de ce point.
- **Choisissez vos propres couleurs** pour chaque bande dans une palette — pas de codes hexadécimaux à saisir.
- Elles ne colorent que **là où la tondeuse a réellement roulé**. Les zones vides signifient « pas encore de données », pas
  « bonnes données ».

## 📡 Journal des coupures automatique 🧰

Si votre tondeuse **perd la liaison RTK au hasard et passe hors ligne** — puis revient quelques minutes plus tard,
parfois après être sortie des limites — cette fonction le capture pour vous.

Le Toolkit enregistre **chaque coupure et chaque rétablissement de lui-même**, avec :

- un **horodatage**
- l'**endroit** où c'est arrivé
- les **valeurs de liaison** du moment

Ainsi, une coupure rare et aléatoire est capturée **sans que vous ayez à rester devant un écran de diagnostic
à l'attendre**. Consultez-le dans **Chaleur de liaison ⚙️**.

C'est de loin l'élément le plus utile à joindre quand vous signalez un problème du type « ma tondeuse passe sans cesse
hors ligne ».

## 🛰 Limites de précision RTK par zone 🧰

Vous pouvez définir **à quel point la position GPS doit être précise avant que le Toolkit ne mette la tondeuse en pause** — et le définir
**séparément pour chaque zone ou passage**.

Pourquoi c'est important : un seul seuil global impose un choix impossible si votre propriété est mixte.
Assez strict pour la bande le long de la route, la tondeuse s'arrête sans arrêt en plein champ ;
assez souple pour le champ, il n'y a plus de vraie protection là où elle compte.

Donc :

- **Plus souple** dans les grands espaces dégagés où un instant de dérive est sans conséquence.
- **Plus strict** près d'une route, d'un dénivelé, d'un bassin ou d'un massif de fleurs.
- Là où des zones se **chevauchent**, la limite **la plus stricte** s'applique.
- Il existe un **rayon autour de la station où la vérification est ignorée**, car la position est normalement
  mauvaise juste à la station — sans cette zone de tolérance, la protection empêcherait la tondeuse d'en
  partir un jour.

**Pour en définir une :** sélectionnez **d'abord** les zones ou passages sur la carte, puis ouvrez le ⚙️, réglez la
valeur, et appuyez sur **Enregistrer la limite sur la sélection**. Les entrées enregistrées affichent un badge 📍 quand vous les survolez sur
la carte. **Effacer le remplacement sur la sélection** les remet sur la limite globale. Sans rien de sélectionné,
la valeur que vous réglez *est* la limite globale.

### Régler les valeurs

La limite et le rayon de la station utilisent des **boutons ▼ ▲ avec une case où vous pouvez saisir la valeur**, pas un curseur. Maintenez un
bouton pour avancer vite ; le pas devient plus fin à mesure que le nombre diminue, si bien que 0,05 m est aussi facile à
atteindre que 87 m — ce qu'un curseur couvrant toute la plage ne pourrait jamais offrir, surtout avec un pouce.

**Les deux montent jusqu'à 100 m.** Cela paraît absurde pour une pelouse, et pour une pelouse ça l'est. Cela existe pour les stations
dans un garage, une grange, ou cachées derrière la maison, où la tondeuse peut signaler *des dizaines de mètres*
d'incertitude jusqu'à ce qu'elle recule à découvert. Régler une limite aussi haute revient en fait à dire
« ne pas protéger ici » — ce qui est exactement ce qu'il faut à un endroit où la tondeuse navigue de toute façon avec sa caméra.

> **Si vous avez réglé une limite souple quelque part et qu'elle se met encore en pause**, vérifiez que vous êtes en v1.39 ou
> plus récent. Auparavant, une très mauvaise mesure amenait le Toolkit à considérer la majeure partie de votre propriété d'un coup
> puis à appliquer la limite la plus stricte trouvée n'importe où — de sorte que la limite souple réglée pour cet endroit
> précis ne pouvait jamais s'appliquer. La limite de l'endroit où se trouve réellement la tondeuse l'emporte désormais.

## 📡 Pause de liaison (LoRa) par zone 🧰

La même idée, appliquée à la **liaison radio** — et pour la plupart des gens, c'est la plus utile des deux.

Les zones mortes LoRa suivent le **terrain**, pas votre pelouse. Derrière un abri, en bas d'une pente, au-delà d'un mur de
pierre : la liaison y tombe à chaque fois, et dans beaucoup de ces endroits la tondeuse continue à
se repérer parfaitement avec sa caméra. Arrêter la tonte là n'est pas de la sécurité, c'est juste une
interruption. Mais deux zones plus loin, près d'une route, une liaison coupée est vraiment une raison de s'arrêter.

Chaque zone et chaque passage peut donc être réglé sur l'un de ces trois comportements :

| Comportement | Ce qui se passe à cet endroit |
|---|---|
| **Pause normale** (par défaut) | Utilise votre réglage global de protection de liaison |
| **Seulement sur une coupure totale** | Une vraie coupure met toujours en pause ; une liaison simplement *faible* est ignorée **ici** |
| **Ne jamais mettre en pause ici** | La protection de liaison est entièrement désactivée à cet endroit |

- Sélectionnez des zones/passages sur la carte, ouvrez le 📡 **Chaleur de liaison ⚙️**, choisissez le comportement, appuyez
  sur **Enregistrer le comportement sur la sélection**. Les endroits enregistrés affichent un badge 📡 au survol.
- Là où la tondeuse pourrait se trouver dans plusieurs à la fois, le choix **le plus strict** s'applique — une
  exemption ne prend jamais le pas sur un voisin plus strict.
- Un réglage par zone ne peut jamais être que *plus souple* que votre réglage global, jamais plus strict.
- **Ignorer près de la station** fonctionne ici aussi, pour la même raison que la protection de précision : une station dans un
  bâtiment est une zone morte permanente, et y mettre en pause coince la tondeuse à l'endroit même d'où elle
  doit pouvoir sortir.

> **Commencez petit.** Exemptez la zone morte précise que vous avez confirmée sur la carte de chaleur de liaison — pas
> toute une moitié de la propriété. La protection existe parce qu'une tondeuse qui perd les corrections peut dériver hors
> des limites, et chaque exemption est un endroit où cela ne pourra plus être empêché.

Les protections qui agissent sur tout cela — mettre la tonte en pause et la reprendre — sont sur la page
**[Protections de sécurité et récupération automatique](Safety-Guards-and-Auto-Recovery-fr)**.

## Une démarche pratique

1. **Tondez normalement pendant une ou deux semaines.** Laissez les deux cartes de chaleur se remplir.
2. **Regardez d'abord la chaleur de liaison.** Toute zone systématiquement mauvaise est un problème de placement de la base ou de
   terrain — réglez cela avant d'ajuster quoi que ce soit d'autre.
3. **Regardez ensuite la chaleur de précision.** Les zones faibles persistantes sous les arbres ou le long de la maison, c'est
   de la physique ; composez avec.
4. **Définissez des limites de précision par zone** — strictes là où une erreur coûte cher, souples là où ce n'est pas le cas.
5. **Exemptez les zones mortes LoRa confirmées** — celles que la chaleur de liaison montre rouges à chaque fois, où vous
   savez que la tondeuse continue sans problème. Utilisez d'abord *Seulement sur une coupure totale* ; ne passez à *Ne jamais mettre en pause ici*
   que là où même une coupure totale ne pose aucun problème.
6. **Activez les protections** dans la fenêtre ⚙️ de chaque carte de chaleur, pour que la tondeuse se mette vraiment
   en pause au lieu de tondre à l’aveugle. Chaque protection fonctionne seule — rien dans les Réglages n’a besoin
   d’être activé, et la fenêtre montre en direct ce que la protection voit et ferait.
7. **Consultez le journal des coupures** après tout incident du type « elle est encore passée hors ligne ».

## Voir aussi

- Chiffres en direct et enregistreur RTK : **[Données avancées](Advanced-Data-Tab-fr)**
- Ce qui met la tonte en pause et la reprend : **[Protections de sécurité](Safety-Guards-and-Auto-Recovery-fr)**


## 🛰 Zones flottantes et sans position *(v1.46)*

Deux couleurs supplémentaires à côté des trois couleurs de précision, activées ensemble avec **Afficher les zones flottantes / sans
position**. Elles répondent à une autre question que les couleurs de précision : non pas *à quel point la position était précise*, mais
*y avait-il seulement une position utilisable*.

- **Position flottante** — la tondeuse n'a obtenu qu'une position partielle à cet endroit, environ 40 cm au lieu de quelques centimètres.
  En général des arbres, un mur ou un toit qui réduisent sa vue du ciel.
- **Aucun fix** — pas de solution RTK : soit rien du tout des satellites, soit seulement du GPS ordinaire,
  précis à quelques mètres — tout aussi inutilisable pour tondre jusqu’à une limite.

**Les points sans position n'étaient jamais enregistrés avant la v1.46.** Ils n'ont aucune mesure de précision à stocker, la
carte les laissait donc simplement tomber — ce qui signifiait que la chose la plus utile à voir était justement celle qui manquait. Ils
sont désormais enregistrés, et ils n'influencent **pas** les chiffres de précision moyenne et de pire cas affichés dans les
réglages de la carte de chaleur, puisqu'ils n'ont jamais mesuré de précision.

Les deux couleurs se dessinent **par-dessus** les couleurs de précision, si bien qu'une zone sans position n'est jamais cachée dessous.
Elles fonctionnent aussi seules : désactivez la chaleur de précision et laissez celles-ci activées, et seules les zones flottantes
et sans position s'affichent.
