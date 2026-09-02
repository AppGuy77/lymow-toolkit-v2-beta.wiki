🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · **🇫🇷 Français** · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt)

# Signaler des bugs et des problèmes de sécurité

## 🐞 Un bug à signaler, ou une fonctionnalité à demander ?

**[Ouvrez un ticket](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** —
un formulaire vous guide pas à pas.

### Ce qui rend un rapport vraiment corrigeable

1. **Votre version** — affichée dans l'en-tête du tableau de bord.
2. **Votre plateforme** — Windows `.msi`, macOS, Linux, Docker, ou le module complémentaire Home Assistant.
3. **Ce que vous attendiez** et **ce qui s'est passé**, et à peu près quand.
4. **Le Journal des événements.** Allez dans **[Données avancées](Advanced-Data-Tab-fr)** → Journal des événements → **📋 Copier**,
   en couvrant le moment où cela a mal tourné. C'est de loin la chose la plus utile que vous puissiez joindre.
5. Pour les problèmes de RTK, de liaison ou de « passage hors ligne » : un **export du journal RTK** (CSV ou TXT) et le
   **journal des coupures** depuis le ⚙️ de la Chaleur de liaison — voir
   **[Cartes de chaleur RTK et de liaison](RTK-and-Link-Heat-Maps-fr)**.

### ⚠️ Avant de coller quoi que ce soit en public

> **N'incluez jamais :**
> - l'**e-mail ou le mot de passe de votre compte Lymow**
> - des **données brutes de carte ou GPS** — votre carte est la **limite de votre propriété**, et les coordonnées
>   révèlent exactement où vous habitez
> - des captures d'écran montrant votre adresse, votre rue ou des environs identifiables
>
> Le formulaire de ticket comporte une case de confidentialité en guise de rappel. Floutez ou recadrez les captures de carte, et
> décrivez les lieux de façon relative (« le coin du fond, après l'abri ») plutôt que par coordonnées.

Si un mainteneur a besoin de données au niveau des coordonnées pour diagnostiquer quelque chose, il vous les demandera
en privé.

---

## 🔒 Vous avez trouvé une faille de sécurité ?

**Signalez-la en privé. Jamais dans un ticket public.**

👉 **[Signaler une faille](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

Cela ouvre un **avis de sécurité privé** visible uniquement par le mainteneur. Les conditions complètes figurent dans la
**[Politique de sécurité](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)**
du dépôt,
qui couvre :

- **Versions prises en charge** — la dernière version publiée
- **Un objectif d'accusé de réception sous 7 jours**
- **Divulgation coordonnée** — du temps pour corriger avant que les détails ne soient rendus publics
- **Protection juridique** pour la recherche de bonne foi
- **Périmètre** — ce qui compte et ce qui ne compte pas
- **Conseils aux exploitants** — comment faire tourner le Toolkit en toute sécurité

**Merci de ne pas publier d'exploits fonctionnels.** Ce logiciel pilote une machine à lames dans
les jardins des gens ; un exploit public met de vrais utilisateurs en danger avant qu'un correctif ne puisse leur parvenir.

---

## 💬 Juste une question ?

Le **[groupe Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/)** est le bon endroit —
environ 5 400 propriétaires de Lymow, et quelqu'un a généralement déjà rencontré votre problème. Consultez d'abord
**[Dépannage](Troubleshooting-fr)** et la **[FAQ](FAQ-fr)** ; ils couvrent l'essentiel.

---

## 🙏 Les retours particulièrement recherchés

**La récupération après erreur a besoin de données du terrain.** Il existe bien plus de codes d'erreur dans la nature que ce qu'une
seule pelouse peut produire. Si votre tondeuse émet un code et que le Toolkit le gère — bien ou mal —
merci d'indiquer :

- **quel code** (le Journal des événements le nomme en langage clair)
- **ce que le Toolkit a fait** — récupéré, tourné en boucle, abandonné ?
- **ce que vous attendiez**

Ces retours sont ce qui rend **[les protections de sécurité](Safety-Guards-and-Auto-Recovery-fr)** meilleures pour
tout le monde.

---

## Ce pour quoi ce projet ne peut pas vous aider

- **Pannes matérielles, garantie et réparations** → contactez Lymow. Il s'agit d'un projet communautaire
  indépendant, sans aucun lien avec eux.
- **Problèmes de cartographie** (dessiner, diviser, fusionner des zones) → cela se fait dans l'application Lymow
  officielle, en Bluetooth.
- **Bugs du firmware** → le Toolkit rapporte ce que dit la tondeuse ; il ne peut pas changer le comportement
  du firmware.
