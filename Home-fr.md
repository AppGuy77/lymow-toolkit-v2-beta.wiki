🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · **🇫🇷 Français** · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt)

# Wiki Lymow Toolkit v2 Bêta

Un tableau de bord compagnon gratuit pour la tondeuse robot **Lymow One**. Vous l'exécutez sur votre
propre ordinateur, vous vous connectez avec **votre propre compte Lymow**, et il pilote votre vraie tondeuse —
en plus de faire un tas de choses dont l'application officielle est incapable : une vraie programmation,
un calendrier de l'historique des tontes, une carte de fraîcheur par zone, des cartes de chaleur RTK et
de liaison radio, et des protections de sécurité qui mettent la tondeuse en pause et la remettent en route
toutes seules.

> **Projet communautaire indépendant — ni affilié à, ni approuvé, ni pris en charge par Lymow.**
> « Lymow » et « Lymow One » ne sont utilisés que pour décrire les appareils compatibles.

> **🧪 Ceci est la BÊTA v2 — mode flotte.** Recommandée pour l'instant aux personnes ayant **deux tondeuses ou plus**. Lisez
> d'abord **[Bêta](Beta-fr)** : ce qui change sur votre machine, comment revenir en arrière, comment signaler un problème. La Toolkit
> stable est à https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

**[⬇️ Télécharger la dernière bêta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**

---

## ⚠️ Avant de commencer

Ce logiciel pilote une **vraie machine équipée de lames en rotation**, et il est fourni **sans aucune
garantie**. Merci de lire **[Sécurité et avertissement](Safety-and-Disclaimer-fr)** — c'est court.

---

## Opérationnel en 5 minutes

1. **Installez-le** — choisissez votre plateforme ci-dessous.
2. **Ouvrez le tableau de bord** dans un navigateur, en général `http://localhost:8787` (ou
   `http://<IP-de-cet-ordinateur>:8787` depuis votre téléphone).
3. **Définissez un mot de passe pour le tableau de bord**, puis **connectez-vous avec votre compte Lymow** —
   les mêmes e-mail et mot de passe (ou compte Google) que dans l'application Lymow officielle.
4. **Laissez-le tourner.** La programmation, les protections de sécurité et la capture de l'historique
   s'exécutent toutes *depuis votre ordinateur*. L'onglet du navigateur n'a **pas** besoin de rester ouvert —
   mais le programme, lui, doit rester en marche. Chaque installateur peut le configurer comme service
   d'arrière-plan permanent.

Guide complet : **[Premier démarrage et connexion](First-Run-and-Sign-In-fr)**

---

## Guides d'installation

| Plateforme | Guide | Ce que vous téléchargez |
|---|---|---|
| 🪟 **Windows 10/11** | **[Installer sur Windows](Install-Windows-fr)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel ou Apple Silicon) | **[Installer sur macOS](Install-macOS-fr)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Installer sur Linux](Install-Linux-fr)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (tout OS, NAS, Pi) | **[Installer avec Docker](Install-Docker-fr)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[Installer l'application HA (module complémentaire)](Install-Home-Assistant-fr)** | Dépôt de la boutique d'applications |

Voir aussi : **[Mise à jour](Updating-fr)** · **[Désinstallation](Uninstalling-fr)**

---

## Mode flotte (v2)

Faire fonctionner deux tondeuses ou plus comme une seule : **[Mode flotte](Fleet-Mode-fr)** — emplacements, carte de flotte, commandes de flotte, onglets par tondeuse, calendrier de flotte, grille des caméras et diffusion des réglages.

## Utilisation — les cinq onglets

Le tableau de bord comporte cinq onglets. Chacun a sa propre page ici :

| Onglet | Ce qu'on y trouve |
|---|---|
| 📊 **[Aperçu](Overview-Tab-fr)** | État en direct, la carte, les calques et les commandes Tondre / Pause / Station |
| 📷 **[Télécommande](Remote-Tab-fr)** | Caméra en direct, pilotage manuel, rotation des lames, LED, 4G activée/désactivée |
| 🗓️ **[Calendrier et programmation](Calendar-and-Scheduling-fr)** | Calendrier de l'historique des tontes, fraîcheur et programmation |
| 📜 **[Données avancées](Advanced-Data-Tab-fr)** | Journal des événements, diagnostics, journaux RTK, exports |
| ⚙️ **[Réglages](Settings-Tab-fr)** | Protections de sécurité, sauvegardes de carte, compte, éclairage de nuit, **fuseau horaire**, unités, accès à distance |

## Pour aller plus loin

- **[Les réglages de coupe expliqués](Cutting-Settings-Explained-fr)** — hauteur, vitesse, motif, ordre de
  tonte, espacement, et la seule règle qui décide si un réglage est par zone ou global.
- **[Cartes, zones et sauvegardes](Maps-Zones-and-Backups-fr)** — renommer les zones, tondre sur deux cartes,
  sauvegarder et restaurer, copier une carte vers une seconde tondeuse.
- **[Cartes de chaleur RTK et de liaison](RTK-and-Link-Heat-Maps-fr)** — repérer les zones mortes, placer votre
  station de base RTK et détecter automatiquement les coupures aléatoires.
- **[Protections de sécurité et récupération automatique](Safety-Guards-and-Auto-Recovery-fr)** — ce qui met la
  tondeuse en pause, ce qui efface les erreurs pour vous, et ce qu'elles refusent délibérément de faire.
- **[Accès à distance et votre téléphone](Remote-Access-and-Phone-fr)** — le lien permanent, le code QR,
  et comment l'ajouter à votre écran d'accueil comme une application.

## 📖 Glossaire intégré

Chaque terme de l'application est défini **dans l'application elle-même** — touchez **📖** à côté du numéro de
version. Il est classé par onglet, consultable par recherche, développe chaque abréviation, explique ce que font les
options de chaque réglage et couvre les 113 codes d'erreur et d'avertissement de la tondeuse. Il s'ouvre sur
l'onglet que vous êtes en train de consulter.

## Quand quelque chose ne va pas

- **[Dépannage](Troubleshooting-fr)** — commencez ici.
- **[FAQ](FAQ-fr)** — les questions qui reviennent le plus souvent.
- **[Signaler des bugs et des problèmes de sécurité](Reporting-Bugs-and-Security-fr)** — comment signaler,
  et ce qu'il ne faut jamais coller en public.
- **[Historique des versions](Release-History)** — ce qui a changé, du plus récent au plus ancien.

---

## ☕ Dons

Si le Toolkit vous est utile, vous pouvez soutenir son développement sur
**<https://ko-fi.com/lymow_toolkit>**.

Il est gratuit et le restera toujours — les dons sont appréciés, jamais attendus.

## Communauté

👉 **Groupe Facebook :** https://www.facebook.com/share/g/1Jc7YfPStf/

Questions, idées de fonctionnalités et « ça vous est arrivé aussi ? » ont tous leur place là-bas. Les rapports
de bugs sont plus utiles sous forme d'[issues](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).

## Remerciements

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — l'intégration Home Assistant
pour la Lymow One, et la référence qui fait autorité pour le protocole de l'appareil sur lequel ce projet
repose. Un immense merci à ce projet et à ses auteurs.
