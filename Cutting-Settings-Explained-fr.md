🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · **🇫🇷 Français** · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt)

# Les réglages de coupe expliqués

Ouvrez **Réglages de tonte** depuis la carte de l'**[onglet Aperçu](Overview-Tab-fr)**. Tout se règle
par curseurs (pratique sur un téléphone), avec un **aperçu en direct de l'angle de coupe** qui dessine les bandes
de tonte sur vos zones pendant que vous faites glisser.

Un seul bouton **Enregistrer tous les réglages** enregistre tout le panneau, et vos choix sont **mémorisés** —
ils ne reviennent pas aux anciennes valeurs, et ils survivent à un nouveau navigateur.

> **Rien ici ne modifie une tonte déjà en cours.** *(v1.47.1)* La tondeuse mémorise ces
> réglages et les utilise à partir de la **prochaine** tonte — c'est ainsi que la machine fonctionne, ce n'est pas une
> limitation du Toolkit. Pour essayer un autre réglage sur l'herbe que vous coupez en ce moment : arrêtez la tonte, enregistrez, et
> relancez-la. Les versions précédentes avaient un bouton **Appliquer à la tondeuse** qui laissait croire le contraire ; il a
> été supprimé, tout comme la séparation entre réglages « en direct » et réglages « de carte ».

---

## 🔑 La règle unique qui décide où va un réglage

> **Rien de sélectionné → les réglages sont GLOBAUX, pour toutes les zones.**
> **Des zones sélectionnées sur la carte → seules les valeurs qui DIFFÈRENT du global deviennent les réglages
> personnalisés de ces zones.** Tout le reste continue de suivre le global.

C'est la même règle que celle de l'application officielle. Elle couvre la hauteur, la vitesse, l'angle, le motif, la tonte croisée,
l'espacement, le périmètre et les réglages d'obstacles.

**Enregistrer des réglages globaux alors que certaines zones sont personnalisées vous demande quoi faire** *(v1.51.7)* :
**Conserver les réglages** — chaque zone ne garde que les valeurs qu'elle a personnalisées ; tout autre réglage de chaque
zone suit le nouveau global. **Écraser les zones** — les réglages personnalisés des zones sont supprimés sur la
tondeuse pour que toutes les zones utilisent le global, et une boîte de résultat montre ce que la tondeuse a réellement conservé.

**Le Toolkit et l'application officielle partagent un seul jeu de réglages.** Les deux lisent et écrivent la même
configuration globale et les mêmes configurations par zone sur la tondeuse, et le dernier enregistrement l'emporte, zone par zone. Un global enregistré
dans le Toolkit apparaît dans l'application ; un global modifié dans l'application est récupéré par le Toolkit la prochaine
fois que la tondeuse envoie sa carte.

Des zones aux réglages différents **se tondent ensemble en une seule tonte** — chaque zone porte ses propres réglages
sur la tondeuse, il n'est donc pas nécessaire de découper la tonte.

Les réglages par zone sont ✅ **stockés sur la tondeuse** : espacement des passes, motif, angle de croisement, ordre
de tonte, tours de bordure et sens, tours des zones interdites, détection d'obstacles, suivi de bordure, décharge
en sortie, hauteur de coupe, vitesse de tonte et vitesse des lames s'enregistrent tous dans la zone que vous avez sélectionnée. Les zones que vous
n'avez pas personnalisées suivent vos réglages globaux et changent avec eux. **Analyse de la configuration de carte**
(Réglages → Avancé) liste, pour chaque zone, ce qu'elle stocke en propre et ce avec quoi elle va tondre.

---

## Les réglages de coupe ✅

Ce sont de vrais réglages de la tondeuse, l'application Lymow officielle les voit donc aussi. Tous sont utilisés à partir de
votre prochaine tonte.

| Réglage | Remarques |
|---|---|
| **Hauteur de coupe** | La hauteur du plateau de coupe. |
| **Vitesse de tonte** | La vitesse à laquelle elle roule pendant la coupe. |
| **Espacement des passes** | **25 / 30 / 35 cm** — les valeurs que la tondeuse accepte. |
| **Vitesse des lames** | **Éco · Standard · Puissance · Turbo**, affichés sous forme de quatre boutons avec votre réglage en surbrillance *(v1.47.1)* — voir ci-dessous. |

**Déplacement dans les passages** se trouve en bas du panneau, sous son propre titre : **hauteur du plateau dans les passages**,
**détection d'obstacles dans les passages** (par défaut **Intelligente**) et **relever les roues omnidirectionnelles**. Ces réglages configurent
les passages eux-mêmes, ils valent donc pour toute la machine — ils s'appliquent que vous ayez ou non des zones
sélectionnées. Ils sont enregistrés par le Toolkit et **réappliqués à chaque démarrage de tonte**, ils ne peuvent donc pas
revenir discrètement aux valeurs par défaut de la tondeuse.

### La vitesse des lames est un niveau, pas un régime en tr/min

La tondeuse accepte **quatre niveaux de lames** — **Éco**, **Standard**, **Puissance** et **Turbo**. Depuis la
v1.47.1, ce sont quatre boutons en travers du panneau, celui sur lequel vous êtes réglé étant en surbrillance, pour que vous puissiez
voir votre vitesse des lames sans rien ouvrir.

Le Toolkit n'affiche que les noms, volontairement. Les versions précédentes proposaient un nombre de tr/min (3000–6000),
que la tondeuse plafonnait à son maximum — autrement dit, la lame tournait **tout le temps en Turbo**
quel que soit votre réglage. C'est corrigé ; si vous aviez défini un régime dans une ancienne version, il est migré vers
le niveau correspondant.

(Le régime **mesuré** auquel la lame tourne réellement est une lecture distincte et réelle — elle se trouve dans les
diagnostics des **[Données avancées](Advanced-Data-Tab-fr)**.)

### Vitesse des lames par zone ✅

Vous pouvez définir un niveau de lames **par zone** ; il est stocké sur la tondeuse avec les autres réglages
de cette zone, prêt pour la prochaine tonte de cette zone.

---

## Les réglages de carte ✅ *(enregistrés dans la carte quand aucune zone n'est sélectionnée)*

Ils sont écrits dans la carte elle-même, avec la même prudence que l'application officielle :

> **La tondeuse doit être en veille**, et **seul ce que vous avez modifié est écrit** (lecture-fusion-écriture) — ainsi
> enregistrer un réglage ne peut pas réinitialiser les autres par accident.

| Réglage | Options |
|---|---|
| **Angle de coupe** | **Optimisé**, ou un angle fixe de 0 à 180° |
| **Angle de croisement** | L'angle de croisement utilisé par le Damier |
| **Couleur de la tonte croisée** | La couleur avec laquelle la carte peint le passage croisé (v1.47) |
| **Transparence de la tonte croisée** | Le degré de transparence de cette couleur, pour comparer les deux passages (v1.47) |
| **Espacement des passes** | **25 / 30 / 35 cm** (les valeurs que la tondeuse accepte) |
| **Ordre de tonte** | **Intérieur d'abord**, **Bordure d'abord** ou **Intérieur seulement** |
| **Tours de bordure** | Le nombre de tours de bordure |
| **Sens du périmètre** | **Horaire**, **Antihoraire** ou **Aléatoire** |
| **Tours de bordure des zones interdites** | Tours autour des zones interdites |
| **Évitement d'obstacles** | Activé/désactivé |
| **Détection d'obstacles en bordure** | Activée/désactivée |
| **Suivi de bordure** | **Précis** ou **Décalage** |
| **Décharge en sortie** | Activée/désactivée |

**Chacun de ces réglages est confirmé sur la tondeuse après écriture** — y compris ceux réglés sur
leur valeur « désactivé » ou zéro. C'est important : ceux-là étaient auparavant abandonnés en silence sur le chemin de la
tondeuse, si bien que choisir « Bordure d'abord » (ou désactiver quelque chose) semblait s'enregistrer mais ne
s'appliquait jamais vraiment. Si une écriture n'est pas confirmée, le Toolkit vous le dit au lieu de prétendre avoir réussi.

---

## 🎨 Motif de tonte ✅

| Motif | Ce qu'il fait |
|---|---|
| **Zigzag** | L'aller-retour classique. |
| **Damier** | Tonte croisée / quadrillée — deux passages qui se croisent, à l'angle de croisement de votre choix. |
| **Zigzag adaptatif** | Un zigzag qui s'adapte à la forme de la zone. |

Le motif en damier est envoyé avec la combinaison exacte de réglages dont la tondeuse a besoin pour effectuer
correctement les deux passages croisés — vérifié sur une vraie machine. Si le Damier ne semblait jamais
fonctionner chez vous auparavant, voilà pourquoi.

### Voir ce que le passage croisé a couvert *(v1.47)*

Une tonte croisée tond la même zone **deux fois, dans deux directions**. Les deux étaient auparavant peintes du même
vert, il n'y avait donc aucun moyen de savoir si le second passage avait manqué une bande.

Le passage croisé est maintenant peint dans **sa propre couleur** — orange par défaut — par-dessus le premier.
Partout où il n'est pas encore passé, la zone apparaît toujours comme tondue en dessous, si bien qu'un oubli saute aux yeux tant qu'il est
encore temps d'y remédier.

La couleur et **son degré de transparence** se trouvent juste à côté de la case **Tonte croisée**, ici et
dans le panneau multi-passes. C'est un seul et même réglage : modifiez-le à un endroit et l'autre suit. Baissez
la transparence pour voir le premier passage à travers le second et les comparer.

Les deux couleurs restent sur la carte après la tonte — après une tonte terminée, une tonte annulée, et un retour
à la station. Démarrer une nouvelle tonte efface la peinture **uniquement pour les zones que cette tonte va réellement couper** ;
tout le reste reste tel que vous l'avez laissé. Le bouton 🗑️ efface toujours tout pour cette tondeuse.

> **Corrigé en v1.47.1 :** en v1.47.0, cette couleur pouvait apparaître sur une tonte qui n'était **pas** une tonte croisée —
> la carte peignait en vert pendant que la tondeuse coupait, puis en recolorait une partie en orange derrière la machine. Elle
> traitait une limite de passe ordinaire (de l'intérieur aux tours de bordure, ou le passage à la zone
> suivante) comme le début d'un passage croisé. La couleur de croisement n'est désormais utilisée que là où la zone est
> réellement réglée en tonte croisée. Si vous avez de l'orange à cause de cela, il s'efface de lui-même à la mise à jour — votre
> couverture n'est pas affectée.

---

## ⧉ Tonte multi-passes (rattrapage) 🧰

Pour l'herbe haute ou envahie — tondez les mêmes zones plusieurs fois en une seule tonte, en abaissant l'herbe
progressivement au lieu de la scalper. Tous les détails sur la page de l'**[onglet Aperçu](Overview-Tab-fr)**.

**Chaque passe porte ses trois propres réglages :**

| Par passe | |
|---|---|
| **Hauteur de coupe** | jusqu'où cette passe descend |
| **Vitesse de tonte** | plus lent coupe mieux dans l'herbe épaisse et ménage le moteur des lames |
| **Vitesse des lames** | Éco / Standard / Puissance / Turbo pour cette passe |
| **Espacement des passes** | l'écart entre les lignes de cette passe (25/30/35 cm) — plus large au début pour dégrossir, plus serré pour la finition |

Ainsi, une tonte en deux passes peut avancer lentement en Turbo à 4 pouces (≈ 10 cm) sur la première passe, puis terminer plus vite et plus silencieusement
à 2 pouces (≈ 5 cm). Vos réglages habituels sont remis en place automatiquement à la fin de la tonte.

**Les zones plus grandes qu'une charge fonctionnent.** Si la batterie s'épuise en pleine passe, la tondeuse rentre à la station,
se recharge et termine cette passe toute seule (son comportement de recharge automatique et reprise) — la tonte reste
en cours et la passe suivante n'est envoyée que lorsque la passe actuelle se termine réellement. L'Aperçu affiche
« Passe 1/2 en attente — recharge » pendant qu'elle attend. Si la recharge automatique et reprise est désactivée sur la tondeuse,
la tonte attend à la station jusqu'à ce que vous repreniez vous-même la passe inachevée.

### Tonte croisée sur une passe

Réglez-la **dans le panneau multi-passes lui-même**, sous Périmètre (bordure) — cochez **Ajouter une passe croisée
(damier)** et choisissez :

- **Dernière passe seulement** — le choix habituel. Les passes normales abaissent l'herbe ; la passe de finition est
  croisée à votre hauteur finale.
- **Première passe seulement**
- **Chaque passe**

L'angle de croisement se règle là aussi. Une passe croisée est automatiquement basculée sur l'angle de coupe
**Optimisé**, parce que le motif en damier l'exige sur cette tondeuse — avec un angle fixe, elle
fait une passe et rentre à la station. Votre motif habituel est restauré à la fin de la tonte.

**Angle de coupe des passes normales** permet aux passes non croisées d'utiliser un angle fixe même pendant une
tonte croisée, et **Couper chaque passe à un angle différent** déploie les passes *à partir de* votre angle (et non
à partir de 0°). Cette case n'est indisponible que lorsqu'il n'y a rien à partir de quoi tourner — un angle Optimisé sans
passe croisée.

## 🔄 Ajuster le décalage de l'angle de coupe — ne jamais tracer deux fois les mêmes bandes 🧰

À côté de **Multi-passes** sur l'onglet Carte se trouve **Ajuster le décalage de l'angle de coupe**. Activez-le et la tondeuse
**décale légèrement son angle de coupe après chaque tonte terminée**, pour ne jamais tondre deux fois de suite dans la même
direction — la finition s'uniformise et les ornières sont moins probables.

Cela fonctionne **par zone, exactement comme tous les autres réglages de coupe** : **sélectionnez des zones** sur la carte pour le régler
uniquement pour ces zones, ou **ne sélectionnez rien** pour définir la **valeur par défaut de toutes les autres zones**. Une zone que vous
avez personnalisée l'emporte toujours sur la valeur par défaut.

- **Tourner chaque tonte de** — de combien de degrés décaler chaque tonte (**1–179°**). L'angle revient à zéro au-delà de 180°.
- Une zone réglée sur **Optimisé** tourne à partir de la direction que la tondeuse aurait choisie, si bien que même les zones
  à angle automatique varient.
- Les zones en **Damier** et en **Zigzag adaptatif** ne sont pas touchées — ces motifs choisissent eux-mêmes leur
  direction.
- **Réinitialiser la rotation** ramène chaque zone concernée à son angle d'origine ; la rotation reprend ensuite à partir de là.

Elle s'exécute **à la place d'**un rattrapage multi-passes, et non en parallèle. La **[programmation](Calendar-and-Scheduling-fr)**
a la même idée pour les tontes récurrentes : **Faire tourner l'angle de coupe à chaque tonte** vous permet désormais de choisir la rotation
par tonte (1–179°) au lieu d'un 30° fixe.

## Recettes pratiques

**« Mon herbe m'a échappé. »**
Multi-passes, 3 passes, hauteurs décroissantes (p. ex. haute → moyenne → votre hauteur habituelle), cochez
*Couper chaque passe à un angle différent*, Périmètre = *Dernière passe seulement*.

**« Je veux des bandes qui ne marquent pas la pelouse. »**
Activez **Ajuster le décalage de l'angle de coupe** sur l'onglet Carte et choisissez de combien de degrés décaler chaque tonte ; ou pour les
tontes programmées, utilisez dans la **[programmation](Calendar-and-Scheduling-fr)** l'option **Faire tourner l'angle de coupe à chaque tonte**
avec la rotation de votre choix.

**« Une zone est rustique et l'autre est une vitrine. »**
Sélectionnez la zone rustique → réglez une hauteur de coupe plus élevée, lames en Puissance, espacement plus large → Enregistrer. Ne sélectionnez
rien → définissez vos réglages habituels comme valeur globale par défaut → Enregistrer (choisissez **Conserver les réglages** quand
on vous le demande). Les deux zones se tondent en une seule tonte, chacune avec ses propres réglages.

**« Elle scalpe près de la bordure. »**
Essayez **Suivi de bordure : Décalage** et moins de tours de bordure, et vérifiez la hauteur de coupe dans cette zone
en particulier.

**« L'aspect damier n'apparaît pas. »**
Motif = **Damier**, et définissez un **angle de croisement** nettement différent de l'angle de coupe
principal (un écart de 45 à 90° rend le mieux).


## Un motif que vous n'avez jamais sélectionné apparaît dans les aperçus ?

La tondeuse conserve ses réglages jusqu'à ce que quelque chose les réécrive — une tonte croisée configurée il y a
longtemps (dans le Toolkit ou l'application officielle) peut donc toujours être STOCKÉE sur la tondeuse même si rien
dans le Toolkit ne la sélectionne. Depuis la v1.51.1, les aperçus et la case du motif montrent honnêtement cet état
stocké. Pour l'effacer : désélectionnez toutes les zones, ouvrez Paramètres de coupe, choisissez **Zigzag**,
**Enregistrer** — la tondeuse est réécrite et chaque aperçu redevient propre, définitivement.
