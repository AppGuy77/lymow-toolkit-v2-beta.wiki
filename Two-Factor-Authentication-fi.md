🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt)

# Kaksivaiheinen tunnistautuminen

Kaksivaiheinen tunnistautuminen (2FA) on toinen lukko **Toolkitin omassa kirjautumisruudussa**: ohjauspaneelin
avaaminen vaatii sovelluksen salasanan **ja lisäksi 6-numeroisen koodin** puhelimesi todennussovelluksesta. Joku,
joka saa salasanasi tietoonsa, ei silti pääse sisään ilman puhelintasi.

Se on **valinnainen ja oletuksena pois päältä**, ja se suojaa vain Toolkitiä — **Lymow-tilisi
kirjautuminen ei muutu.**

**Mikä tahansa tavallinen todennussovellus käy:** Google Authenticator, Authy, 1Password, Bitwarden,
Microsoft Authenticator tai iPhonen sisäänrakennettu (Asetukset → Salasanat).

---

## Tilanne 1 — Toolkit on jo käytössäsi

1. Avaa **Asetukset → Turvallisuus**.
2. Paina **Ota kaksivaiheinen tunnistautuminen käyttöön**.
3. **Skannaa QR-koodi** todennussovelluksellasi — tai kirjoita *määritysavain* sovellukseen käsin.
4. **Syötä 6-numeroinen koodi**, jonka sovellus nyt näyttää. Kaksivaiheinen tunnistautuminen tulee päälle vasta tämän
   todistuksen jälkeen, joten et voi koskaan lukita itseäsi ulos ottaessasi sen käyttöön.
5. **Tallenna 8 palautuskoodiasi.** Ne näytetään täsmälleen kerran — laita ne salasanojen hallintaohjelmaan tai
   johonkin yhtä turvalliseen paikkaan.

Siitä lähtien kirjautuminen kysyy: salasana → 6-numeroinen koodi.

## Tilanne 2 — täysin uusi asennus

**Luo sovelluksen salasana** -ruudussa näet kytkimen **Ota kaksivaiheinen tunnistautuminen käyttöön**.
Käännä se päälle, aseta salasanasi, ja sama QR-määritys (vaiheet 3–5 yllä) käynnistyy siinä samassa —
ennen kuin näet ohjauspaneelia lainkaan. Jos jätät kytkimen pois päältä, voit aina ottaa sen käyttöön myöhemmin
tilanteen 1 mukaisesti.

---

## Arkikäyttö

- **Muista tämä laite 30 päivää** — rastita se kirjautuessasi omalla tietokoneellasi tai puhelimellasi, niin kyseinen
  selain ohittaa koodin kuukauden ajan. Älä koskaan rastita sitä jaetulla tai julkisella koneella.
- **Puhelin hukassa?** Kirjoita 6-numeroisen koodin sijaan yksi **palautuskoodeistasi**. Jokainen toimii
  täsmälleen kerran. Voit luoda uuden 8 koodin sarjan kohdassa Asetukset → Turvallisuus (mikä mitätöi vanhan sarjan).
- **Muistettu laite katosi tai myytiin?** Asetukset → Turvallisuus → **Unohda muistetut laitteet**
  kirjaa kaikki muistetut selaimet ulos kerralla — jokaiselta kysytään koodi seuraavalla kirjautumisella.
- **Pois päältä kytkeminen** vaatii voimassa olevan koodin (tai palautuskoodin), joten sitä ei voi kytkeä pois
  kuka tahansa, joka kävelee lukitsemattoman ohjauspaneelin ääreen.

## Hyvä tietää

- **Home Assistant -käyttäjiltä ei koskaan kysytä koodia HA:n sisällä** — Home Assistant kirjasi sinut jo
  sisään ennen paneelin avaamista. Suora osoite (`:8787`) säilyttää salasanan ja koodin.
- **Täysin lukittu ulos?** Nykyinen **Unohditko salasanan?** -nollaus toimii edelleen, ja se poistaa
  kaksivaiheisen tunnistautumisen salasanan mukana. Kuten aina, nollaus kirjaa Toolkitin ulos myös Lymow-
  tililtäsi — joten pelkkä nollaus ei koskaan päästä ketään leikkuriin asti.
- Koodit ovat tavallista 6-numeroista / 30 sekunnin tyyppiä (TOTP). Väärät koodit lasketaan samaan
  väsytyshyökkäyssuojan lukitukseen kuin väärät salasanat.
