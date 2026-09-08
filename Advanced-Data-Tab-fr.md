🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · **🇫🇷 Français** · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt)

# 📜 Onglet Données avancées

Tout ce qui est avancé au même endroit, en sections repliables. Rien ici n'est nécessaire à la tonte
au quotidien — mais c'est là que vous regardez quand quelque chose a mal tourné, et c'est ce qui fait
un bon rapport de bug.

## Historique des tontes et totaux cumulés 🧰

Vos tontes terminées et les totaux cumulés : surface tondue, temps passé, tontes terminées.

**Téléchargez-le.** La section Historique des tontes propose une **Période d'export** — Aujourd'hui, Cette semaine, 30 derniers jours, Tout, ou une plage personnalisée de/à — avec **📋 Copy · ⬇ CSV · ⬇ TXT**. Le fichier est organisé en trois parties : vos **totaux cumulés**, **chaque tonte** de la période (date, zones, surface, %, durée et batterie utilisée) et un **détail par zone**. Les réglages par zone sont vos réglages de carte **actuels**, car la tondeuse mémorise quelles zones chaque tonte a coupées ainsi que sa surface/durée/%, mais pas les réglages qu'elle utilisait à ce moment-là. Un gros export **Tout** lit tout l'historique du cloud, cela peut donc prendre un instant — les boutons affichent un indicateur de chargement et restent désactivés jusqu'à ce que le fichier soit prêt, un seul appui suffit donc.

## Diagnostics en direct 🧰

- **Moteur et lames** — les problèmes de traction et de lames signalés par la tondeuse, en langage clair :
  surchauffe, bourrage/résistance, surintensité, blocage, soulèvement/inclinaison. La température du moteur et le courant consommé
  sont ici aussi ; un courant élevé signifie que le moteur force contre quelque chose.
- **Ordinateur du Toolkit** — espace libre sur le disque où se trouvent les données du Toolkit, en direct. Passe
  au rouge sous 2 Go : sous Home Assistant, c'est le seuil en dessous duquel les mises à jour de modules ne sont
  plus proposées et la base de données peut tomber en panne. Ce panneau s'ouvre même quand la page Stockage de
  Home Assistant ne s'ouvre plus.
  Il indique aussi quand le disque est en **lecture seule** (Linux le fait après une erreur disque — le disque est
  peut-être défaillant) : plus rien ne peut être enregistré, et les commandes envoyées à la tondeuse partent quand même mais signalent qu'aucune sauvegarde n'a été conservée.
- **RTK / GPS** — qualité de la position (Aucune position / Flottante / RTK fixe) comme verdict du Toolkit à partir de l'indicateur de positionnement de la tondeuse et de la lecture récente du récepteur RTK lui-même (une note dit lequel a tranché quand ils divergent), précision horizontale en mètres, satellites suivis par bande, rapport signal/bruit et âge des données de correction de la base (plus bas = plus frais et meilleur).
- **Réseau / cellulaire** — sur quelle liaison se trouve la tondeuse, nom et signal du Wi-Fi, signal LTE, état de la
  SIM.
- **« Tout »** — chaque valeur envoyée par la tondeuse, brute. Utile quand quelqu'un vous demande de vérifier
  quelque chose de précis.

Survolez le **?** à côté de n'importe quelle valeur pour une explication en langage clair de ce qu'elle signifie.

## 🔋 Batterie et charge *(v1.46, refait dans la v1.49)*

Une batterie fait trois choses différentes, et jusqu'à la v1.49 ce journal n'en voyait qu'une seule. Il savait
si la tondeuse était en charge, donc **tout le reste était enregistré comme du temps passé sur la station** — y compris
les tontes terminées. Un passage qui avait consommé 63 % de la batterie en deux heures apparaissait comme *« Sur la station, pas
en charge — 99 % → 36 % »*, et il faussait le chiffre de décharge à l'arrêt avec lui.

La tonte, la recharge et le temps passé sur la station sont désormais trois choses distinctes.

**Tonte** — une sortie hors de la station, du départ au retour, y compris le trajet de retour
et toute conduite à la télécommande. Elle indique ce que cette sortie a coûté : batterie consommée par heure, et **quelle surface de pelouse
cela a permis de tondre**, dans vos propres unités. C'est ce dernier chiffre qu'il faut suivre sur une saison — une surface tondue par pourcent
de batterie qui diminue, c'est ainsi que des lames émoussées, une pousse dense ou une batterie vieillissante se manifestent avant de vous
surprendre.

**Recharge** — un plein, du pourcentage auquel la tondeuse s'est mise à la station jusqu'à la charge complète, sur une seule ligne. Une
Lymow à la station ne charge pas jusqu'au plein pour s'arrêter ensuite : elle redescend de quelques pourcents, se recomplète, et
recommence, souvent des dizaines de fois par jour. Un vrai plein est réparti sur beaucoup de ces cycles, ils sont donc
réassemblés — pauses comprises, car ce temps fait partie de la durée qu'il a fallu. Un petit complément sur une
batterie déjà pleine n'est pas compté comme une recharge.

**Sur la station** — la lente décharge à l'arrêt, mesurée uniquement sur le temps réellement passé garée.

En dessous, l'historique complet des connexions et déconnexions est conservé exactement comme avant, car c'est ce qui
rend une erreur de charge lisible : toute erreur signalée par la tondeuse à ce moment-là est affichée sur sa ligne,
ce qui transforme *« encore l'erreur 51 »* en *« erreur 51 après quarante minutes de charge »*.

Il s'ouvre sur un résumé en langage clair de la dernière journée, par exemple :

> La tonte a consommé environ 27 % de batterie par heure sur 2 passages. La recharge a pris environ 1,2 heure pour
> remettre 63 %. Garée sur la station, elle perd environ 3 % par heure. Une erreur a été signalée deux fois pendant la charge :
> Charge non détectée.

Les lignes enregistrées **avant la v1.49** sont laissées telles quelles et ne comptent pour aucun des deux chiffres — elles ne peuvent pas
dire à laquelle des deux catégories elles appartenaient, et deviner remettrait de la tonte dans le chiffre de la station. Désactiver
puis réactiver **Enregistrer la charge** démarre un journal propre.

Une ligne par **changement** d'état de charge, jamais une par relevé, pour qu'une tondeuse garée pendant une semaine ne
remplisse pas le fichier. L'enregistrement est activé par défaut : il lit des données que la tondeuse envoie déjà, donc il n'ajoute aucune
consommation cloud. Un interrupteur permet d'arrêter les nouvelles lignes et un 🗑 d'effacer l'historique.

## Journal des événements 🧰

Un historique horodaté de tout ce qui a compté :

- Chaque **pause de sécurité, reprise automatique et nouvelle tentative** — avec l'emplacement et les relevés qui
  l'ont déclenchée.
- Chaque **erreur et avertissement signalés par la tondeuse, traduits en langage clair** — « Surintensité des
  lames », « Tondeuse bloquée », « Signal RTK faible », etc.
- **Événements de connexion** — coupures de liaison, reconnexions et conflits de compte (« une autre application
  utilise ce compte »).

**Il est conservé sur le disque**, il survit donc à un redémarrage, à une mise à jour ou simplement à la fermeture du navigateur — le
journal que vous lisez le matin contient encore la nuit dernière.

Vous pouvez activer ou désactiver le flux des erreurs/avertissements ; **les actions de sécurité sont toujours journalisées**.
Les codes transitoires qui clignotent au démarrage (comme « Délai d'init. du positionnement dépassé ») sont journalisés
avec parcimonie pour ne pas inonder la liste.

**📋 Copier** récupère tout le journal en un appui — c'est de loin la chose la plus utile à joindre à
un [rapport de bug](Reporting-Bugs-and-Security-fr).

## Journaux RTK 🧰

Pour traquer les problèmes de radio LoRa ou de navigation GPS.

- Un affichage en direct des **bits par seconde** et de la **précision** dans l'en-tête.
- Un **enregistreur** optionnel qui journalise ensemble les données GPS et LoRa, **une ligne par battement**. Il
  continue d'enregistrer **sans aucun navigateur ouvert**.
- Depuis la **v1.48.2**, pendant que l'enregistrement est actif, le Toolkit interroge la tondeuse **environ toutes les 2 secondes**
  au lieu des 30 habituelles quand personne ne regarde — aussi vite que la tondeuse veut bien répondre. C'est important :
  avant, le journal montrait à quelle fréquence *le Toolkit* interrogeait plutôt qu'à quelle fréquence *votre tondeuse*
  rapportait, si bien qu'une tondeuse qui rapportait vite ressemblait exactement à une qui rapportait lentement. **Il consomme
  nettement plus de données tant qu'il est activé — désactivez-le une fois la capture terminée.**
- Triez-le, filtrez par GPS ou LoRa, **📋 copiez**-le, ou **exportez en CSV ou TXT** — le téléchargement correspond
  à l'onglet sur lequel vous êtes.
- Chaque ligne commence par **Tondeuse** — la machine qui l'a produite, pour que les journaux de plusieurs machines restent
  identifiables — suivi de **État** : ce que cette tondeuse faisait à cet instant (En tonte, En pause,
  Retour à la station, En charge, Télécommande, etc.). L'état est le contexte dont le reste de la ligne a besoin. Une
  position faible pendant que la tondeuse est sur la station sous l'avant-toit est normale ; les mêmes chiffres pendant
  **En tonte** sont l'erreur que vous cherchez. Les deux colonnes figurent aussi dans les téléchargements CSV et TXT, avec
  l'état écrit en toutes lettres.
- Puis l'heure de l'échantillon et les lectures : la qualité de la position comme indicateur propre de la tondeuse (**Qual. pos.**) et comme verdict du Toolkit (**Position** — l'indicateur relevé par une lecture récente du récepteur RTK, la valeur que la protection de précision juge) côte à côte, précision, âge des corrections, débit LoRa par canal, état de la base et taux d'erreur, **total de satellites et nombre par bande (L1/L2/L5)**, **rapport signal/bruit par bande**, **interférences radio (CW)** et **gain du récepteur (PAG)** par canal, et position.
- Les journaux enregistrés **avant la v1.41.1** affichent aussi les deux colonnes — l'état a toujours été
  enregistré, il n'était simplement pas affiché. Rien n'a besoin d'être réenregistré.

> Vous ne savez pas ce que signifie une colonne ? Le **📖 glossaire** (à côté de la version dans l'en-tête) définit chacune
> d'entre elles, développe chaque abréviation et explique les 113 codes d'erreur et d'avertissement de la tondeuse.

Si votre tondeuse perd sa liaison RTK par intermittence et part à la dérive, activez l'enregistreur et laissez-le tourner —
puis exportez la plage autour de l'incident. Voyez aussi le **journal des coupures** automatique dans
**[Cartes de chaleur RTK et de liaison](RTK-and-Link-Heat-Maps-fr)**, qui capture les coupures tout seul sans que
vous ayez à surveiller.

## Historique de télémétrie et analyseurs de champs 🧰

Un historique glissant des données de la tondeuse, plus des outils de recherche qui analysent les données en direct à la recherche de champs nouveaux ou
inconnus — c'est ainsi que le Toolkit continue de s'étoffer au fil des évolutions du firmware de la tondeuse.
**📋 Copier** récupère la sortie complète de l'analyse.

Ce sont des outils d'observation en lecture seule. Ils sont sans danger et ne modifient rien sur
la tondeuse.

## Que joindre à un rapport de bug

1. Votre **version** (affichée dans l'en-tête).
2. La copie du **Journal des événements**, couvrant le moment où cela a mal tourné.
3. Ce que vous attendiez et ce qui s'est passé, et l'heure à laquelle c'est arrivé.
4. Si c'est lié au RTK ou à la liaison : un **export du journal RTK**.

> ⚠️ **Avant de coller quoi que ce soit en public :** ces exports peuvent contenir vos **coordonnées GPS**,
> c'est-à-dire l'emplacement de votre propriété. Ne collez pas de données brutes de carte ou de position dans un
> ticket public. Voir **[Signaler des bugs et des problèmes de sécurité](Reporting-Bugs-and-Security-fr)**.
