🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · **🇫🇷 Français** · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt)

# Dépannage

Commencez ici. La plupart des problèmes entrent dans l'une de ces catégories.

---

## La carte a l'air fausse, ou ma tondeuse n'y figure pas

**Avant la v1.49.1**, si la carte propre à votre tondeuse n'était pas encore arrivée, le Toolkit pouvait dessiner une **sauvegarde
que vous aviez enregistrée plus tôt** — parfois vieille de plusieurs mois — sans rien pour le signaler. Ce n'est plus le cas :
les sauvegardes ne servent plus qu'à restaurer. Si la carte ne peut pas être affichée, le Toolkit vous dit maintenant pourquoi
(tondeuse endormie, reconnexion en cours, une autre application qui occupe la connexion cloud de votre compte, ou une connexion expirée),
et lorsqu'il affiche la copie provenant de votre compte Lymow, il indique l'âge de cette copie.

**Une icône de tondeuse absente** sur une carte par ailleurs correcte était un défaut distinct, également corrigé en v1.49.1 : une
tondeuse garée au point d'origine de sa carte signalait sa position d'une manière que la carte rejetait. Si l'icône
est toujours absente après la mise à jour, la carte indiquera désormais qu'aucune position n'a été signalée — certaines
tondeuses n'en signalent une que pendant la tonte.

## « Refresh Token has expired » / le Toolkit semble connecté mais rien ne fonctionne

Votre connexion Lymow a expiré. Le cloud de Lymow donne à chaque connexion une durée de vie d'environ un mois et
rien ici ne peut la prolonger.

**À partir de la v1.49**, le Toolkit vous le dit et affiche de lui-même l'écran de connexion, avec votre e-mail et
votre région déjà renseignés — connectez-vous et c'est terminé. Cochez **Rester connecté** au passage et il
ne vous le redemandera plus ([comment cela est protégé](First-Run-and-Sign-In-fr)).

**En v1.48.2 et antérieures**, il n'avait aucun moyen de vous le dire : la liste des tondeuses échouait, les boutons ne faisaient rien,
et la solution était **Se déconnecter** (en haut à droite) puis se reconnecter — la seule action qui effaçait la
connexion enregistrée.

Rien n'est affecté sur la tondeuse, et votre lien d'accès à distance enregistré continue de fonctionner, vous pouvez donc vous
connecter d'où que vous soyez.

## 🌐 Je n'arrive pas du tout à ouvrir le tableau de bord

**1. Est-il vraiment en cours d'exécution ?**

| Plateforme | Vérification |
|---|---|
| Windows | `Get-Service LymowToolkit` dans PowerShell — ou utilisez l'icône **Lymow Tray** |
| Linux | `sudo systemctl status lymow` |
| macOS | la fenêtre Terminal `./lymow` est-elle toujours ouverte ? |
| Docker | `docker compose ps` et `docker compose logs --tail 50` |
| Home Assistant | la page du module complémentaire doit indiquer **Démarré** |

**2. L'hôte lui-même peut-il l'atteindre ?**

```bash
curl -v http://localhost:8787
```

- **Fonctionne en local, échoue depuis les autres appareils** → pare-feu ou mauvaise IP → voir la section ci-dessous.
- **Échoue aussi en local** → consultez les journaux :
  - Windows : `C:\ProgramData\Lymow\logs\service.log`
  - Linux : `sudo journalctl -u lymow -n 50`
  - Docker / HA : `docker compose logs --tail 50` / l'onglet **Journal** du module complémentaire
  - Cherchez `Uvicorn running on http://0.0.0.0:8787` — si cette ligne manque, il n'a jamais
    démarré, et l'erreur juste au-dessus en donne la raison.

**3. Vous utilisez Docker, ça marche sur `localhost` mais la connexion est refusée depuis votre téléphone ?**
Vous utilisez presque certainement le mauvais fichier compose. Linux/NAS/Pi utilisent `docker-compose.yml` ;
macOS/Windows Docker Desktop utilisent `docker-compose.desktop.yml`. Voir
**[Installer avec Docker](Install-Docker-fr)**.

---

## 📱 Ça marche sur l'ordinateur, pas depuis mon téléphone

1. **La bonne adresse ?** Utilisez l'**IP locale (LAN)** de l'ordinateur, pas `localhost` :
   `ipconfig` (Windows) · `hostname -I` (Linux) · Réglages Système → Wi-Fi → Détails (macOS).
2. **Le même Wi-Fi ?** Les téléphones adorent basculer en silence sur le réseau cellulaire, ou sur un réseau invité
   isolé du reste du réseau local.
3. **Le pare-feu** — le coupable habituel :
   - **Linux :** `sudo ufw status verbose` ; si le port 8787 n'est pas autorisé :
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows :** acceptez l'invite de Docker/Windows, ou dans un PowerShell avec droits d'administrateur :
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (L'installateur `.msi` ajoute ces règles pour vous — si vous les avez supprimées, cette commande les remet en place.
     Le 8788 transporte l'image de la caméra WiFi vers les navigateurs des autres PC de votre réseau.)
   - **macOS :** Réglages Système → Réseau → Coupe-feu → autoriser les connexions entrantes.

---

## 🔑 Problèmes de connexion

**Ma tondeuse n'apparaît pas dans la liste.**
Neuf fois sur dix, c'est la **mauvaise région**. Utilisez **Se déconnecter** dans l'en-tête, puis reconnectez-vous
en choisissant **US**, **Europe**, **Sydney** ou **Hong Kong** — selon la région dans laquelle votre compte Lymow
a été créé.

**Se connecter avec Google ou Apple n'aboutit pas.**
- Vous consultez depuis un **téléphone ou un autre ordinateur** ? Le navigateur de connexion s'exécute sur l'**ordinateur
  du Toolkit**, donc le gestionnaire de mots de passe de votre téléphone ne peut pas remplir le formulaire — saisissez le mot de passe une fois.
- **Apple depuis un téléphone ou un autre ordinateur :** utilisez l'e-mail et le mot de passe de votre compte
  Apple ainsi que le code à 6 chiffres. L'option **Se connecter avec iPhone** d'Apple n'est proposée que lorsque
  vous vous connectez sur l'ordinateur du Toolkit lui-même.
- Que la fenêtre de connexion **se ferme toute seule** est normal. Revenez à l'onglet du Toolkit ; vous êtes
  généralement déjà connecté.
- Sur un **serveur Linux sans écran**, la connexion utilise un Chromium installé sur la machine. S'il n'a pas pu être installé,
  utilisez plutôt **e-mail/mot de passe** — cette méthode n'a besoin de rien de tout cela.
- Voir **[Premier démarrage et connexion](First-Run-and-Sign-In-fr)**.

**J'ai oublié le mot de passe de mon tableau de bord.**
Utilisez **Mot de passe oublié ?** sur l'écran de verrouillage. Cela efface le mot de passe pour que vous puissiez en définir un nouveau, et par
sécurité cela déconnecte aussi le Toolkit de votre compte Lymow — ainsi personne ne peut atteindre votre tondeuse avec seulement
un nouveau mot de passe. Vous vous reconnectez ensuite à Lymow ; vos cartes, sauvegardes et réglages sont conservés.

Tant que vous ne vous êtes pas reconnecté à Lymow, les tontes programmées et les protections de sécurité sont arrêtées.

---

## 🔌 « Une autre application utilise ce compte » / la connexion se coupe sans arrêt

**Le cloud Lymow n'autorise qu'une seule connexion par compte.** Si l'application officielle sur le téléphone, une seconde
installation du Toolkit (disons un NAS *et* un module complémentaire Home Assistant), ou une autre intégration est connectée
en même temps, ils se mettent hors ligne à tour de rôle.

Le Toolkit le détecte et le gère proprement — il l'indique dans l'en-tête, lève le pied
au lieu de se battre pour la connexion, et enregistre chaque coupure dans le **Journal des événements**. Les commandes
comme l'interrupteur de l'éclairage encaissent une brève coupure au lieu d'échouer.

**La solution :** n'exécutez qu'**une seule** instance du Toolkit, et fermez l'application Lymow officielle quand vous ne
l'utilisez pas activement.

L'en-tête distingue aussi **« reconnexion… »** d'une connexion en veille en bonne santé, pour que vous puissiez
faire la différence entre un vrai problème et une simple accalmie.

---

## 🎯 Une zone est tondue avec le mauvais motif ou les mauvais réglages

Avant la v1.50.3, le lancement d'une tonte pouvait effacer en silence une partie des réglages stockés pour une zone sur la
tondeuse (la tondeuse remplace les réglages d'une zone en bloc, et le Toolkit n'en écrivait qu'un sous-ensemble) — une
zone avec un angle personnalisé était alors tondue avec le motif global. La v1.50.3 corrige les écritures, mais une zone
déjà effacée le reste tant qu'elle n'est pas réécrite : **ouvrez les réglages de cette zone et
appuyez une fois sur Enregistrer**. Le journal des événements affiche alors « Réglages de zone envoyés » et « Réglages de zone confirmés sur
la tondeuse » avec tout ce que la zone utilisera réellement.

## 📷 La caméra ne démarre pas

1. **La tondeuse est-elle réveillée ?** Une tondeuse endormie sur sa station ne peut pas alimenter la caméra. Réveillez-la, et essayez
   avec la tondeuse **hors de la station**.
2. **Wi-Fi ou 4G.** Le chemin caméra Wi-Fi gratuit ne fonctionne que lorsque le **Toolkit est sur le même
   réseau que la tondeuse**. Installé ailleurs, la caméra passe toujours par la **4G — données cellulaires**.
   La ligne d'état vous indique laquelle est utilisée.

2b. **VOTRE ROUTEUR DOIT AUTORISER LE MULTICAST.** C'est de loin la cause la plus fréquente de « la caméra Wi-Fi
   ne se connecte jamais, elle bascule toujours en 4G » — et cela ressemble exactement à une caméra en panne, sur le
   Toolkit **et** sur l'application Lymow officielle. La caméra Wi-Fi est une **liaison directe entre votre
   téléphone/PC et la tondeuse**, et les deux se trouvent grâce au **multicast** (mDNS). Si votre routeur
   bloque ou élague le multicast entre appareils sans fil, ils ne peuvent jamais se rencontrer, et l'image ne
   démarre jamais. Vérifiez ces réglages sur votre routeur (les noms varient selon la marque) :

   | Réglage | Valeur à définir |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   Un exemple qui fonctionne (Asus/Asuswrt-Merlin) : *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **Désactiver l'IGMP Snooping casse la caméra
   Wi-Fi** — il doit être activé, avec le routage multicast.

   Assurez-vous aussi que la tondeuse et votre téléphone/PC sont sur le **même réseau** — pas un réseau Invité ou IoT,
   que la plupart des routeurs isolent délibérément de tout le reste.

   Quand cela se produit, rien ne cloche sur votre tondeuse ni sur le Toolkit : **la 4G continue de fonctionner** parce
   qu'elle passe par le cloud au lieu de traverser votre propre réseau.

2c. **Un signal Wi-Fi FAIBLE est un problème différent.** Si le Toolkit affiche *« Signal WiFi trop faible pour la
   vidéo »* avec une mesure inférieure ou égale à **-75 dBm**, aucun réglage du routeur n'y changera rien — le Wi-Fi de la
   tondeuse elle-même est trop faible pour transporter un flux vidéo depuis l'endroit où elle se trouve. Rapprochez la tondeuse, ajoutez
   un point d'accès / répéteur près de la pelouse, ou utilisez la 4G pour la caméra. (La télémétrie et les commandes sont
   minuscules et survivent à une liaison faible bien après l'arrêt de la vidéo.)
3. **Forcer le choix.** Le contrôle **Liaison caméra** (Auto / Wi-Fi / 4G) vous laisse choisir. Si votre
   tondeuse ne fonctionne jamais qu'en cellulaire, réglez sur **4G**. Le choix est par tondeuse et partagé par
   l'onglet Télécommande, la caméra de l'Aperçu et la grille, sur chaque appareil depuis lequel vous vous connectez.
3b. **Une image refusée dit pourquoi.** Quand le Toolkit refuse d'afficher une image WiFi, l'état en donne la
   raison — par exemple que la tondeuse n'a pas encore signalé sa propre adresse et que l'enregistrement cloud pour
   elle est l'adresse d'une autre tondeuse — et il réessaie tout seul dès que la tondeuse répond. Le conseil
   générique « même réseau / multicast » n'apparaît que lorsque rien n'a répondu du tout.
3c. **« Via Toolkit », c'est le relais** (v2.1.8). Hors de chez vous, à travers Home Assistant ou Nabu Casa, ou quand la
   liaison directe ne s'est pas établie, le Toolkit récupère la caméra sur votre réseau domestique et vous la retransmet.
   Si l'état affiche *« WiFi via le Toolkit refusé : … »*, les mots qui suivent sont la raison donnée par le Toolkit — par
   exemple un disque de données plein (le Toolkit indique son espace libre). Un iPhone qui affiche **« Appuyez pour
   lancer l'image en direct »** signifie que le téléphone lui-même a bloqué la lecture automatique (mode Économie d'énergie) :
   touchez l'image. Un PC Windows sur une page `http://` simple lit le relais en WebRTC via le port 8788 de l'ordinateur
   du Toolkit ; *« n'a pas pu joindre le port vidéo de l'ordinateur du Toolkit »* signifie que ce port est bloqué par le
   pare-feu de l'ordinateur du Toolkit (l'installateur Windows l'ouvre ; Docker Desktop a besoin des correspondances
   `8788` du fichier compose).
4. **Il réessaie une fois de lui-même** en 4G, puis dit clairement qu'il n'a pas pu démarrer plutôt que de
   tourner indéfiniment. Un flux qui se coupe en cours de diffusion affiche **« connexion perdue »**.
5. **Sur macOS ou Linux, avant la v1.44.0, la caméra Wi-Fi n'a jamais fonctionné du tout.** Un composant dont elle
   a besoin (ffmpeg) n'était pas installé, elle basculait donc en silence sur la **4G — données cellulaires**, à chaque
   session. La mise à jour corrige cela — et à partir de la v1.50.2, ffmpeg n'est plus utilisé du tout : la caméra Wi-Fi s'appuie sur
   un assistant bien plus léger (go2rtc) que l'installateur configure pour vous, en vous prévenant s'il n'y parvient pas.
6. **Sur macOS, installez avec `sudo`.** Sans cela, le Toolkit s'exécute comme une application d'arrière-plan ordinaire,
   et macOS empêche celles-ci d'atteindre les appareils de votre propre réseau — la caméra échoue avec
   **« No route to host »** alors même que la tondeuse est joignable. Voir
   **[Installer sur macOS](Install-macOS-fr)**.

À partir de la v1.44.0, le Toolkit dit *pourquoi* la caméra a échoué au lieu d'accuser toujours le Wi-Fi — un composant
manquant, une tondeuse injoignable et un flux refusé s'affichent désormais différemment.

Voir **[Onglet Télécommande](Remote-Tab-fr)**.

---

## 🌍 Le code QR n'affiche que mon adresse IP locale

L'écran téléphone affiche `http://192.168.x.x:8787` et le lien d'accès à distance n'apparaît jamais.

Le lien à distance a besoin d'un petit programme d'assistance. Il est inclus sur Windows, Docker et Home Assistant,
et téléchargé lors de l'installation sur **Linux ou macOS** — donc si ce téléchargement ne s'est pas terminé, l'accès
à distance ne pouvait jamais démarrer. Avant la **v1.46.3**, rien ne le signalait, ce qui donnait l'impression que le
lien était simplement lent.

**Mettez à jour vers la v1.46.3 ou plus récente.** Le Toolkit installe l'assistant lui-même au démarrage et chaque fois que vous
réactivez l'accès à distance, vérifie qu'il fonctionne avant de l'utiliser, et l'écran téléphone vous indique désormais
s'il est en cours de téléchargement ou pourquoi il ne peut pas démarrer. Il n'y a rien à installer à la main.

Deux autres points à vérifier : vous devez être **connecté à votre compte Lymow** pour que le lien soit
créé, et l'interrupteur **Accès à distance** (à côté du bouton QR) doit être activé. Tous les détails dans
**[Accès à distance et téléphone](Remote-Access-and-Phone-fr)**.

---

## 🔁 Le repère Accès à distance alterne sans cesse entre Démarrage et Service arrêté

Le repère à côté de l'interrupteur **Accès à distance** alterne toutes les quelques secondes entre ⌛ Démarrage et ❌ Service arrêté — et pourtant l'adresse mower-xxxx s'ouvre toujours sur votre téléphone.

Avant la **v2.5.1-beta**, le relais ne gardait qu'une clé par compte Lymow. Avec deux toolkits connectés au même compte — un add-on Home Assistant et un PC, ou un nouveau PC pendant que l'ancien tourne encore — chacun éjectait l'autre du relais environ toutes les 30 secondes, et votre adresse continuait de fonctionner depuis celui qui la détenait à cet instant. Le toolkit qui clignotait était celui qui se faisait refuser.

**Mettez à jour vers la v2.5.1-beta ou plus récente.** Les deux toolkits restent désormais enregistrés, et le repère dit ce qui se passe réellement : **Clé refusée par le relais — nouvel enregistrement** se répare seul en 30 secondes environ ; **Adresse utilisée par un autre Toolkit de ce compte** signifie que l'autre toolkit détient votre adresse (un seul peut l'avoir à la fois, et celui-ci réessaie toutes les 30 secondes) ; **Relais injoignable** signifie que cet ordinateur ne parvient pas à joindre le serveur relais pour l'instant. Si vous ne vouliez faire tourner qu'un seul toolkit, déconnectez — ou désinstallez — celui que vous n'utilisez plus. Tous les détails dans **[Accès à distance et téléphone](Remote-Access-and-Phone-fr)**.

---

## 🗓️ Une tonte programmée ne s'est pas lancée

Par ordre de probabilité :

1. **Le Toolkit n'était pas en cours d'exécution** — ordinateur éteint, en veille, service arrêté, conteneur à l'arrêt.
   Les programmations se déclenchent depuis *votre ordinateur*. C'est la cause numéro un.
2. **Fuseau horaire** — **Réglages → Fuseau horaire** (sa propre section depuis la v1.45.0) ; les programmations se déclenchent à
   cette heure locale, pas dans le fuseau horaire du navigateur ni de la machine qui héberge le Toolkit.
3. **La tondeuse n'a pas pu démarrer** — sur la station avec une erreur, batterie faible, ou pluie avec « tondre sous la pluie »
   désactivé.
4. **Une tâche enchaînée le même jour** attendait encore la fin de la tonte précédente.
5. **Conflit de connexion** — voir la section ci-dessus.

Le **Journal des événements** dans **[Données avancées](Advanced-Data-Tab-fr)** vous dit de laquelle il s'agissait.

---

## 🌱 La fraîcheur / le calendrier semble faux ou lent

**Ça prend du temps à la première ouverture.** Il lit votre **véritable** historique de tontes depuis le cloud
Lymow, page par page. Il se met en route dès que vous vous connectez et met ensuite les données en cache. Laisser le
Toolkit tourner le maintient à jour.

**Une zone que j'ai tondue est toujours rouge.** La fraîcheur ne crédite que les zones qu'une tonte **terminée** a effectivement
déclaré avoir coupées — elle ne devine jamais. Une tonte interrompue, ou une tonte qui n'a signalé aucune liste de zones,
ne colore rien. C'est voulu : un vert trop optimiste est pire qu'un rouge périmé.

**Tout est vert / tout est rouge.** Vérifiez vos seuils en jours dans
**[Réglages](Settings-Tab-fr)**, et essayez de basculer **Avancé** (qui regroupe toutes les tondeuses du
compte). Si c'est toujours manifestement faux, cela mérite
[un signalement](Reporting-Bugs-and-Security-fr).

---

## 🖌️ Le tracé de la surface tondue a l'air faux

- **Presque rien de tracé, alors que la progression indique 50-60 % ?** C'était un bug, corrigé en
  **v1.45.1** — [mettez à jour](Updating-fr). Avant cela, le Toolkit dessinait le rapport de la tondeuse comme une fine
  trace de points plutôt que les surfaces qu'il décrit, si bien que seules d'étroites bandes se remplissaient et que la
  pelouse ouverte semblait intacte.
- **Le tracé semble bien plus fin qu'avant ?** C'est voulu, depuis la **v1.45.2**. Il était auparavant
  dessiné environ quatre fois trop large — une bande d'environ 1,7 m pour une tondeuse qui coupe 16 pouces — ce qui
  masquait les trous. Il est maintenant dessiné à la vraie largeur de coupe de la tondeuse, de sorte que les bandes manquées et les chevauchements apparaissent
  honnêtement. La surface tondue remplie elle-même est inchangée ; elle vient directement de la tondeuse.
- **Du vert partout sauf quelques taches à l'intérieur d'une zone ?** Ces taches sont correctes — la tondeuse
  signale les endroits qu'elle a dû sauter (obstacles, terrain inaccessible), et le Toolkit les
  affiche au lieu de faire comme si la zone était uniforme.
- **Une zone terminée montre maintenant des trous là où elle passait autrefois en vert uni ?** C'est voulu, depuis la
  **v1.48.2**. Terminer une zone remplissait auparavant toute sa forme, ce qui recouvrait du terrain que la
  tondeuse n'avait jamais atteint. La carte ne montre plus que ce que la tondeuse a déclaré avoir coupé, donc une
  zone terminée peut sembler irrégulière — et là où c'est le cas, la pelouse l'est aussi.
- Il montre la **session de tonte en cours** et **s'efface automatiquement quand une nouvelle tonte démarre** —
  depuis le Toolkit, l'application officielle ou une programmation.
- Le **bouton 🗑️** l'efface définitivement jusqu'à la prochaine tonte ; cet effacement survit aux redémarrages.
- Désactiver l'interrupteur **Tondue** ne fait que le **masquer** — l'enregistrement continue.
- Le tracé n'apparaît que là où la tondeuse tond réellement, donc les passages s'affichent en bleu et les zones interdites
  restent vides. C'est correct, pas un bug.

---

## ⏸️ La tondeuse se met sans arrêt en pause (ou ne se met jamais en pause)

**Elle se met constamment en pause au même endroit.** Cet endroit vous dit quelque chose de réel — consultez
**[Carte de chaleur de liaison et carte de chaleur de précision](RTK-and-Link-Heat-Maps-fr)** pour lui. Si la tondeuse se repère
vraiment bien là grâce à sa caméra, réglez cette zone ou ce passage sur **Seulement sur une coupure totale** ou **Ne jamais mettre en pause
ici** (protection de liaison), ou donnez-lui une limite de précision plus souple. Réglez-le pour *cet endroit*, pas globalement.

**Elle se met en pause dès qu'une tonte démarre, même avec « Ignorer près de la station » réglé.** Corrigé en v1.41. Deux
défauts distincts : le réglage n'était jamais appliqué à la station, et la valeur de la protection de précision n'était jamais
enregistrée, si bien qu'elle repassait à 0 à chaque reconnexion et redémarrage. Mettez à jour, puis vérifiez que la valeur est toujours là
après un redémarrage.

**Elle ne veut pas quitter la station.** Si la station se trouve dans un garage, une grange ou collée à la maison, la
position satellite et la liaison radio sont toutes deux mauvaises à cet endroit précis. Augmentez **Ignorer près de la station** — les deux protections en
ont un, jusqu'à 100 m.

**La tondeuse s'est mise en pause quelques secondes après avoir quitté la station avec « GPS seul » à l'écran, et l'application officielle disait Fixe.** Avant la v2.2.2, la protection de précision ne jugeait que l'indicateur de positionnement de la tondeuse, et cet indicateur affiche GPS seul pendant 5 à 30 secondes après chaque départ alors que le récepteur RTK reste Fixe avec une précision centimétrique. Depuis la v2.2.2, le verdict vient des deux lectures : mettez à jour. Si cela se reproduit, ouvrez les journaux RTK : une ligne avec **Qual. pos.** 1 et **RTK** 2 est ce creux, garanti par le récepteur ; une ligne avec **Position** 0 ou 1 et **RTK** 0 est une vraie perte de position à cet endroit.

**J'ai réglé une limite souple et elle se met quand même en pause.** Sur les versions antérieures à la v1.39, une très mauvaise mesure faisait
que le Toolkit pesait la majeure partie du terrain d'un coup et appliquait la limite la plus stricte trouvée n'importe où, si bien qu'une
limite souple définie pour cet endroit précis ne pouvait jamais s'appliquer. Mettez à jour. Vérifiez aussi que rien qui *chevauche*
cet endroit n'a un réglage plus strict — le plus strict l'emporte toujours.

**Elle ne se met jamais en pause.** Vérifiez que l'interrupteur principal de la protection est activé dans la fenêtre ⚙️, et que le Toolkit
est bien en cours d'exécution — les protections ne fonctionnent que pendant qu'il tourne.

**Pauses aléatoires, les deux gardes RTK désactivées, rien de l'application officielle, Reprendre fonctionne toujours.** C'était la règle de résistance. La tondeuse signale « bloquée – se dégage » chaque fois qu'elle recule et tourne pour passer un obstacle, et toutes les versions antérieures à v2.2.3 la mettaient en pause dès que cet état apparaissait — interrompant une manœuvre que la tondeuse aurait terminée seule — et, avec la reprise automatique désactivée, elle restait ensuite en pause sans code de défaut (donc sans notification de l'application). Les zones à mauvais RTK aggravent les choses : la tondeuse y dévie et patine davantage. Depuis v2.2.3 la règle laisse d'abord à la tondeuse **30 secondes** pour se dégager seule, comme le fait l'application officielle. Mettez à jour, puis ouvrez le journal des événements : chaque ligne **Tonte en pause** dit désormais **qui l'a mise en pause** — le Toolkit (et quelle règle, garde ou bouton), ou « non commandé par le Toolkit », ce qui signifie que la tondeuse s'est arrêtée elle-même ou qu'une autre application l'a fait. Cette ligne est la première chose à lire pour toute pause inattendue.

## 🎮 La télécommande a mis fin à ma tonte

Corrigé en v1.41. Quitter le contrôle manuel annulait auparavant la tonte et en perdait la progression. Il la
**met maintenant en pause** à la place, vous appuyez donc sur **Reprendre** et elle continue.

Depuis v2.2.3 cette pause ne se produit que si la tondeuse était réellement sous télécommande. Les actions stop, retour à la station et annulation de Home Assistant font aussi sortir la tondeuse du mode télécommande par sécurité, et avant v2.2.3 cette étape mettait en pause une tondeuse qui tondait simplement. Le journal des événements indique soit **Télécommande quittée — tonte en pause**, soit **Télécommande quittée — la tonte n'a pas été mise en pause**.

## 🔒 « Update check failed — certificate verify failed »

Corrigé en **v1.48.2**. Si vous êtes sur une version antérieure, vous devrez mettre à jour à la main une fois (récupérez
l'installateur depuis la [dernière version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)) ;
ensuite, les mises à jour intégrées fonctionnent normalement.

Le Toolkit pouvait se connecter, afficher votre tondeuse et fonctionner parfaitement, mais échouer à rechercher ou installer
les mises à jour avec une erreur de certificat — et son propre message suggérait, sans aide aucune, qu'un antivirus ou un proxy
en était responsable. En général, ni l'un ni l'autre. Différentes parties du Toolkit vérifiaient les certificats internet
sur des listes différentes, et la partie qui gère les mises à jour en utilisait une qui est vide sur certaines installations.
Chaque connexion utilise maintenant la même liste vérifiée, **ajoutée à ce que votre ordinateur fait déjà
confiance**, ainsi rien de ce qui fonctionnait avant ne cesse de fonctionner.

Si votre entreprise ou votre antivirus inspecte réellement les connexions sécurisées, son certificat ne figure dans
aucune liste standard. Enregistrez ce certificat dans un fichier et définissez **`LYMOW_CA_BUNDLE`** sur son chemin :

- **Windows :** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"` puis redémarrez
  le service Lymow.
- **Linux/macOS :** ajoutez `LYMOW_CA_BUNDLE=/path/to/root.pem` à l'environnement du service et redémarrez-le.
- **Docker :** `-e LYMOW_CA_BUNDLE=/data/root.pem` avec le fichier placé dans votre dossier `./data` monté.

Si le fichier ne peut pas être lu, le Toolkit le dit au lieu de l'ignorer en silence.

---

## ⚙️ Un réglage ne reste pas

- **Les réglages de carte exigent une tondeuse en veille.** L'angle de coupe, l'espacement, l'ordre de tonte, les tours de bordure et
  compagnie sont écrits dans la carte, et la tondeuse ne doit pas être en train de tondre.
- **Vérifiez la règle par zone.** Rien de sélectionné = **global**. Des zones sélectionnées = seules les valeurs
  qui diffèrent du global deviennent les réglages personnalisés de **ces zones**. Si un réglage semble
  « revenir en arrière », vous regardez peut-être une autre portée que celle que vous avez enregistrée, ou un enregistrement global a choisi
  **Écraser les zones**. Voir **[Réglages de coupe](Cutting-Settings-Explained-fr)**.
- **Les réglages par zone sont stockés sur la tondeuse**, ils tiennent donc que le Toolkit soit
  en cours d'exécution ou non. **Analyse de la configuration de carte** (Réglages → Avancé) liste, pour chaque zone, ce qu'elle stocke
  elle-même et ce avec quoi elle tondra.
- Chaque écriture de carte est **relue et confirmée**. Si elle ne s'est pas appliquée, le Toolkit vous le dit
  au lieu de prétendre avoir réussi.

---

## 🪟 Windows Defender a signalé l'installateur

Le **`.exe`** non signé peut déclencher un faux positif (souvent `Trojan:Script/Wacatac.H!ml`). C'est
une bizarrerie connue de l'apprentissage automatique qui touche les installateurs non signés dans tout le secteur. **Utilisez le `.msi`**
— c'est exactement pour cela qu'il est proposé par défaut. Voir **[Installer sur Windows](Install-Windows-fr)**.

---

## La version affiche 0.0.0

Quelque chose s'est mal passé lors de l'installation ou de la construction du conteneur. Réinstallez depuis la
[dernière version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest), et si
cela persiste, [signalez-le](Reporting-Bugs-and-Security-fr).

---

## Toujours bloqué ?

1. Récupérez votre **version** (en-tête) et une **📋 Copie** du **Journal des événements** depuis
   **[Données avancées](Advanced-Data-Tab-fr)**.
2. Demandez dans le [groupe Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/), ou ouvrez un
   [ticket](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **Ne collez pas** vos identifiants de compte ni vos données brutes de carte/GPS dans un lieu public.
