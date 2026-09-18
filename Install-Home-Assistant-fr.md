🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · **🇫🇷 Français** · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt)

# Installer l'application Home Assistant (module complémentaire)

Le tableau de bord complet du toolkit, exécuté comme application Home Assistant. C'est un excellent endroit
pour lui : Home Assistant est toujours allumé, donc la programmation, les protections de sécurité et la capture
de l'historique continuent de fonctionner 24 h/24.

> **Il vous faut Home Assistant OS ou Supervised.** Les applications (modules complémentaires) n'existent pas sur **HA Container**
> ni sur **HA Core** — sur ceux-là, utilisez plutôt le bundle **[Docker](Install-Docker-fr)**. C'est la même
> application.

> ### 📛 Les « modules complémentaires » (add-ons) s'appellent désormais « applications »
> Home Assistant **2026.2** (février 2026) a renommé les **modules complémentaires** (add-ons) en **applications** partout dans
> l'interface. Rien n'a changé dans leur fonctionnement — seulement les libellés. Cette page utilise les nouveaux
> noms, avec les anciens entre parenthèses. Si votre Home Assistant est plus ancien que 2026.2, cherchez
> **Modules complémentaires** et **Boutique des modules complémentaires** partout où vous voyez **Applications** et **Boutique d'applications** ci-dessous.


> **🧪 Bêta v2 :** ajoutez le dépôt bêta `https://github.com/AppGuy77/lymow-toolkit-v2-beta` dans la boutique d'add-ons et
> installez **Lymow Toolkit v2 Beta**. Home Assistant le traite comme un second add-on avec ses propres données : reconnectez-vous
> dedans, et **arrêtez l'add-on v1 pendant que la bêta tourne** (les deux utilisent le réseau hôte sur le port 8787). Pour revenir en arrière,
> arrêtez l'add-on bêta et démarrez celui de la v1 — ses données n'ont jamais été touchées.

## 1. Ajouter le dépôt

1. Dans Home Assistant, allez dans **Paramètres → Applications**, puis choisissez **Installer une application**.
   *(Avant 2026.2 : **Paramètres → Modules complémentaires → Boutique des modules complémentaires**.)*
2. Ouvrez le menu **⋮** (en haut à droite) → **Dépôts**.
3. Collez cette URL et cliquez sur **Ajouter** :

   ```
   https://github.com/AppGuy77/lymow-toolkit-v2-beta
   ```

**Raccourci :** [**ouvrir la boutique d'applications sur votre propre Home Assistant**](https://my.home-assistant.io/redirect/supervisor_store/)
— ce lien détermine tout seul l'adresse de votre instance, donc aucune adresse à saisir. Il
continue aussi de fonctionner quand Home Assistant déplace les choses, ce qui est exactement ce qui s'est passé en
2026.2. Reprenez ensuite à l'étape 2 ci-dessus.

## 2. Installer

Trouvez **Lymow Toolkit** dans la liste de la boutique — actualisez la page s'il n'apparaît pas tout de suite —
et cliquez sur **Installer**.

L'application est **téléchargée prête à l'emploi pour votre machine** (depuis la v2.1.7 elle n'est plus
compilée sur l'appareil), la première installation prend donc une à deux minutes avec une bonne connexion.
Home Assistant supprime l'image de la version précédente à chaque mise à jour. Architectures prises en charge :
`amd64`, `aarch64`, `armv7`.

## 3. Démarrer et ouvrir

Cliquez sur **Démarrer**, puis sur **Ouvrir l'interface web**, et connectez-vous avec votre compte Lymow.

**« Se connecter avec Google »** et **« Se connecter avec Apple »** fonctionnent ici sans aucune configuration
supplémentaire — elles ouvrent un navigateur embarqué directement dans le tableau de bord (l'application intègre
Chromium pour cela), vous vous connectez à Google ou à Apple là, et cela se termine tout seul. Rien à copier ni coller.
Pour Apple, utilisez l'e-mail et le mot de passe de votre compte Apple ainsi que le code à 6 chiffres.
Voyez ensuite **[Premier démarrage et connexion](First-Run-and-Sign-In-fr)**.

> **Sur un système Home Assistant peu puissant** (un Raspberry Pi ancien, une petite VM), la connexion Google ou Apple
> peut être **lente ou difficile** — elle fait tourner un vrai navigateur sur la machine, et une mémoire limitée ou un disque lent
> peuvent la mettre en difficulté. Un ordinateur, un Mac ou une machine plus rapide s'en sort sans peine. Si la connexion Google
> n'apparaît pas sur une petite machine, **connectez-vous plutôt avec votre e-mail et votre mot de passe** — cela n'a besoin d'aucun
> de ce navigateur.

> **Première configuration après la mise à jour vers la v1.50.0** (la version qui a ajouté le panneau de la barre latérale) : si le
> panneau ou les entités de votre tondeuse semblent incorrects juste après la mise à jour, ouvrez la configuration **Home
> Assistant** du Toolkit, choisissez **Effacer les données**, puis à nouveau **Configurer Home Assistant** — et **répétez cela
> deux ou trois fois si nécessaire** jusqu'à ce que tout apparaisse correctement. C'est une stabilisation ponctuelle après le changement
> d'ingress, pas un défaut de votre tondeuse.

## Bon à savoir

- **Deux accès, tous deux actifs.** Depuis la **v1.50.0**, le Toolkit apparaît dans la barre latérale de Home Assistant
  (ingress) : cliquez dessus et il s'ouvre dans HA, avec votre identifiant Home Assistant — pas de port, pas de second
  mot de passe, et cela fonctionne via l'accès à distance Nabu Casa. L'adresse directe ci-dessous continue de fonctionner
  exactement comme avant, et vous en avez encore besoin pour une chose : le lien QR pour téléphone (un téléphone qui le scanne
  n'est pas dans Home Assistant). L'ancienne entité caméra séparée est retirée à partir de la v1.50.2 — la caméra
  en direct vit dans le panneau du Toolkit, et la mise à jour supprime l'ancienne entité pour vous.

- **Port 8787.** L'application tourne sur le réseau de l'hôte Home Assistant lui-même, donc tout appareil de votre
  réseau local peut atteindre `http://<home-assistant-ip>:8787` directement — c'est ce qui fait fonctionner l'accès depuis
  le téléphone sans rien configurer. Vous pouvez changer le port dans l'onglet **Configuration** de l'application. L'image
  de la caméra WiFi destinée à un PC Windows qui navigue sur une page `http://` simple traverse le même réseau sur le
  port **8788** (UDP + TCP) ; il n'y a rien à ouvrir sur Home Assistant OS.
- **Laissez-la démarrée.** *Démarrer au démarrage* est activé par défaut. Les tontes programmées et la récupération
  automatique après erreur s'exécutent depuis l'application : si elle est arrêtée, elles n'ont pas lieu.
- **Vos données sont conservées.** Identifiants, réglages et sauvegardes de carte vivent dans le dossier de données
  persistant de l'application et survivent à chaque mise à jour et reconstruction.
- **Vous voulez aussi des entités ?** Cette application est le tableau de bord du Toolkit. Le Toolkit peut *aussi* publier votre
  tondeuse dans Home Assistant comme un appareil avec environ 70 entités et boutons, et vous construire
  un tableau de bord pour elle — voir **[Votre tondeuse dans Home Assistant](Home-Assistant-Entities-fr)**. Cela
  fonctionne que le Toolkit tourne comme cette application ou sur n'importe quelle autre machine.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** est une autre voie vers des
  entités ; tout cela coexiste, avec une réserve ci-dessous.

> ### ⚠️ Une seule connexion par compte Lymow
> Le cloud Lymow n'autorise **qu'une connexion par compte**. Si l'application officielle sur téléphone, une seconde
> installation du toolkit (disons un NAS *et* cette application) ou une autre intégration est connectée en
> même temps, elles se mettent hors ligne à tour de rôle. Le toolkit le détecte et le dit
> clairement dans l'en-tête (« une autre application utilise ce compte ») plutôt que de se battre pour la
> connexion — mais la solution est de faire tourner **un seul** toolkit et de fermer l'application officielle quand vous
> ne l'utilisez pas. Voir **[Dépannage](Troubleshooting-fr)**.

## Mises à jour automatiques

Home Assistant affiche un bouton **Mettre à jour** sur la page du module complémentaire quand une nouvelle version est disponible, et le
Toolkit affiche un ⚠️ dans son propre en-tête.

Pour mettre à jour sans rien presser, activez **Mise à jour automatique** sur la page du module complémentaire. **Watchdog**,
juste à côté, redémarre le module complémentaire s'il venait à s'arrêter — utile à activer pour une tondeuse sous surveillance.

Les mises à jour des modules complémentaires relèvent du Supervisor, qui sait déjà les faire en toute sécurité, donc le Toolkit
n'essaie pas de se mettre à jour lui-même ici.

## Mettre à jour

Quand une nouvelle version du toolkit est publiée, Home Assistant affiche un bouton **Mettre à jour** sur la
page de l'application. Cliquez dessus — vos identifiants, réglages et sauvegardes sont conservés.

## Désinstaller

La page de l'application → **Désinstaller**. Cela supprime l'application et ses données. Pour cesser aussi de suivre le
dépôt : **⋮ → Dépôts** → retirez l'URL.

## Un problème ?

- **Le toolkit n'apparaît pas dans la boutique** → actualisez la page, puis rechargez le navigateur. Vérifiez
  que l'URL du dépôt a été ajoutée exactement comme ci-dessus.
- **L'installation ou la mise à jour échoue pendant le téléchargement** → une connexion lente ou interrompue
  en est la cause habituelle. Réessayez et consultez le journal de l'application pour l'erreur réelle.
- **Rechercher des mises à jour n'affiche rien, et les pages Stockage ou Journaux de Home Assistant ne
  s'ouvrent pas** → le disque de Home Assistant est probablement plein : sous 2 Go libres, Home Assistant refuse
  les mises à jour de modules. Ouvrez le Toolkit et regardez **Données avancées → Ordinateur du Toolkit**, qui
  affiche l'espace libre sur ce disque. Les versions antérieures à la v2.1.7 laissaient une image par mise à jour ;
  récupérez-les une fois depuis la console Home Assistant (`login`, puis `docker image prune -a -f`), puis
  redémarrez Home Assistant.
- **L'interface web ne s'ouvre pas** → assurez-vous que l'application est **Démarrée**, puis consultez son onglet **Journal**.

Plus de détails dans **[Dépannage](Troubleshooting-fr)**.
