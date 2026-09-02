🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · **🇫🇷 Français** · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt)

# Authentification à deux facteurs

L'authentification à deux facteurs (2FA) est un second verrou sur **l'écran de connexion du Toolkit lui-même** : déverrouiller le tableau de bord
demande votre mot de passe de l'application **plus un code à 6 chiffres** provenant d'une application d'authentification sur votre téléphone. Quelqu'un
qui découvre votre mot de passe ne peut toujours pas entrer sans votre téléphone.

Elle est **facultative et désactivée par défaut**, et ne protège que le Toolkit — **la connexion à votre compte
Lymow reste inchangée.**

**Toute application d'authentification standard fonctionne :** Google Authenticator, Authy, 1Password, Bitwarden,
Microsoft Authenticator, ou celle intégrée à l'iPhone (Réglages → Mots de passe).

---

## Scénario 1 — vous utilisez déjà le Toolkit

1. Ouvrez **Réglages → Sécurité**.
2. Appuyez sur **Activer l'authentification à deux facteurs**.
3. **Scannez le code QR** avec votre application d'authentification — ou saisissez la *clé de configuration* à la main dans l'application.
4. **Saisissez le code à 6 chiffres** que l'application affiche maintenant. L'authentification à deux facteurs ne s'active qu'après cette preuve, vous
   ne pouvez donc jamais l'activer et vous retrouver enfermé dehors.
5. **Conservez vos 8 codes de récupération.** Ils ne sont affichés qu'une seule fois — mettez-les dans un gestionnaire de mots de passe ou
   dans un endroit tout aussi sûr.

À partir de là, la connexion demande : mot de passe → code à 6 chiffres.

## Scénario 2 — une toute nouvelle installation

Sur l'écran **Créer un mot de passe de l'application**, vous verrez un interrupteur **Activer l'authentification à deux facteurs**.
Activez-le, définissez votre mot de passe, et la même configuration par code QR (étapes 3 à 5 ci-dessus) se déroule directement là —
avant même que vous ne voyiez le tableau de bord. Si vous laissez l'interrupteur désactivé, vous pourrez toujours l'activer plus tard
via le scénario 1.

---

## Au quotidien

- **Mémoriser cet appareil pendant 30 jours** — cochez-le à la connexion sur votre propre ordinateur ou téléphone et ce
  navigateur se passera du code pendant un mois. Ne le cochez jamais sur une machine partagée ou publique.
- **Téléphone perdu ?** Saisissez l'un de vos **codes de récupération** à la place du code à 6 chiffres. Chacun fonctionne
  exactement une fois. Vous pouvez générer un nouveau jeu de 8 codes dans Réglages → Sécurité (ce qui retire l'ancien jeu).
- **Un appareil mémorisé a été perdu ou vendu ?** Réglages → Sécurité → **Oublier les appareils mémorisés**
  déconnecte d'un coup tous les navigateurs mémorisés — chacun se verra redemander un code à sa prochaine connexion.
- **La désactiver** exige un code actuel (ou un code de récupération), elle ne peut donc pas être désactivée par
  quelqu'un qui passerait devant un tableau de bord déverrouillé.

## Bon à savoir

- **Les utilisateurs de Home Assistant ne se voient jamais demander de code dans HA** — Home Assistant vous a déjà
  connecté avant l'ouverture du panneau. L'adresse directe (`:8787`) conserve son mot de passe + code.
- **Complètement bloqué dehors ?** La réinitialisation existante **Mot de passe oublié ?** fonctionne toujours, et elle efface
  l'authentification à deux facteurs en même temps que le mot de passe. Comme toujours, une réinitialisation déconnecte aussi le Toolkit de votre compte
  Lymow — une réinitialisation seule ne permet donc jamais à quiconque d'atteindre la tondeuse.
- Les codes sont du type standard 6 chiffres / 30 secondes (TOTP). Les codes erronés comptent dans le même
  verrouillage anti-force brute que les mots de passe erronés.
