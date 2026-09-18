🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · **🇫🇷 Français** · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt)

# Accès à distance et votre téléphone

Deux choses différentes, souvent confondues :

1. **Sur votre propre Wi-Fi** — accédez au Toolkit à l'adresse `http://<IP-de-cet-ordinateur>:8787`. Cela fonctionne
   d'emblée, rien ne sort de votre réseau.
2. **Loin de chez vous** — un lien sécurisé gratuit qui fonctionne de n'importe où, **sans compte à
   créer, sans configuration du routeur et sans redirection de port**.

## Sur votre Wi-Fi domestique

Trouvez l'adresse de l'ordinateur qui exécute le Toolkit :

| OS | Comment |
|---|---|
| Windows | `ipconfig` dans PowerShell → **Adresse IPv4** |
| macOS |  → Réglages Système → Wi-Fi → Détails |
| Linux | `hostname -I` ou `ip addr` |
| Home Assistant | l'IP de votre machine Home Assistant |

Puis sur votre téléphone (même Wi-Fi) : `http://<cette-IP>:8787`.

Si la connexion échoue, c'est presque toujours le **pare-feu** de l'hôte — voir
**[Dépannage](Troubleshooting-fr)**.

## Loin de chez vous — le lien permanent

Dans **[Réglages](Settings-Tab-fr)** → téléphone et accès à distance, le Toolkit vous donne un lien qui
fonctionne de n'importe où via internet.

- **Permanent.** L'adresse **reste la même** après un redémarrage de la tondeuse ou du Toolkit. (Dans
  les anciennes versions, l'adresse changeait à chaque redémarrage, ce qui faisait que les codes QR enregistrés cessaient
  de fonctionner. C'est corrigé.)
- **Vérifié avant d'être affiché.** Le Toolkit vérifie que le lien se connecte réellement avant
  d'afficher le code QR — vous ne scannez donc jamais un lien mort.
- **Pas de compte, pas de modification du routeur.** Votre ordinateur appelle *vers l'extérieur* ; aucun port n'est redirigé.
- **Toujours derrière le mot de passe de votre tableau de bord.** Le lien ne supprime pas l'authentification.

## Désactiver l'accès à distance

Certaines personnes préfèrent que le Toolkit ne soit joignable **que** depuis leur propre réseau — par exemple si
vous utilisez déjà un VPN pour rentrer chez vous. Il y a un interrupteur pour cela, juste à côté du bouton **QR** dans la
barre en haut du tableau de bord, intitulé **Accès à distance**. Il est **activé** par défaut.

**Ce que « désactivé » fait réellement.** Il ne se contente pas de masquer le lien — il **coupe le tunnel
d'accès à distance**. L'adresse `mower-xxxx.lymowtk.cc` cesse de fonctionner pour tout le monde, vous compris, et rien de
ce qui vous appartient n'est joignable depuis internet. Le QR du téléphone donne alors votre adresse domestique
(`http://your-ip:8787`) et rien d'autre.

**Un VPN fonctionne toujours.** Avec l'interrupteur désactivé, vous pouvez encore atteindre le Toolkit via un VPN, car un VPN
place votre téléphone sur votre réseau domestique — l'adresse domestique fonctionne tout simplement, sans configuration supplémentaire.

**Vous ne pouvez pas le désactiver pendant que vous êtes loin.** Si vous consultez le tableau de bord *à travers* le lien
d'accès à distance, l'interrupteur est grisé, pour que vous ne coupiez pas accidentellement votre propre connexion. Faites-le depuis
chez vous, ou via votre VPN.

**Le réactiver fonctionne de n'importe où** — le lien d'accès à distance revient de lui-même en quelques secondes.

**Ce que signifie le repère à côté de l'interrupteur.** ✅ le lien distant est actif. ⌛ **Démarrage** — il se connecte. Une ❌ rouge s'accompagne d'une courte raison : **Clé refusée par le relais — nouvel enregistrement** se répare seul en 30 secondes environ. **Adresse utilisée par un autre Toolkit de ce compte** signifie qu'un second toolkit connecté au même compte Lymow — par exemple un add-on Home Assistant et un PC — détient déjà votre adresse ; un seul peut l'avoir à la fois, et celui-ci réessaie toutes les 30 secondes et prend le relais dès que l'autre disparaît. **Récupération de l'adresse auprès d'une ancienne copie de ce Toolkit** signifie qu'un tunnel laissé par la version précédente sur cet ordinateur détenait encore l'adresse et que la nouvelle version la reprend, ce qui prend quelques secondes. **Le relais a refusé cette adresse — réenregistrement** signifie que personne ne répond derrière l'adresse et que le relais ne connaît pas encore la clé de ce Toolkit pour celle-ci ; il se réenregistre tout seul. **Relais injoignable** signifie que cet ordinateur ne parvient pas à joindre le serveur relais pour l'instant. **Service arrêté** signifie que l'accès à distance est désactivé, ou que son assistant ne tourne pas sur cet ordinateur.

**C'est mémorisé.** Le réglage survit aux redémarrages du Toolkit, de la machine et aux mises à jour. Si vous le désactivez, il reste
désactivé jusqu'à ce que vous le réactiviez.

## Ajoutez-le à l'écran d'accueil de votre téléphone

1. Ouvrez le Toolkit sur votre téléphone — scannez le **code QR** dans Réglages, ou saisissez l'adresse.
2. Utilisez la fonction **Sur l'écran d'accueil** de votre navigateur :
   - **iPhone/iPad (Safari) :** bouton Partager → *Sur l'écran d'accueil*
   - **Android (Chrome) :** menu ⋮ → *Ajouter à l'écran d'accueil* / *Installer l'application*
3. Il se comporte désormais comme une icône d'application — plein écran, sans l'interface du navigateur.

Scannez le QR une fois et enregistrez-le. Il continuera de fonctionner.

## 🔒 Sécurité — lisez bien cette partie

Le lien d'accès à distance rend votre tableau de bord joignable **depuis internet**. Il reste
protégé par le mot de passe de votre tableau de bord, mais ce mot de passe est désormais la seule chose entre
internet et une machine équipée de lames.

- **Utilisez un mot de passe de tableau de bord fort et unique.** Pas un que vous utilisez ailleurs.
- **Le réseau local seul ou un VPN est plus sûr.** Si vous n'avez jamais vraiment besoin d'y accéder loin de chez vous, n'activez
  pas le lien à distance. Si un VPN vers votre réseau domestique vous convient, c'est
  l'option la plus sûre de toutes.
- **Désactivez-le quand vous n'en avez pas besoin.** Utilisez l'interrupteur **Accès à distance** à côté du bouton
  QR (voir [ci-dessus](#turning-away-from-home-access-off)) — désactivé, il coupe complètement le tunnel,
  et un VPN vous permet toujours d'entrer.
- **Les mots de passe erronés sont limités.** Cinq connexions échouées bloquent cet appareil pendant 15
  minutes. C'est par appareil, donc quelqu'un qui tâtonne sur votre lien à distance ne peut pas *vous* bloquer.
- **Quiconque possède le lien et votre mot de passe peut piloter votre tondeuse.** Traitez-le en conséquence.

Il n'y a ni compte partagé ni service tiers qui détient vos identifiants Lymow — le
lien ne fait que tunneler vers *votre* Toolkit — mais l'exposition est réelle, alors soignez le mot de passe.

### Le désactiver

Désactivez le lien à distance dans **[Réglages](Settings-Tab-fr)**. Sur Linux et macOS, vous pouvez aussi ne pas
installer l'assistant du tout au moment de l'installation :

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

L'accès en réseau local n'est affecté dans aucun des deux cas.

## En ai-je besoin pour la programmation ?

**Non.** Les programmations se déclenchent depuis l'ordinateur qui exécute le Toolkit, que vous puissiez voir le
tableau de bord ou non. L'accès à distance sert uniquement à ce que *vous* puissiez le consulter et appuyer sur des boutons depuis ailleurs.

## Dépannage

**Le code QR ou le lien n'apparaît pas.**
Il apparaît une fois que vous êtes connecté à votre compte Lymow, et seulement après que le Toolkit a
vérifié que le lien se connecte. Laissez-lui un instant après le démarrage.

Si l'écran du téléphone n'affiche toujours que votre **adresse Wi-Fi domestique** (`http://192.168.x.x:8787`),
lisez ce qui est écrit en dessous — depuis la **v1.46.3**, il vous indique si l'assistant d'accès à distance est
encore en cours de téléchargement ou pourquoi l'accès à distance ne peut pas démarrer.

Cet assistant est inclus sur Windows, Docker et Home Assistant, et téléchargé sur **Linux et
macOS**. Si ce téléchargement ne s'est pas terminé lors de l'installation, l'accès à distance ne pouvait jamais démarrer —
sur les versions antérieures à la v1.46.3, sans aucun message. **Mettez à jour vers la v1.46.3 ou plus récente** : le Toolkit
installe l'assistant lui-même au démarrage et chaque fois que vous réactivez l'accès à distance. Rien à
installer à la main.

Pour vérifier directement, sur la machine du Toolkit :

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` signifie que l'assistant va bien et que le problème est ailleurs ; `missing`, `broken` ou `failed` désigne
l'assistant lui-même. L'installateur écrit aussi ce qu'il a fait dans `vendor/cloudflared/install.log`
dans votre dossier Toolkit.

**Ça fonctionnait, et plus maintenant.**
Vérifiez que le Toolkit est toujours en marche et que la machine a accès à internet. Si votre connexion internet
a été coupée, le lien se rétablit de lui-même dès qu'elle revient.

**Je préférerais ne pas l'utiliser du tout.**
Voir « Le désactiver » ci-dessus — l'accès en réseau local fonctionne toujours très bien.

Plus d'informations dans **[Dépannage](Troubleshooting-fr)**.
