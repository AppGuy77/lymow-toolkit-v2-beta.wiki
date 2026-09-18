🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · **🇫🇷 Français** · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt)

# Premier lancement et connexion

Il existe **deux identifiants distincts**, et les confondre est la source de confusion la plus fréquente au premier lancement :

1. **Un mot de passe du tableau de bord** — vous l'inventez au premier lancement. Il protège la page
   web du Toolkit lui-même, car cette page est accessible depuis votre réseau.
2. **Votre compte Lymow** — le même e-mail et mot de passe (ou compte Google ou Apple) que vous utilisez dans
   l'application Lymow officielle. C'est ce qui permet au Toolkit de voir et de piloter votre tondeuse.

## Étape 1 — Ouvrir le tableau de bord

| Où vous l'avez installé | Adresse |
|---|---|
| Windows | `http://localhost:8787` (ou le raccourci du bureau) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787`, ou le lien affiché par `install.sh` |
| Docker | `http://localhost:8787` |
| Home Assistant | **Open Web UI** sur la page du module complémentaire |

Depuis un téléphone ou un autre ordinateur, utilisez `http://<IP-de-cet-ordinateur>:8787`.

## Étape 2 — Définir le mot de passe du tableau de bord

Au premier lancement, il vous demande de créer un mot de passe. Choisissez-en un **solide** — c'est la seule
chose qui sépare votre tondeuse de quiconque peut atteindre cette adresse, et c'est aussi ce qui
protège le lien d'accès à distance si vous l'activez plus tard.

Vous restez ensuite connecté sur ce navigateur ; vous n'avez pas à le retaper sans arrêt.

**Comment il est stocké.** Votre mot de passe n'est jamais enregistré en clair. Il passe par 600 000 itérations de
PBKDF2-HMAC-SHA256 avec un sel aléatoire, et seul ce résultat est conservé — sur votre propre machine, dans un fichier
que l'installateur ne distribue jamais. La mise à niveau depuis une version plus ancienne conserve votre mot de passe existant ; il est
re-sécurisé automatiquement à votre prochaine connexion.

**Verrouillage après mot de passe erroné.** Cinq tentatives échouées verrouillent cet appareil pendant 15 minutes, et l'écran de
connexion décompte les tentatives qu'il vous reste. C'est **par appareil**, volontairement : si quelqu'un se met à
deviner votre lien d'accès à distance, il est verrouillé alors que vous pouvez toujours vous connecter normalement depuis
chez vous. Le verrouillage survit à un redémarrage du Toolkit, il ne peut donc pas être effacé en l'éteignant puis en le rallumant.

**Oublié ?** Utilisez *Mot de passe oublié ?* sur l'écran de connexion — voir [Dépannage](Troubleshooting-fr).
Cela efface le mot de passe du tableau de bord et déconnecte le Toolkit de votre compte Lymow, afin qu'un inconnu ne puisse pas
accéder à votre tondeuse avec seulement un nouveau mot de passe.

## Étape 3 — Se connecter avec votre compte Lymow

Choisissez votre **région** et connectez-vous. La région doit correspondre à celle dans laquelle votre compte Lymow
a été créé :

- **US**
- **Europe**
- **Sydney**
- **Hong Kong**

> **La tondeuse n'apparaît pas ?** Neuf fois sur dix, c'est la mauvaise région. Utilisez **Se déconnecter** dans
> l'en-tête et reconnectez-vous avec une autre région.

### E-mail et mot de passe

Fonctionne partout, sans étape supplémentaire. L'option la plus simple, surtout sur un serveur sans écran.

### Se connecter avec Google

Pris en charge sur Windows, macOS, Linux, Docker et le module complémentaire Home Assistant. La façon dont la connexion se termine
dépend de l'endroit où vous vous trouvez :

- **Sur l'ordinateur qui exécute le Toolkit** — une fenêtre de connexion s'ouvre, vous choisissez votre compte
  Google, et tout se termine tout seul. La fenêtre peut **se fermer d'elle-même** dès que Google
  rend la main ; c'est normal. Revenez à l'onglet du Toolkit et vous êtes connecté.
- **Depuis votre téléphone ou un autre ordinateur** — le navigateur de connexion s'exécute **sur l'ordinateur du
  Toolkit** et est diffusé dans le tableau de bord. Deux choses à prévoir :
  - Le **gestionnaire de mots de passe de votre téléphone ne remplira rien automatiquement**, car le navigateur n'est pas sur votre
    téléphone. Ayez votre mot de passe Google sous la main pour le saisir une fois.
  - Tout le reste se termine tout seul — rien à copier ni à coller.

### Se connecter avec Apple *(v2.5)*

Pour les comptes de l'application Lymow qui sont des comptes Apple. Cela fonctionne partout où la connexion Google
fonctionne — Windows, macOS, Linux, Docker et le module complémentaire Home Assistant — et se termine de la même façon :

- **Sur l'ordinateur qui exécute le Toolkit** — la page de connexion d'Apple s'ouvre dans votre propre navigateur.
  Saisissez l'e-mail et le mot de passe de votre compte Apple, puis le code à 6 chiffres qu'Apple affiche sur votre
  iPhone, iPad ou Mac. L'option **Se connecter avec iPhone** d'Apple est elle aussi disponible ici.
- **Depuis votre téléphone ou un autre ordinateur** — la page de connexion s'exécute **sur l'ordinateur du
  Toolkit** et est diffusée dans le tableau de bord. Connectez-vous avec l'e-mail et le mot de passe de votre compte
  Apple et le code à 6 chiffres ; **Se connecter avec iPhone n'y est pas proposé**, car cette option exige que le
  navigateur soit l'appareil placé à côté de votre iPhone, ce qui n'est pas le cas ici. Le gestionnaire de mots de
  passe de votre téléphone ne remplira rien non plus — ayez le mot de passe sous la main pour le saisir une fois.

### Rester connecté *(v1.49)*

Votre connexion Lymow a une durée de vie fixée par le cloud de Lymow lui-même — environ un mois — et rien dans le
Toolkit ne peut la prolonger. Quand elle expire, le Toolkit affiche **« Votre jeton a expiré, veuillez vous
reconnecter. »** et présente à nouveau cet écran, avec votre e-mail et votre région déjà remplis. Votre tondeuse,
sa carte, vos zones et chaque réglage restent intacts, et votre lien d'accès à distance enregistré continue de
fonctionner, vous pouvez donc vous connecter d'où que vous soyez.

Pour que cela ne se produise plus du tout, cochez **Rester connecté** avant de vous connecter. Le Toolkit se
reconnecte alors de lui-même à partir de là. Pour cela, il enregistre votre mot de passe Lymow sur cet ordinateur ; il vous demande
donc d'abord confirmation et vous indique ce qui le protège à cet endroit :

- **Windows et macOS** le confient à la protection propre au système d'exploitation.
- **Tout le reste, y compris chaque Raspberry Pi**, le lie au matériel de cette machine — une carte SD
  copiée, un dossier copié ou une sauvegarde n'ouvre rien sur une autre machine.

C'est désactivé par défaut. Décochez la case à votre prochaine connexion, ou utilisez **Se déconnecter**, pour supprimer le mot de passe
enregistré. **Les comptes Google et Apple ne peuvent pas l'utiliser** — il n'y a pas de mot de passe à enregistrer, Google et Apple
redemandent donc environ une fois par mois.

Tout ce qu'une personne ayant un accès complet à cet ordinateur peut lire, elle peut le lire pendant qu'il fonctionne ; c'est
vrai de toute application qui se connecte d'elle-même, y compris l'application Lymow officielle. Ce que cela empêche, c'est qu'une copie
de vos fichiers serve à quelque chose ailleurs.

Les particularités de chaque plateforme sont dans son guide d'installation : **[Windows](Install-Windows-fr)** ·
**[macOS](Install-macOS-fr)** · **[Linux](Install-Linux-fr)** · **[Docker](Install-Docker-fr)** ·
**[Home Assistant](Install-Home-Assistant-fr)**.

## Étape 4 — Choisir votre tondeuse

Si votre compte n'a qu'**une seule** tondeuse, le Toolkit s'y connecte automatiquement. Avec plusieurs,
choisissez-la dans l'en-tête — et la prochaine fois, il s'ouvrira sur **la tondeuse utilisée en dernier**.

> **Sécurité multi-tondeuses :** quand vous changez de tondeuse, le Toolkit affiche *« Chargement de la carte
> actuelle de cette tondeuse… »* jusqu'à ce que la carte en direct propre à cette tondeuse soit arrivée. C'est voulu — cela rend
> impossible l'envoi d'une commande basée sur la carte d'une autre tondeuse, ce qui pourrait faire perdre
> sa position à un robot.

## Étape 5 — Le laisser se mettre en route

Le **Calendrier** et la carte de **Fraîcheur** lisent votre *véritable* historique de tonte depuis le cloud Lymow, page
par page, plus le détail de chaque tonte. Le Toolkit commence à préparer les deux dès que vous vous
connectez, ils sont donc généralement prêts quand vous les ouvrez — mais à la première ouverture, ou sur une
connexion lente, attendez-vous à un bref indicateur de chargement. Ensuite, c'est mis en cache, et laisser le Toolkit
en fonctionnement le garde à jour.

## Étape 6 — Le configurer pour un usage réel

Un premier passage raisonnable :

1. **[Réglages](Settings-Tab-fr)** → définissez vos unités (Impérial/Métrique), puis le **Fuseau horaire** (sa propre
   section) — réglez-le sur le fuseau dans lequel se trouve la **tondeuse**. Il régit chaque heure que le Toolkit affiche et
   chaque heure sur laquelle il agit : journaux, calendrier des tontes, programmations, éclairage de nuit et mises à jour automatiques.
2. **[Réglages](Settings-Tab-fr)** → activez les **[protections de sécurité](Safety-Guards-and-Auto-Recovery-fr)**
   que vous souhaitez. C'est la fonction pour laquelle la plupart des gens installent le Toolkit.
3. **[Aperçu](Overview-Tab-fr)** → ouvrez **Réglages de tonte** et vérifiez vos
   **[réglages de coupe](Cutting-Settings-Explained-fr)**.
4. **[Calendrier](Calendar-and-Scheduling-fr)** → mettez en place une programmation.
5. **[Accès à distance et votre téléphone](Remote-Access-and-Phone-fr)** → scannez le QR et ajoutez-le à
   votre écran d'accueil.

## La seule règle à retenir

**Le Toolkit ne fonctionne que pendant qu'il est en marche.** La programmation, la pause automatique de sécurité et la récupération
des erreurs, les cartes de chaleur et la capture de l'historique se passent tous sur *votre ordinateur*, pas sur la tondeuse.
L'onglet du navigateur n'a **pas** besoin d'être ouvert — mais le programme doit tourner. Sur
Windows et Linux, les installateurs le configurent comme un service d'arrière-plan permanent ; sur macOS,
vous laissez `./lymow` tourner ; avec Docker et Home Assistant, c'est le conteneur qui s'en charge.

## Bloqué ?

**[Dépannage](Troubleshooting-fr)** couvre la page inaccessible, la mauvaise région, la tondeuse
absente de la liste et le message « une autre application utilise ce compte ».


## Authentification à deux facteurs au premier lancement

L'écran **Créer un mot de passe de l'application** comporte un interrupteur **Activer l'authentification à deux facteurs** (v1.51.0). Activez-le et la configuration par QR pour votre application d'authentification se lance juste après la définition du mot de passe — voir **[Authentification à deux facteurs](Two-Factor-Authentication-fr)** pour le guide complet, codes de récupération inclus.
