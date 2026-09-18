🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt)

# Etäkäyttö ja puhelimesi

Kaksi eri asiaa, jotka usein sekoitetaan:

1. **Omassa Wi-Fi-verkossasi** — tavoitat Toolkitin osoitteessa `http://<tietokoneen-IP>:8787`. Toimii
   suoraan, mikään ei poistu verkostasi.
2. **Kodin ulkopuolella** — ilmainen suojattu linkki, joka toimii mistä tahansa, **ilman luotavaa tiliä,
   ilman reitittimen asetuksia ja ilman porttiohjausta**.

## Kotisi Wi-Fi-verkossa

Etsi Toolkitia ajavan tietokoneen osoite:

| Käyttöjärjestelmä | Miten |
|---|---|
| Windows | `ipconfig` PowerShellissä → **IPv4-osoite** |
| macOS |  → Järjestelmäasetukset → Wi-Fi → Lisätiedot |
| Linux | `hostname -I` tai `ip addr` |
| Home Assistant | Home Assistant -koneesi IP |

Sitten puhelimessasi (sama Wi-Fi): `http://<kyseinen-IP>:8787`.

Jos yhteyttä ei synny, kyse on lähes aina isäntäkoneen **palomuurista** — katso
**[Vianmääritys](Troubleshooting-fi)**.

## Kodin ulkopuolella — pysyvä linkki

**[Asetukset](Settings-Tab-fi)** → puhelin ja etäkäyttö -kohdassa Toolkit antaa sinulle linkin, joka
toimii mistä tahansa internetin kautta.

- **Pysyvä.** Osoite **pysyy samana** leikkurin tai Toolkitin uudelleenkäynnistyksen jälkeen. (Vanhemmissa
  versioissa osoite vaihtui joka uudelleenkäynnistyksessä, ja juuri se sai tallennetut QR-koodit lakkaamaan
  toimimasta. Se on korjattu.)
- **Varmistettu ennen näyttämistä.** Toolkit tarkistaa, että linkki todella yhdistää, ennen kuin se
  näyttää QR-koodin — joten et koskaan skannaa kuollutta linkkiä.
- **Ei tiliä, ei reititinmuutoksia.** Tietokoneesi soittaa *ulospäin*; mitään ei ohjata portin kautta sisään.
- **Yhä ohjauspaneelin salasanan takana.** Linkki ei poista tunnistautumista.

## Kodin ulkopuolisen käytön kytkeminen pois

Jotkut haluavat mieluummin, että Toolkit on tavoitettavissa **vain** omasta verkostaan — esimerkiksi jos
käytät jo VPN:ää kotiin pääsyyn. Sitä varten on kytkin aivan **QR**-painikkeen vieressä ohjauspaneelin
yläpalkissa, nimeltään **Etäkäyttö**. Se on oletuksena **päällä**.

**Mitä ”pois” oikeasti tekee.** Se ei vain piilota linkkiä — se **sulkee kodin ulkopuolisen tunnelin**.
Osoite `mower-xxxx.lymowtk.cc` lakkaa toimimasta kaikilta, myös sinulta, eikä mikään sinun tietosi ole
tavoitettavissa internetistä. Puhelimen QR antaa tällöin kotiosoitteesi
(`http://your-ip:8787`) eikä mitään muuta.

**VPN toimii silti.** Kytkimen ollessa pois voit yhä tavoittaa Toolkitin VPN:n kautta, koska VPN tuo
puhelimesi kotiverkkoosi — kotiosoite vain toimii, ilman lisäasetuksia.

**Et voi kytkeä sitä pois ollessasi poissa.** Jos katselet ohjauspaneelia etälinkin *kautta*, kytkin on
harmaana, jottet vahingossa katkaise omaa yhteyttäsi. Tee se kotona tai VPN:n kautta.

**Takaisin päälle kytkeminen onnistuu mistä tahansa** — etälinkki palaa itsestään muutamassa sekunnissa.

**Mitä kytkimen vieressä oleva merkki tarkoittaa.** ✅ etälinkki on pystyssä. ⌛ **Käynnistyy** — se muodostaa yhteyttä. Punainen ❌ tulee lyhyen syyn kanssa: **Välityspalvelin hylkäsi avaimen — rekisteröidään uudelleen** korjaantuu itsestään noin 30 sekunnissa. **Osoite on toisen Toolkitin käytössä tällä tilillä** tarkoittaa, että toinen samalle Lymow-tilille kirjautunut Toolkit — esimerkiksi Home Assistant -lisäosa ja PC — pitää osoitettasi jo; vain yksi voi kerrallaan, ja tämä tarkistaa uudelleen 30 sekunnin välein ja ottaa vuoron, kun toinen katoaa. **Otetaan osoite takaisin tämän Toolkitin vanhalta kopiolta** tarkoittaa, että edellisen version tälle tietokoneelle jättämä tunneli piti osoitetta yhä hallussaan ja uusi versio ottaa sen takaisin, mikä kestää muutaman sekunnin. **Välityspalvelin hylkäsi tämän osoitteen — rekisteröidään uudelleen** tarkoittaa, ettei osoitteen takana ole ketään eikä välityspalvelin vielä tunne tämän Toolkitin avainta sille; se rekisteröityy itse uudelleen. **Välityspalvelin ei tavoitettavissa** tarkoittaa, että tämä tietokone ei juuri nyt tavoita välityspalvelinta. **Palvelu ei ole käynnissä** tarkoittaa, että etäkäyttö on pois tai sen apuohjelma ei ole käynnissä tällä tietokoneella.

**Se muistetaan.** Asetus säilyy uudelleenkäynnistysten ja päivitysten yli. Jos kytket sen pois, se pysyy
poissa, kunnes kytket sen takaisin päälle.

## Lisää se puhelimesi aloitusnäyttöön

1. Avaa Toolkit puhelimessasi — skannaa **QR-koodi** Asetuksissa tai kirjoita osoite.
2. Käytä selaimesi **Lisää aloitusnäyttöön** -toimintoa:
   - **iPhone/iPad (Safari):** Jaa-painike → *Lisää aloitusnäyttöön*
   - **Android (Chrome):** ⋮-valikko → *Lisää aloitusnäyttöön* / *Asenna sovellus*
3. Nyt se toimii kuin sovelluskuvake — koko näyttö, ei selaimen reunuksia.

Skannaa QR kerran ja tallenna se. Se toimii jatkossakin.

## 🔒 Turvallisuus — lue tämä osa

Kodin ulkopuolinen linkki tekee ohjauspaneelistasi tavoitettavan **internetistä**. Sitä suojaa yhä
ohjauspaneelin salasanasi, mutta tuo salasana on nyt ainoa asia internetin ja teräkoneen välissä.

- **Käytä vahvaa, ainutlaatuista ohjauspaneelin salasanaa.** Älä sellaista, jota käytät muualla.
- **Pelkkä lähiverkko tai VPN on turvallisempi.** Jos et koskaan oikeasti tarvitse pääsyä kodin ulkopuolelta,
  älä kytke etälinkkiä päälle. Jos VPN kotiverkkoosi tuntuu sinusta luontevalta, se on kaikkein turvallisin
  vaihtoehto.
- **Kytke se pois, kun et tarvitse sitä.** Käytä **Etäkäyttö**-kytkintä QR-painikkeen vieressä
  (katso [yllä](#turning-away-from-home-access-off)) — pois sulkee tunnelin kokonaan, ja VPN päästää
  sinut silti sisään.
- **Väärille salasanoille on nopeusrajoitus.** Viisi epäonnistunutta kirjautumista lukitsee kyseisen laitteen 15
  minuutiksi. Se on laitekohtainen, joten joku, joka arvailee etälinkkiäsi, ei voi lukita *sinua* ulos.
- **Kuka tahansa, jolla on linkki ja salasanasi, voi ajaa leikkuriasi.** Suhtaudu siihen sen mukaisesti.

Ei ole jaettua tiliä eikä kolmannen osapuolen palvelua, joka säilyttäisi Lymow-tunnuksiasi — linkki vain
tunneloi *sinun* Toolkitiisi — mutta altistuminen on todellista, joten tee salasanasta merkityksellinen.

### Kytkeminen pois

Kytke etälinkki pois **[Asetuksissa](Settings-Tab-fi)**. Linuxissa ja macOS:ssä voit myös jättää
apuohjelman kokonaan asentamatta asennuksen yhteydessä:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

Lähiverkkokäyttöön tämä ei kummassakaan tapauksessa vaikuta.

## Tarvitsenko tätä aikataulutukseen?

**En.** Aikataulut laukeavat Toolkitia ajavalta tietokoneelta riippumatta siitä, näetkö ohjauspaneelin.
Etäkäyttö on puhtaasti sitä varten, että *sinä* voit katsoa sitä ja painaa painikkeita muualta.

## Vianmääritys

**QR-koodi tai linkki ei ilmesty.**
Se tulee näkyviin, kun olet kirjautunut Lymow-tilillesi, ja vasta kun Toolkit on varmistanut, että linkki
yhdistää. Anna sille hetki aikaa käynnistyksen jälkeen.

Jos puhelimen näyttö näyttää edelleen vain **kotiverkkosi Wi-Fi-osoitteen** (`http://192.168.x.x:8787`),
lue mitä sen alla lukee — **versiosta v1.46.3** alkaen se kertoo, latautuuko etäkäytön apuohjelma vielä
vai miksi etäkäyttö ei voi käynnistyä.

Tuo apuohjelma sisältyy Windowsiin, Dockeriin ja Home Assistantiin, ja se ladataan **Linuxissa ja
macOS:ssä**. Jos tuo lataus ei valmistunut asennuksen aikana, etäkäyttö ei voinut koskaan käynnistyä —
ennen versiota v1.46.3 ilman mitään viestiä. **Päivitä versioon v1.46.3 tai uudempaan**: Toolkit
asentaa apuohjelman itse käynnistyksen yhteydessä ja aina, kun kytket etäkäytön takaisin päälle. Mitään
ei tarvitse asentaa käsin.

Tarkistaaksesi suoraan, Toolkit-koneella:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` tarkoittaa, että apuohjelma on kunnossa ja ongelma on muualla; `missing`, `broken` tai `failed` on
apuohjelma itse. Asennusohjelma kirjoittaa myös tekemänsä tiedostoon `vendor/cloudflared/install.log`
Toolkit-kansiossasi.

**Se toimi, nyt ei.**
Tarkista, että Toolkit on yhä käynnissä ja koneella on internet. Jos internetyhteytesi katkesi, linkki
muodostuu uudelleen itsestään, kun yhteys palaa.

**En haluaisi käyttää sitä lainkaan.**
Katso ”Kytkeminen pois” yllä — lähiverkkokäyttö toimii silti hyvin.

Lisää kohdassa **[Vianmääritys](Troubleshooting-fi)**.
