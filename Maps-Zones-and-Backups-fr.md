🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · **🇫🇷 Français** · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt)

# Cartes, zones et sauvegardes

Votre carte — zones, passages, zones interdites, station de charge et base RTK — vit sur la tondeuse et dans votre
compte Lymow. Le Toolkit la lit en direct, la dessine avec précision, et vous offre des outils de sauvegarde et de
restauration que l'application officielle n'a pas.

> **Le Toolkit ne crée ni ne modifie la géométrie de la carte.** Dessiner des zones, les scinder et les fusionner,
> et définir des zones interdites se fait toujours dans l'application Lymow officielle (c'est un travail de cartographie
> en Bluetooth). Ce que le Toolkit ajoute, c'est tout ce qui gravite *autour* de la carte : nommer, sauvegarder,
> restaurer, copier d'une tondeuse à l'autre, et tondre sur plusieurs cartes.

## Sélectionner et tondre des zones ✅

Touchez les zones sur la carte pour les sélectionner, puis utilisez le bouton flottant **Tondre**.

**Il n'y a aucune limite artificielle.** Le Toolkit vous laisse sélectionner et tondre **n'importe quelle** zone — y compris
des zones réparties sur plusieurs cartes, et des zones que vous venez de fusionner dans l'application officielle et qui n'ont pas
encore de nom. Les zones ne sont jamais grisées comme « inaccessibles ». Une zone peut être tondue dès que la **tondeuse**
l'a activée, la même règle que celle de l'application officielle. Si la tondeuse ne peut réellement pas atteindre
un endroit, c'est *elle* qui signale « Zone not reachable » — cette décision appartient au firmware
Lymow, pas au Toolkit.

**Votre sélection survit à la fermeture de l'application.** Depuis la v1.46.2, si vous choisissez des zones, démarrez la tonte puis
fermez le Toolkit, sa réouverture ramène les zones sélectionnées **avec leurs numéros d'ordre de tonte**, tant que
la tonte est en cours. Seules les zones qui existent sur la carte actuellement chargée sont restaurées, et une
tonte démarrée depuis l'application officielle est restaurée à partir de la liste de zones de la tondeuse elle-même. Une fois la tonte terminée,
rien n'est restauré — une tâche terminée ne redessine jamais sa sélection.

## Renommer une zone ✅ — sans Bluetooth

Sélectionnez **une seule** zone et appuyez sur **Renommer…**. Le nom est envoyé à la tondeuse via le cloud — le
même canal que celui de l'application officielle — puis le Toolkit **relit la carte** et confirme
que le nouveau nom a bien été appliqué avant de vous dire que cela a fonctionné.

C'est particulièrement pratique pour une zone fraîchement fusionnée qui n'a pas encore de nom, afin de pouvoir la retrouver
facilement plus tard. Le nouveau nom apparaît aussi dans l'application officielle.

## 🧩 Utiliser plusieurs cartes — tondre sur plus d'une carte 🧰

La tondeuse ne contient **qu'une seule carte active à la fois**, c'est pourquoi l'application officielle ne peut pas du tout tondre
sur plusieurs cartes. Le Toolkit contourne cela :

1. Activez **Utiliser plusieurs cartes** et superposez les zones d'une autre carte enregistrée sur la carte actuelle.
2. Touchez des zones sur les **deux** cartes, dans l'ordre où vous voulez les tondre.
3. Démarrez la tonte — elle s'exécute comme **une seule tâche**.

En coulisses, le Toolkit regroupe les zones par carte et les enchaîne : retour à la station (un point sûr
commun à toutes les cartes), changement de carte active, tonte de ce groupe, puis passage au suivant.

> **Condition :** les deux cartes doivent utiliser la **même station**. Elles peuvent utiliser **des bases RTK différentes**
> *(v2.6-beta)* : chaque carte enregistrée mémorise la base avec laquelle elle a été créée, et quand la tonte passe à une carte
> créée avec une autre base, le Toolkit lie la tondeuse à cette base, attend que la tondeuse la confirme,
> puis attend la liaison RTK avant de tondre. Si la tondeuse refuse la liaison, la tonte s'arrête et
> en indique la raison. Un grand terrain avec plusieurs bases peut être tondu en une seule tonte.

Comme c'est le Toolkit qui orchestre tout cela, il doit rester en marche pendant toute la tonte. Une
commande **Abandonner** est là si vous devez l'interrompre en cours de route.

## 💾 Sauvegardes de carte ✅

Dans **[Réglages](Settings-Tab-fr)** → Cartes :

| Action | Ce qu'elle fait |
|---|---|
| **Sauvegarder la carte actuelle** | Enregistre une copie de la carte actuelle de la tondeuse |
| **Nommer une sauvegarde** | Donnez-lui un nom parlant — « Printemps, avant fusion » |
| **Restaurer** | Renvoie une carte enregistrée sur la tondeuse — et lie la base RTK avec laquelle elle a été créée, si elle diffère de celle liée actuellement |
| **Copier d'une tondeuse à l'autre** | Transfère une carte vers une seconde tondeuse qui partage la même base RTK |

Vous pouvez aussi choisir quel **passage** une sauvegarde utilise lors de la restauration.

### Quand sauvegarder

- **Avant de recartographier ou de fusionner des zones** dans l'application officielle. Les erreurs de cartographie sont pénibles à
  annuler, alors qu'une sauvegarde prend quelques secondes.
- **Avant une mise à jour du firmware.**
- **Avant de désinstaller le Toolkit**, si vous souhaitez en garder des copies (voir
  **[Désinstallation](Uninstalling-fr)**).
- De temps en temps, simplement par précaution. Votre carte représente de vraies heures passées à parcourir la bordure.

### Restaurer

Restaurer remplace la carte actuelle de la tondeuse. La tondeuse doit être **en veille et à la station** quand vous le
faites. Après une restauration, laissez le Toolkit relire la carte — vous verrez les zones se redessiner — avant
de démarrer une tonte.

Chaque sauvegarde de la liste affiche la **base RTK** avec laquelle elle a été créée et si c'est la base à laquelle la
tondeuse est liée actuellement *(v2.6-beta)*. Restaurer une carte créée avec une autre base lie cette base
automatiquement, avec la même commande que celle envoyée par l'application Lymow quand vous appairez une base ; le Toolkit attend que
la tondeuse la confirme et vous indique le résultat. Si la tondeuse refuse, elle reste sur sa base
actuelle.

> ⚠️ **Copier une carte vers une autre tondeuse ne fonctionne que si les deux tondeuses utilisent la même base RTK**, car
> les coordonnées de la carte sont relatives à la position réelle de cette base. Copiez une carte vers une tondeuse
> sur une autre base et les zones se retrouveront au mauvais endroit sur le terrain.

## Où vivent vos données de carte, et pourquoi elles sont sensibles

Votre carte est la **limite GPS de votre propriété**. Le Toolkit la conserve sur votre propre ordinateur :

| Plateforme | Emplacement |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | dans le dossier d'installation |
| Docker | le dossier `./data` à côté de `docker-compose.yml` |
| Home Assistant | le dossier de données persistantes du module complémentaire |

> 🔒 **Ne collez jamais de données brutes de carte ou GPS dans un ticket public, un forum ou un commentaire Facebook.**
> C'est l'emplacement de votre domicile. Voir
> **[Signaler des bugs et des problèmes de sécurité](Reporting-Bugs-and-Security-fr)**.

## Aligner la photo satellite 🧰

L'imagerie satellite est généralement décalée de quelques mètres, ce qui donne l'impression que vos zones sont fausses alors
qu'elles sont parfaites. Sur la carte, cliquez sur **🔓 Verrouiller / aligner l'imagerie**, faites glisser la **photo** jusqu'à
ce qu'elle corresponde à vos vraies zones, puis verrouillez-la de nouveau.

**Vos zones ne bougent jamais — seule l'image de fond se déplace.** L'alignement est mémorisé par
tondeuse.


### 🗺️ Noms de rues sur la carte satellite *(v1.46)*

Avec **Satellite** et **Plan** activés tous les deux, vous obtenez une vue hybride : les routes et les noms de lieux
sont dessinés par-dessus la photo aérienne, pour voir la pelouse tout en sachant quelle route est laquelle. Avec le
satellite désactivé, le Plan sert de fond comme avant. Avec les deux désactivés, vous avez un fond uni qui
fonctionne entièrement hors ligne.

Les étiquettes ne sont jamais déplacées par l'**🔓 alignement de l'imagerie** — celui-ci déplace la *photo* pour qu'elle corresponde à vos
zones, et les étiquettes sont déjà au bon endroit.


## Sécurité multi-tondeuses 🔒

La carte de chaque tondeuse est strictement isolée. **Aucune modification de carte, et aucune tonte, ne peut être envoyée tant que la
propre carte en direct de cette tondeuse n'est pas arrivée** — une commande ne peut donc jamais agir sur la carte d'une autre tondeuse, ce qui
pourrait faire perdre sa position à un robot.

Depuis la v1.46.2, la zone de la carte ne reste plus vide pendant ce temps. Votre **dernière carte enregistrée pour cette
tondeuse** est dessinée immédiatement, étiquetée *« Affichage de votre dernière carte enregistrée — en attente de la carte actuelle
de la tondeuse avant toute modification… »*, et elle est remplacée dès que la carte en direct arrive. Chaque action sur la carte
reste verrouillée jusque-là, exactement comme avant — vous pouvez regarder, mais vous ne pouvez rien modifier ni
démarrer une tonte sur une carte que la tondeuse n'a pas confirmée.

Si ce flux est interrompu, le Toolkit **redemande maintenant de lui-même** au lieu de rester indéfiniment sur
« Chargement de la carte actuelle de cette tondeuse… ». Cet état était autrefois le plus fréquent juste après
une mise à jour, et il fallait ouvrir l'application officielle pour en sortir.
