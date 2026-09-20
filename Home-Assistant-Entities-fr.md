🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · **🇫🇷 Français** · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Votre tondeuse dans Home Assistant

Deux choses différentes portent ici le nom « Home Assistant », et il vaut mieux savoir laquelle
vous voulez :

| | Ce que c'est |
|---|---|
| **[L'application (module complémentaire)](Install-Home-Assistant-fr)** | Tout le tableau de bord du Toolkit, exécuté sur votre machine Home Assistant. |
| **Cette page** | Publie votre tondeuse **dans** Home Assistant sous forme d'appareil avec des entités sur lesquelles vous pouvez bâtir des automatisations. |

Les deux fonctionnent ensemble, et vous pouvez utiliser l'un ou l'autre seul. Cette page concerne le second.

---

## Ce que vous obtenez

Un appareil avec environ **70 entités** : batterie, état et erreurs, position RTK, précision, satellites
et âge des corrections, WiFi ou 4G avec la force du signal, hauteur de coupe, vitesse des lames et de déplacement, surface,
durée et progression de la session, totaux cumulés, inventaire des cartes, firmware et numéros de série.

**RTK fix** est le verdict du Toolkit, pas l'indicateur brut : l'indicateur de positionnement de la tondeuse, relevé par la lecture récente du récepteur RTK lui-même quand il dit Fixe ou Flottante — la même valeur que juge la protection de précision (v2.2.2). L'indicateur brut est toujours là sous **Position quality**.

Les deux plus utiles sont **Zone actuelle** et **Passage actuel**. La tondeuse ne signale ni l'une ni l'autre — le
Toolkit les déduit de sa position par rapport à votre carte. Là où des zones se chevauchent, Zone actuelle est la zone en cours de tonte — la zone que la tonte en cours a sélectionnée et n'a pas encore terminée — et non n'importe quel polygone qui contient la tondeuse par hasard. Le passage à l'état actif de **Dans le passage d'accostage** est un
déclencheur propre pour une porte de garage, bien meilleur qu'une supposition à partir du seul état.

Activer le **contrôle** (désactivé par défaut) ajoute : Station, Rentrer et annuler, Annuler la tâche, Effacer l'erreur,
Autocontrôle, un interrupteur WiFi/4G, un interrupteur Lumières, une commande de hauteur de coupe et des boutons
de conduite. **La réinitialisation d'usine n'est jamais exposée.**

> Depuis la v1.50.2, il n'y a plus d'entité caméra ni d'interrupteur Caméra séparés — la caméra en direct vit dans la
> carte de télécommande du tableau de bord (l'onglet Télécommande du Toolkit lui-même, intégré ci-dessous). Si vous aviez l'ancienne
> entité caméra, la mise à jour la supprime pour vous.

---

## Il vous faut un broker MQTT

Home Assistant communique avec ce type d'appareils via MQTT, il vous faut donc un broker. Le choix habituel est
l'application **Mosquitto broker**, installée depuis la boutique Home Assistant comme n'importe quelle autre application.
Notez le nom d'utilisateur et le mot de passe que vous lui donnez.

---

## Mise en place

**Réglages → Home Assistant** dans le Toolkit.

1. Activez **Publier vers Home Assistant**.
2. Renseignez l'adresse, le port, le nom d'utilisateur et le mot de passe de votre broker.
3. Cochez éventuellement **Autoriser Home Assistant à contrôler la tondeuse**. Laissez-la décochée si vous ne voulez
   que des relevés — décochée, les boutons et interrupteurs ne sont pas publiés du tout.
4. Appuyez sur **Enregistrer**.

Cela suffit pour obtenir l'appareil et ses entités : Home Assistant les découvre tout seul, et
il n'y a aucun YAML à écrire.

### Laissez le Toolkit faire le reste

En haut du même panneau se trouve **Configurer Home Assistant**. Collez un jeton d'accès, appuyez sur le bouton,
et il va :

- **installer et démarrer le broker Mosquitto** et créer son identifiant — vous n'avez pas du tout besoin de l'étape « Il vous faut
  un broker MQTT » ci-dessus
- ajouter l'**intégration MQTT** à Home Assistant
- classer la tondeuse dans une pièce **Lawn**
- construire un **tableau de bord** pour la tondeuse

Il **vérifie d'abord ce que vous avez déjà** et le liste, puis ne fait que ce qui manque — appuyer
de nouveau sur une installation qui fonctionne ne prend donc que quelques secondes. Chaque étape affiche le **temps restant**, et le travail
s'exécute sur le Toolkit lui-même : vous pouvez quitter la page, changer d'onglet ou recharger, il continue. Sur un
Raspberry Pi, la première exécution prend quelques minutes, presque entièrement consacrées à l'installation du broker.

**Obtenir un jeton :** dans Home Assistant, cliquez sur votre nom d'utilisateur en bas de la barre latérale, ouvrez
l'onglet **Sécurité**, faites défiler jusqu'à **Jetons d'accès de longue durée** et cliquez sur **Créer un jeton**. Copiez-le
et collez-le dans le Toolkit. Il est stocké uniquement sur votre machine.

**L'adresse** peut être laissée vide — il utilise `homeassistant.local` sur le port `8123`. Saisissez plutôt une adresse IP si
ce nom ne se résout pas sur votre réseau. Vous n'avez pas besoin de déterminer s'il utilise HTTPS —
le Toolkit essaie les deux et garde celui qui répond.

Appuyez de nouveau sur le bouton quand vous voulez. Il **met à jour** ce qui existe déjà au lieu de faire des
copies, il est donc sans risque de le relancer après une mise à niveau — et si vous avez plusieurs tondeuses, chacune reçoit
son propre tableau de bord, nommé d'après la tondeuse.

---

## Le tableau de bord qu'il construit

Des capteurs, des commandes et — en haut — l'**onglet Télécommande du Toolkit lui-même** : la caméra en direct avec
le joystick par-dessus, la télémétrie qui compte pendant que vous conduisez, les lumières, et les mêmes commandes de
hauteur de coupe et de lames que dans le Toolkit. Station et Annuler fonctionnent pendant que vous conduisez,
et **Arrêter** sort de la télécommande au lieu d'y laisser la tondeuse.

> ### ⚠️ Les lames et la caméra
> Comme dans le Toolkit, la conduite à distance n'est déverrouillée que tant que l'image de la caméra en direct arrive,
> et les lames s'arrêtent d'elles-mêmes si elle s'interrompt. Voir
> **[Sécurité et avertissement](Safety-and-Disclaimer-fr)**.

### Si vous accédez à Home Assistant en HTTPS

Un navigateur n'affichera pas une page `http` à l'intérieur d'une page `https` — il n'y a aucun moyen de contourner cela, et aucun
réglage ne le change. Ainsi, quand votre Home Assistant est publié en `https` (un nom DDNS, un
reverse proxy, Nabu Casa), la carte de télécommande utilise votre **lien d'accès à distance**, qui est en
`https`. Le Toolkit le détermine tout seul en demandant à Home Assistant comment on l'atteint.

Si l'**Accès à distance** est désactivé, il n'y a aucune adresse `https` à utiliser, la carte est donc omise
et le rapport de configuration vous explique pourquoi. Tout le reste — capteurs, boutons, hauteur de coupe —
continue de fonctionner. Réactivez l'Accès à distance et la carte revient d'elle-même.

---

## Notifications sur téléphone

Avec **Publier vers Home Assistant** activé, le Toolkit envoie chaque mouvement de la tondeuse en notification push à l’application Home Assistant de votre téléphone : tonte démarrée, zone sélectionnée pour la tonte atteinte et tonte commencée (les zones simplement traversées en chemin ne sont pas annoncées), zone terminée, jalons de progression, tonte terminée avec les totaux, retour vers la station, de retour à la station, charge complète, en pause, erreurs avec le nom du défaut, coincée, soulevée, hors ligne — plus ce que le Toolkit lui-même a fait (un démarrage planifié, une reprise automatique, une pause RTK ou de garde de liaison, un retour à la station batterie faible, un arrêt de sécurité). Chaque message nomme la tondeuse, une flotte se lit donc « Johnny 5 : de retour à la station, en charge (62%) ».

Elles passent par Home Assistant lui-même, vers chaque téléphone qui a l’application Home Assistant Companion (dans le module complémentaire, aucun jeton d’accès n’est nécessaire). **Réglages → Home Assistant → Notifications sur téléphone** permet de choisir les téléphones, d’activer ou désactiver les quatre groupes d’événements, de régler les jalons de progression et le niveau de charge complète, et d’**Envoyer une notification de test** pour voir exactement ce que Home Assistant a répondu.

**Chaque notification a son propre interrupteur** (v2.2.0). **Choisir les notifications…** ouvre la liste complète des 66 messages que le Toolkit peut envoyer — une ligne par message, pas seulement les quatre groupes — chacun avec son interrupteur d’activation, le texte exact que le téléphone affichera, et un bouton **Tester** qui envoie ce seul message à vos téléphones tout de suite. Tout activer / Tout désactiver par groupe, Valeurs par défaut, et un champ de recherche ; le compteur à côté du bouton indique combien sont activées. C’est une seule liste pour tout le compte, enregistrée sur le Toolkit : tous les navigateurs voient donc la même chose. Un message n’est envoyé que si « Notifications push » est activé, si son groupe est activé et si son propre interrupteur est activé ; l’entité événement se déclenche toujours pour chaque événement. Les messages, leurs boutons d’action et les textes d’exemple arrivent dans la langue choisie dans les Réglages. Les boutons **Pause, Reprendre, Station, Annuler la tâche et Effacer l’erreur** sont sur la notification et empruntent le même chemin de commande que les boutons du tableau de bord ; ils nécessitent donc **Autoriser Home Assistant à contrôler la tondeuse**. Chaque événement déclenche aussi une **entité événement** Home Assistant par tondeuse, pour vos propres automatisations et annonces sur enceinte.

Les messages de la tondeuse elle-même sont aussi envoyés — pluie détectée, charge anormale, verrouillage géographique, nouveau firmware, son propre démarrage programmé, retour à la station à cause d’une erreur — chacun avec sa propre ligne dans la liste, dans le groupe auquel il appartient.

Les notifications ne dépendent pas du journal des événements : elles sont envoyées même quand « Journaliser les événements » est désactivé.

---

## Repartir de zéro — Effacer les données

À côté de Configurer se trouve **Effacer les données**. Il supprime tout ce que le Toolkit a mis dans Home Assistant — l'intégration MQTT,
le tableau de bord de cette tondeuse (et son ancienne entité caméra, si vous l'avez encore), la pièce Lawn, l'identifiant qu'il a créé et le
module complémentaire Mosquitto — puis efface les réglages du broker, l'adresse et le jeton enregistrés sur votre machine. Il demande
d'abord confirmation et liste exactement ce qu'il va supprimer.

Votre tondeuse, ses cartes et son historique ne sont jamais touchés, et rien d'autre dans Home Assistant n'est
touché. Connectez la tondeuse avant de l'utiliser si vous voulez que le tableau de bord soit supprimé aussi — ceux-ci
sont nommés d'après une tondeuse précise, il ne peut donc les trouver que lorsqu'une tondeuse est connectée.

## Un problème ?

**« Home Assistant already has an MQTT integration… »** — Home Assistant n'autorise qu'une seule intégration
MQTT, et aucune des entités de votre tondeuse n'est arrivée par celle qu'il a, elle pointe donc vers un
autre broker. Supprimez-la sous **Paramètres → Appareils et services → MQTT** et appuyez de nouveau sur Configurer.
Si vous venez tout juste d'activer la publication, attendez quelques secondes et réessayez d'abord.

**Rien n'apparaît dans Home Assistant** — vérifiez que **Publier vers Home Assistant** est activé et que le panneau
indique « connecté ». L'adresse du broker, le nom d'utilisateur et le mot de passe sont les coupables habituels.

**Les boutons et interrupteurs manquent** — **Autoriser Home Assistant à contrôler la tondeuse** est désactivé.
Désactivé, ils ne sont pas publiés du tout, il n'y a donc rien à trouver dans Home Assistant.

**« Home Assistant rejected the token »** — les jetons peuvent être révoqués et ne survivent pas à certaines restaurations.
Créez-en un nouveau et collez-le de nouveau.

**« Not connected. Check the address, port, username and password. »** — en général, l'identifiant du broker a
été supprimé dans Home Assistant. Appuyez de nouveau sur **Configurer Home Assistant** : il remarque que l'identifiant ne
fonctionne plus, en crée un nouveau et se reconnecte. Un broker qui vous appartient n'est jamais touché.

Plus d'informations dans **[Dépannage](Troubleshooting-fr)**.
