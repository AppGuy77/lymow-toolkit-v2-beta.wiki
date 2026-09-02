🌐 [🇬🇧 English](Two-Factor-Authentication) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt)

# Tweestapsverificatie

Tweestapsverificatie (2FA) is een tweede slot op het **eigen inlogscherm van de Toolkit**: het dashboard ontgrendelen
vereist je app-wachtwoord **plus een 6-cijferige code** uit een authenticator-app op je telefoon. Iemand
die je wachtwoord te weten komt, komt zonder je telefoon nog steeds niet binnen.

Het is **optioneel en staat standaard uit**, en het beschermt alleen de Toolkit — **het inloggen op je Lymow-account
verandert niet.**

**Elke standaard authenticator-app werkt:** Google Authenticator, Authy, 1Password, Bitwarden,
Microsoft Authenticator of de ingebouwde van de iPhone (Instellingen → Wachtwoorden).

---

## Scenario 1 — je gebruikt de Toolkit al

1. Open **Instellingen → Beveiliging**.
2. Druk op **Tweestapsverificatie inschakelen**.
3. **Scan de QR-code** met je authenticator-app — of typ de *instelsleutel* met de hand in de app.
4. **Voer de 6-cijferige code in** die de app nu toont. Tweestapsverificatie gaat pas aan na dit bewijs, dus je
   kunt jezelf nooit buitensluiten door hem in te schakelen.
5. **Bewaar je 8 herstelcodes.** Ze worden precies één keer getoond — zet ze in een wachtwoordmanager of
   op een even veilige plek.

Vanaf dan vraagt het inloggen: wachtwoord → 6-cijferige code.

## Scenario 2 — een gloednieuwe installatie

Op het scherm **Maak een app-wachtwoord** zie je een schakelaar **Tweestapsverificatie inschakelen**.
Zet hem aan, stel je wachtwoord in, en dezelfde QR-instelling (stappen 3–5 hierboven) verloopt meteen daar —
nog voordat je het dashboard ooit ziet. Laat je de schakelaar uit, dan kun je het altijd later inschakelen
via Scenario 1.

---

## In het dagelijks gebruik

- **Dit apparaat 30 dagen onthouden** — vink het bij het inloggen aan op je eigen computer of telefoon en die
  browser slaat de code een maand lang over. Vink het nooit aan op een gedeelde of openbare computer.
- **Telefoon kwijt?** Typ een van je **herstelcodes** in plaats van de 6-cijferige code. Elke code werkt
  precies één keer. Je kunt een nieuwe set van 8 aanmaken in Instellingen → Beveiliging (waarmee de oude set vervalt).
- **Een onthouden apparaat kwijt of verkocht?** Instellingen → Beveiliging → **Onthouden apparaten vergeten**
  logt alle onthouden browsers in één keer uit — elk wordt bij de volgende keer inloggen om een code gevraagd.
- **Uitzetten** vereist een actuele code (of een herstelcode), zodat het niet kan worden uitgeschakeld door
  iemand die naar een ontgrendeld dashboard toeloopt.

## Goed om te weten

- **Home Assistant-gebruikers wordt binnen HA nooit om een code gevraagd** — Home Assistant heeft je al
  ingelogd voordat het paneel openging. Het directe adres (`:8787`) houdt zijn wachtwoord + code.
- **Helemaal buitengesloten?** De bestaande reset via **Wachtwoord vergeten?** werkt nog steeds, en die wist
  de tweestapsverificatie samen met het wachtwoord. Zoals altijd logt een reset de Toolkit ook uit bij je Lymow-account
  — dus met alleen een reset komt niemand ooit bij de maaier.
- Codes zijn van het standaard 6-cijferige / 30-seconden type (TOTP). Verkeerde codes tellen mee voor dezelfde
  brute-force-blokkering als verkeerde wachtwoorden.
