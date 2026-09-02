🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt)

# Totrinsbekræftelse

Totrinsbekræftelse (2FA) er en ekstra lås på **Toolkittets egen login-skærm**: at låse dashboardet op
kræver din app-adgangskode **plus en 6-cifret kode** fra en autentificeringsapp på din telefon. En,
der får fat i din adgangskode, kan stadig ikke komme ind uden din telefon.

Den er **valgfri og slået fra som standard**, og den beskytter kun Toolkittet — **dit Lymow-konto-login
er uændret.**

**Enhver almindelig autentificeringsapp virker:** Google Authenticator, Authy, 1Password, Bitwarden,
Microsoft Authenticator eller iPhonens indbyggede (Indstillinger → Adgangskoder).

---

## Scenarie 1 — du kører allerede Toolkittet

1. Åbn **Indstillinger → Sikkerhed**.
2. Tryk på **Slå totrinsbekræftelse til**.
3. **Scan QR-koden** med din autentificeringsapp — eller skriv *opsætningsnøglen* ind i appen manuelt.
4. **Indtast den 6-cifrede kode**, som appen nu viser. Totrinsbekræftelse slås først til efter dette bevis, så du
   kan aldrig slå den til og låse dig selv ude.
5. **Gem dine 8 gendannelseskoder.** De vises præcis én gang — læg dem i en adgangskodeadministrator eller
   et lige så sikkert sted.

Fra da af spørger login: adgangskode → 6-cifret kode.

## Scenarie 2 — en helt ny installation

På skærmen **Opret en app-adgangskode** ser du en kontakt **Slå totrinsbekræftelse til**.
Slå den til, sæt din adgangskode, og den samme QR-opsætning (trin 3–5 ovenfor) kører lige der —
før du overhovedet ser dashboardet. Lader du kontakten være slået fra, kan du altid slå den til senere
via Scenarie 1.

---

## I det daglige

- **Husk denne enhed i 30 dage** — sæt flueben ved login på din egen computer eller telefon, så springer den
  browser koden over i en måned. Sæt aldrig flueben på en delt eller offentlig maskine.
- **Mistet din telefon?** Skriv en af dine **gendannelseskoder** i stedet for den 6-cifrede kode. Hver virker
  præcis én gang. Du kan lave et nyt sæt på 8 i Indstillinger → Sikkerhed (hvilket ugyldiggør det gamle sæt).
- **Er en husket enhed mistet eller solgt?** Indstillinger → Sikkerhed → **Glem huskede enheder**
  logger alle huskede browsere ud på én gang — hver af dem bliver bedt om en kode ved næste login.
- **At slå den fra** kræver en aktuel kode (eller en gendannelseskode), så den kan ikke slås fra af
  en, der går hen til et ulåst dashboard.

## Godt at vide

- **Home Assistant-brugere bliver aldrig bedt om en kode inde i HA** — Home Assistant har allerede logget
  dig ind, før panelet åbnede. Den direkte adresse (`:8787`) beholder sin adgangskode + kode.
- **Helt låst ude?** Den eksisterende nulstilling **Glemt adgangskode?** virker stadig, og den rydder
  totrinsbekræftelsen sammen med adgangskoden. Som altid logger en nulstilling også Toolkittet ud af din Lymow-konto
  — så en nulstilling alene giver aldrig nogen adgang til plæneklipperen.
- Koderne er af den almindelige 6-cifrede/30-sekunders type (TOTP). Forkerte koder tæller med i den samme
  brute-force-udelukkelse som forkerte adgangskoder.
