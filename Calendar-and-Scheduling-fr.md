🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · **🇫🇷 Français** · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt)

# 🗓️ Calendrier et programmation

L'onglet que l'application officielle n'a pas : un vrai calendrier de l'historique des tontes, une carte de fraîcheur qui vous dit
ce qui est à faire, et un programmateur avec des règles dont la tondeuse elle-même est incapable.

> ### 🖥️ Les programmations se déclenchent depuis *votre ordinateur*
> Ces règles avancées — enchaînement le même jour, jours pairs/impairs, réglages par tâche, multi-cartes,
> rotation de l'angle — n'existent pas sur la tondeuse, le Toolkit lance donc chaque tonte au bon moment
> depuis la machine sur laquelle il est installé. **La page web n'a pas besoin d'être ouverte**, mais le
> programme, lui, doit tourner. Si le Toolkit est arrêté (ou l'ordinateur en veille) à l'heure
> programmée, cette tonte ne démarrera pas. Sur Windows et Linux, les installateurs le configurent comme un
> service d'arrière-plan permanent ; Docker et Home Assistant s'en chargent en faisant tourner le conteneur.

## Calendrier de l'historique des tontes 🧰

Un calendrier **Jour / Semaine / Mois** de vos **tontes terminées**, tiré du véritable historique des tontes de votre
compte Lymow — les mêmes données que celles de l'application officielle.

Chaque jour indique quelles zones ont été tondues. Appuyez sur l'une d'elles pour voir :

- le **% d'achèvement**, la **surface**, la **durée** et la **batterie consommée**
- une **vignette du trajet exact parcouru par la tondeuse**, avec le véritable **angle de coupe** de chaque zone dessiné
  dessus

**Tout est suivi par zone.** Chaque zone d'une tonte reçoit sa propre couleur de fraîcheur vert/orange/rouge —
le nombre de jours depuis la dernière coupe de *cette* zone, à la date d'aujourd'hui — et la couleur globale de l'élément suit
sa **zone la plus en retard**. Une zone retondue hier peut donc apparaître en vert dans la tonte de la semaine dernière.

Les tontes sont étiquetées **Terminée** ou **Interrompue**, et **seules les tontes réellement terminées comptent**
pour la fraîcheur et l'historique.

## 🌱 Calque de fraîcheur

Sur la carte, l'interrupteur **Fraîcheur** colore chaque zone selon **le temps écoulé depuis sa dernière tonte
complète** :

- 🟢 **vert** — tondue récemment
- 🟠 **orange** — bientôt à faire
- 🔴 **rouge** — en retard, ou jamais tondue

C'est vous qui définissez les seuils en jours. C'est le moyen le plus rapide de voir ce qu'il faut tondre ensuite. Survolez une zone
pour une date 🗓 **« Dernière tonte »**.

Activez **Avancé** pour inclure **toutes les tondeuses de votre compte**, afin qu'une zone partagée compte
quelle que soit la tondeuse qui l'a tondue en dernier.

> **Il ne devine jamais.** La fraîcheur ne crédite que les zones qu'une tonte **terminée** a réellement
> déclaré avoir tondues. Une tonte qui n'a signalé aucune liste de zones ne colore *rien* — le Toolkit ne
> suppose pas « elle a probablement tout fait ». C'est pourquoi une zone peut rester rouge jusqu'à ce qu'une tonte la
> couvre réellement.

Votre choix activé/désactivé est mémorisé et revérifié à chaque connexion ou changement de tondeuse.

> ### ⏳ Pourquoi le premier chargement prend un moment
> Le Calendrier et la Fraîcheur ne sont pas simulés — ils lisent votre **véritable historique des tontes depuis le cloud
> Lymow**, page par page, plus le détail de chaque tonte. Le Toolkit fait cela aussi vite
> qu'il le peut (une connexion réutilisée, mise en cache, chargement en parallèle) et **préchauffe les deux dès que vous
> vous connectez**, ils sont donc généralement prêts avant que vous ne les ouvriez. Une tonte tout juste terminée apparaît tout de
> suite. Mais à la première ouverture, ou sur une connexion Internet lente, attendez-vous à un court chargement. Laisser le
> Toolkit tourner le garde à jour.

## 📅 Le programmateur

Commencez par **Programmer une tonte** depuis l'onglet Aperçu ou Calendrier.

### Règles de répétition

- **Une fois**, **hebdomadaire**, ou **jours pairs/impairs**.
- **Plusieurs tontes le même jour**, qui s'exécutent **l'une après l'autre** — la suivante démarre quand
  la précédente se termine. (La durée d'une tonte n'est pas connue à l'avance, l'enchaînement est donc la
  seule façon de faire cela correctement.)

### Réglages par tâche

Chaque tâche programmée peut avoir ses propres hauteur de coupe, vitesse de tonte, vitesse des lames, motif, espacement,
tours de bordure et sens, réglages d'obstacles et de passages, angle de coupe et réglages
de damier — ou simplement utiliser vos réglages enregistrés. Voir
**[Les réglages de coupe expliqués](Cutting-Settings-Explained-fr)**.

> ⚠️ **Vérifiez la vitesse des lames des programmations créées avant la v1.45.2.** La liste des vitesses de lames ici utilisait une
> ancienne numérotation, si bien que choisir **Puissance** programmait en réalité **Éco**, et **Turbo** programmait
> **Standard**. C'est corrigé — mais une programmation enregistrée avec l'ancienne liste ne peut pas être distinguée d'une
> programmation correcte, elle apparaît donc comme Éco ou Standard jusqu'à ce que vous ouvriez la tâche et choisissiez à nouveau la vitesse.

### Petites attentions

- **Faire tourner l'angle de coupe à chaque tonte** d'une valeur que vous choisissez (1–179°, contre un 30° fixe auparavant), pour ne
  pas tracer exactement les mêmes bandes à chaque fois — meilleur pour la pelouse et usure moins visible.
- **Programmer sur plusieurs cartes** dans une seule tâche.
- **Ignorer** une seule occurrence, ou **Supprimer** toute une série.
- Une tonte programmée en cours peut être **arrêtée en toute sécurité** — elle rentre d'abord à la station quand c'est la bonne
  chose à faire.

### Il connaît aussi vos programmations de l'application officielle

Le Toolkit **lit les programmations que vous avez créées dans l'application Lymow officielle**, les affiche sur le
calendrier, **vous prévient quand l'une d'elles chevauche une tonte du Toolkit**, et peut **supprimer** une programmation
de l'application officielle pour vous. Cela évite le problème classique de deux programmateurs qui se disputent la même
tondeuse.

## 🔁 Tondre à nouveau

Sur n'importe quelle tonte du calendrier, **Tondre à nouveau** relance ces mêmes zones **tout de suite**, ou
ouvre le programmateur **prérempli** avec les zones et les réglages de cette tonte.

## Dépannage des programmations

**Une tonte programmée n'a pas démarré.** Par ordre de probabilité :

1. **Le Toolkit ne tournait pas** à ce moment-là — ordinateur éteint, en veille, service arrêté ou
   conteneur à l'arrêt. C'est de loin la cause la plus fréquente.
2. **Fuseau horaire.** Les programmations se déclenchent à leur heure **locale**, définie dans **Réglages → Fuseau horaire** — sa
   propre section depuis la v1.45.0, et la première chose à vérifier. Ce fuseau décide aussi **sous quel jour** chaque
   tonte est rangée dans ce calendrier ; avant la v1.45.0 il utilisait le fuseau du navigateur, si bien qu'une
   tonte tardive en soirée pouvait apparaître sur le mauvais jour.
3. **La tondeuse n'a pas pu démarrer** — à la station avec une erreur, batterie faible, ou « Tondre sous la pluie » désactivé
   alors qu'il pleuvait. Consultez le **Journal des événements** dans **[Données avancées](Advanced-Data-Tab-fr)**.
4. **Une tâche précédente du même jour n'était pas terminée** — les tâches enchaînées attendent la précédente.
5. **Conflit de connexion** — si l'application officielle ou une seconde installation du Toolkit occupait
   l'unique connexion autorisée de votre compte. Voir **[Dépannage](Troubleshooting-fr)**.

Le **Journal des événements** consigne ce qui s'est passé, en langage clair, et c'est le premier endroit où
regarder.
