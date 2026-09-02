🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt)

# Kaheastmeline autentimine

Kaheastmeline autentimine (2FA) on teine lukk **Toolkiti enda sisselogimiskuval**: juhtpaneeli
avamiseks on vaja sinu rakenduse parooli **pluss 6-kohalist koodi** telefonis olevast
autentimisrakendusest. Keegi, kes su parooli teada saab, ei pääse ilma su telefonita ikkagi sisse.

See on **valikuline ja vaikimisi väljas** ning kaitseb ainult Toolkiti — **sinu Lymow konto
sisselogimine jääb muutumatuks.**

**Töötab iga tavaline autentimisrakendus:** Google Authenticator, Authy, 1Password, Bitwarden,
Microsoft Authenticator või iPhone'i sisseehitatud (Settings → Passwords).

---

## Stsenaarium 1 — sa juba kasutad Toolkiti

1. Ava **Seaded → Turvalisus**.
2. Vajuta **Luba kaheastmeline autentimine**.
3. **Skaneeri QR-kood** oma autentimisrakendusega — või tipi *seadistusvõti* käsitsi rakendusse.
4. **Sisesta 6-kohaline kood**, mille rakendus nüüd näitab. Kaheastmeline autentimine lülitub sisse
   alles pärast seda tõestust, nii et sa ei saa end kunagi lukustusse lülitada.
5. **Salvesta oma 8 taastekoodi.** Neid näidatakse täpselt üks kord — pane need paroolihaldurisse või
   kuhugi sama turvalisse kohta.

Sellest hetkest alates küsib sisselogimine: parool → 6-kohaline kood.

## Stsenaarium 2 — täiesti uus paigaldus

Kuval **Loo rakenduse parool** näed lülitit **Luba kaheastmeline autentimine**. Lülita see sisse,
määra oma parool, ja sama QR-seadistus (sammud 3–5 ülal) käivitub kohe seal — enne kui üldse
juhtpaneeli näed. Kui jätad lüliti välja, saad selle alati hiljem stsenaariumi 1 kaudu lubada.

---

## Igapäevaselt

- **Jäta see seade 30 päevaks meelde** — märgi see sisselogimisel oma arvutis või telefonis ja see
  brauser jätab koodi kuuks ajaks vahele. Ära märgi seda kunagi jagatud või avalikus masinas.
- **Kaotasid telefoni?** Tipi 6-kohalise koodi asemel üks oma **taastekoodidest**. Igaüks töötab
  täpselt üks kord. Menüüs Seaded → Turvalisus saad luua uue 8-koodilise komplekti (mis kõrvaldab
  vana komplekti).
- **Meelde jäetud seade läks kaotsi või müüdi?** Seaded → Turvalisus → **Unusta meelde jäetud
  seadmed** logib kõik meelde jäetud brauserid korraga välja — igaühelt küsitakse järgmisel
  sisselogimisel koodi.
- **Väljalülitamiseks** on vaja kehtivat koodi (või taastekoodi), nii et seda ei saa välja lülitada
  keegi, kes astub avatud juhtpaneeli juurde.

## Kasulik teada

- **Home Assistanti kasutajatelt ei küsita HA sees kunagi koodi** — Home Assistant on su juba sisse
  loginud enne, kui paneel avanes. Otseaadress (`:8787`) säilitab oma parooli + koodi.
- **Täiesti välja lukustatud?** Olemasolev **Unustasid parooli?** lähtestus töötab endiselt ja see
  kustutab kaheastmelise autentimise koos parooliga. Nagu alati, logib lähtestus Toolkiti ka sinu
  Lymow kontolt välja — nii et üksnes lähtestus ei lase kellelgi kunagi niidukini jõuda.
- Koodid on tavalist 6-kohalist / 30-sekundilist tüüpi (TOTP). Valed koodid loevad sama
  jõurünnaku-lukustuse arvestusse nagu valed paroolid.
