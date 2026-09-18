🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt)

# Vianmääritys

Aloita tästä. Useimmat ongelmat kuuluvat johonkin näistä luokista.

---

## Kartta näyttää väärältä tai leikkurini puuttuu siitä

**Ennen versiota v1.49.1**, jos leikkurisi oma kartta ei ollut vielä saapunut, Toolkit saattoi piirtää **aiemmin
tallentamasi varmuuskopion** — joskus kuukausia vanhan — ilman mitään merkintää siitä. Näin ei enää käy:
varmuuskopioita käytetään vain palauttamiseen. Jos karttaa ei voida näyttää, Toolkit kertoo nyt syyn
(lepotila, uudelleenyhdistäminen, toinen sovellus pitää tilisi pilviyhteyttä tai vanhentunut kirjautuminen),
ja kun se näyttää Lymow-tilisi kopion, se kertoo, kuinka vanha tuo kopio on.

**Puuttuva leikkurikuvake** muuten oikealla kartalla oli erillinen vika, joka myös korjattiin versiossa v1.49.1:
karttansa origopisteeseen pysäköity leikkuri ilmoitti sijaintinsa tavalla, jonka kartta hylkäsi. Jos kuvake
puuttuu yhä päivityksen jälkeen, kartta sanoo nyt, ettei sijaintia ole ilmoitettu — jotkin
leikkurit ilmoittavat sen vain leikatessaan.

## ”Refresh Token has expired” / Toolkit näyttää yhdistetyltä, mutta mikään ei toimi

Lymow-kirjautumisesi vanheni. Lymow'n pilvi antaa jokaiselle kirjautumiselle noin kuukauden voimassaoloajan, eikä
mikään täällä voi pidentää sitä.

**Versiosta v1.49** alkaen Toolkit sanoo sen ja näyttää kirjautumisruudun itse, sähköpostisi ja
alueesi valmiiksi täytettyinä — kirjaudu sisään, ja se siitä. Rastita samalla **Pysy kirjautuneena**, niin se
ei kysy enää uudelleen ([miten se on suojattu](First-Run-and-Sign-In-fi)).

**Versiossa v1.48.2 ja aiemmissa** sillä ei ollut keinoa kertoa sitä: leikkuriluettelo epäonnistui, painikkeet eivät tehneet mitään,
ja korjaus oli **Kirjaudu ulos** (oikea yläkulma) ja kirjautua takaisin sisään — ainoa toiminto, joka tyhjensi tallennetun
kirjautumisen.

Mihinkään leikkurissa tämä ei vaikuta, ja tallennettu kodin ulkopuolinen linkkisi toimii edelleen, joten voit kirjautua
sisään mistä tahansa.

## 🌐 En saa ohjauspaneelia auki lainkaan

**1. Onko se oikeasti käynnissä?**

| Alusta | Tarkistus |
|---|---|
| Windows | `Get-Service LymowToolkit` PowerShellissä — tai käytä **Lymow Tray** -kuvaketta |
| Linux | `sudo systemctl status lymow` |
| macOS | onko `./lymow`-Pääte-ikkuna yhä auki? |
| Docker | `docker compose ps` ja `docker compose logs --tail 50` |
| Home Assistant | lisäosan sivulla on luettava **Käynnistetty** |

**2. Tavoittaako isäntäkone itse sen?**

```bash
curl -v http://localhost:8787
```

- **Toimii paikallisesti, epäonnistuu muista laitteista** → palomuuri tai väärä IP → osio alempana.
- **Epäonnistuu myös paikallisesti** → tarkista lokit:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / lisäosan **Loki**-välilehti
  - Etsi riviä `Uvicorn running on http://0.0.0.0:8787` — jos se puuttuu, se ei koskaan
    käynnistynyt, ja sen yläpuolella oleva virhe kertoo syyn.

**3. Käytätkö Dockeria, ja se toimii `localhost`-osoitteessa mutta puhelimesta yhteys evätään?**
Käytät lähes varmasti väärää compose-tiedostoa. Linux/NAS/Pi käyttävät tiedostoa `docker-compose.yml`;
macOS/Windows Docker Desktop käyttävät tiedostoa `docker-compose.desktop.yml`. Katso
**[Asennus Dockerilla](Install-Docker-fi)**.

---

## 📱 Toimii tietokoneella, ei puhelimestani

1. **Oikea osoite?** Käytä tietokoneen **lähiverkon IP-osoitetta**, ei `localhost`-osoitetta:
   `ipconfig` (Windows) · `hostname -I` (Linux) · Järjestelmäasetukset → Wi-Fi → Lisätiedot (macOS).
2. **Sama WiFi?** Puhelimet vaihtavat mielellään huomaamatta mobiiliverkkoon tai vierasverkkoon, joka on
   eristetty muusta lähiverkosta.
3. **Palomuuri** — tavallisin syyllinen:
   - **Linux:** `sudo ufw status verbose`; jos porttia 8787 ei ole sallittu:
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows:** hyväksy Dockerin/Windowsin kehote, tai järjestelmänvalvojana avatussa PowerShellissä:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (`.msi`-asennusohjelma lisää nämä säännöt puolestasi — jos poistit ne, tämä palauttaa ne.
     8788 välittää WiFi-kameran kuvan verkkosi muiden tietokoneiden selaimille.)
   - **macOS:** Järjestelmäasetukset → Verkko → Palomuuri → salli saapuvat yhteydet.

---

## 🔑 Kirjautumisongelmat

**Leikkurini ei näy luettelossa.**
Yhdeksän kertaa kymmenestä syy on **väärä alue**. Käytä yläpalkin **Kirjaudu ulos** -painiketta ja kirjaudu sitten
uudelleen valiten **US**, **Eurooppa**, **Sydney** tai **Hongkong** — se, jolle Lymow-tilisi
luotiin.

**Kirjaudu Googlella tai Applella ei valmistu.**
- Katsotko **puhelimesta tai toisesta tietokoneesta**? Kirjautumisselain toimii **Toolkit-
  tietokoneella**, joten puhelimesi salasanojen hallinta ei voi täyttää kenttiä — kirjoita salasana kerran.
- **Apple puhelimesta tai toisesta tietokoneesta:** käytä Apple-tilisi sähköpostia ja salasanaa sekä
  6-numeroista koodia. Applen **Kirjaudu sisään iPhonella** -vaihtoehto on tarjolla vain, kun kirjaudut
  itse Toolkit-tietokoneella.
- Kirjautumisikkunan **sulkeutuminen itsestään** on normaalia. Palaa Toolkitin välilehdelle; olet
  yleensä jo kirjautunut sisään.
- **Näytöttömällä Linux-palvelimella** kirjautuminen käyttää koneen omaa Chromiumia. Jos sitä ei voitu asentaa,
  käytä sen sijaan **sähköpostia/salasanaa** — se ei tarvitse mitään tästä.
- Katso **[Ensimmäinen käyttökerta ja kirjautuminen](First-Run-and-Sign-In-fi)**.

**Unohdin ohjauspaneelin salasanani.**
Käytä lukitusruudun **Unohditko salasanan?** -linkkiä. Se tyhjentää salasanan, jotta voit asettaa uuden, ja
turvallisuuden vuoksi se kirjaa Toolkitin myös ulos Lymow-tilistäsi — jotta kukaan ei pääse leikkuriisi pelkällä
uudella salasanalla. Kirjaudut sen jälkeen uudelleen Lymow'hon; karttasi, varmuuskopiosi ja asetuksesi säilyvät.

Kunnes kirjaudut takaisin Lymow'hon, aikataulutetut leikkuut ja turvavahdit ovat pysähdyksissä.

---

## 🔌 ”Toinen sovellus käyttää tätä tiliä” / yhteys katkeilee jatkuvasti

**Lymow-pilvi sallii yhden yhteyden tiliä kohden.** Jos virallinen puhelinsovellus, toinen
Toolkit-asennus (vaikkapa NAS *ja* Home Assistant -lisäosa) tai jokin muu integraatio on kirjautuneena
samaan aikaan, ne potkivat toisiaan vuorotellen pois yhteydestä.

Toolkit huomaa tämän ja käsittelee sen sulavasti — se sanoo sen yläpalkissa, hellittää
sen sijaan, että taistelisi yhteydestä, ja kirjaa jokaisen katkoksen **Tapahtumalokiin**. Komennot,
kuten valon kytkin, kestävät lyhyen katkoksen epäonnistumisen sijaan.

**Ratkaisu:** aja **yhtä** Toolkit-instanssia ja sulje virallinen Lymow-sovellus, kun et
aktiivisesti käytä sitä.

Yläpalkki erottaa myös tilan **”yhdistetään uudelleen…”** terveestä valmiustilan yhteydestä, joten
näet eron todellisen ongelman ja hiljaisen hetken välillä.

---

## 🎯 Alue leikataan väärällä kuviolla tai asetuksilla

Ennen versiota v1.50.3 leikkuun aloittaminen saattoi huomaamatta pyyhkiä osan alueen leikkurille tallennetuista
asetuksista (leikkuri korvaa alueen asetukset kokonaan, ja Toolkit kirjoitti vain osan) — mukautetun
kulman alue leikattiinkin yleisellä kuviolla. v1.50.3 korjaa kirjoitukset, mutta jo pyyhkiytynyt alue
pysyy pyyhittynä, kunnes se kirjoitetaan uudelleen: **avaa sen alueen asetukset ja
paina Tallenna kerran**. Tapahtumaloki näyttää sitten ”Alueen asetukset lähetetty” ja ”Alueen asetukset vahvistettu
leikkurilla” kaikkine arvoineen, joita alue oikeasti käyttää.

## 📷 Kamera ei käynnisty

1. **Onko leikkuri hereillä?** Latausasemalla nukkuva leikkuri ei voi antaa kameralle virtaa. Herätä se ja kokeile
   leikkurin ollessa **poissa latausasemalta**.
2. **WiFi vai 4G.** Ilmainen WiFi-kamerareitti toimii vain, kun **Toolkit on samassa
   verkossa leikkurin kanssa**. Muualle asennettuna kamera käyttää aina **4G:tä — mobiilidataa**.
   Tilarivi kertoo, kumpaa käytät.

2b. **REITITTIMESI ON SALLITTAVA MULTICAST.** Tämä on ylivoimaisesti yleisin syy siihen, että ”WiFi-kamera
   ei koskaan yhdistä, se turvautuu aina 4G:hen” — ja se näyttää täsmälleen rikkinäiseltä kameralta, sekä
   Toolkitissa **että** virallisessa Lymow-sovelluksessa. WiFi-kamera on **suora yhteys puhelimesi/tietokoneesi
   ja leikkurin välillä**, ja ne löytävät toisensa **multicastin** (mDNS) avulla. Jos reitittimesi
   estää tai karsii multicastin langattomien laitteiden välillä, ne eivät voi koskaan kohdata, joten kuva ei koskaan
   käynnisty. Tarkista nämä reitittimestäsi (nimet vaihtelevat merkeittäin):

   | Asetus | Aseta arvoon |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   Toimiva esimerkki (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **IGMP Snoopingin kytkeminen POIS rikkoo WiFi-
   kameran** — sen on oltava PÄÄLLÄ yhdessä multicast routingin kanssa.

   Varmista myös, että leikkuri ja puhelimesi/tietokoneesi ovat **samassa verkossa** — ei vieras- tai IoT-
   verkossa, jonka useimmat reitittimet tarkoituksella eristävät kaikesta muusta.

   Leikkurissasi tai Toolkitissa ei ole mitään vikaa, kun näin käy: **4G toimii edelleen**, koska
   se kulkee pilven kautta eikä oman verkkosi läpi.

2c. **HEIKKO WiFi-signaali on eri ongelma.** Jos Toolkit sanoo *”WiFi-signaali liian heikko
   videolle”* lukemalla **-75 dBm** tai sen alle, mikään reitittimen asetus ei auta — leikkurin oma
   WiFi on liian heikko välittämään videokuvaa sieltä, missä se seisoo. Siirrä leikkuri lähemmäs, lisää
   tukiasema/toistin nurmikon lähelle tai käytä kameralle 4G:tä. (Telemetria ja komennot ovat
   pieniä ja kestävät heikon yhteyden vielä pitkään videon katkettua.)
3. **Pakottaminen.** **Kamerayhteys**-valinnalla (Auto / Wi-Fi / 4G) valitset itse. Jos leikkurisi toimii
   aina vain mobiiliverkossa, aseta **4G**. Valinta on leikkurikohtainen ja sama Kauko-ohjaus-välilehdellä,
   Yleiskuvan kamerassa ja ruudukossa, jokaisella laitteella jolla kirjaudut sisään.
3b. **Hylätty kuva kertoo syyn.** Kun Toolkit ei näytä WiFi-kuvaa, tila nimeää syyn — esimerkiksi että leikkuri
   ei ole vielä ilmoittanut omaa osoitettaan ja pilven tieto siitä on toisen leikkurin osoite — ja se yrittää
   uudelleen itsestään heti kun leikkuri vastaa. Yleinen neuvo ”sama verkko / multicast” näkyy vain, kun mikään
   ei vastannut lainkaan.
3c. **”Toolkitin kautta” tarkoittaa välitystä** (v2.1.8). Kodin ulkopuolella, Home Assistantin tai Nabu Casan
   kautta tai kun suora yhteys ei muodostunut, Toolkit hakee kameran kuvan kotiverkkosi kautta ja välittää sen sinulle.
   Jos tila sanoo *”WiFi Toolkitin kautta hylättiin: …”*, sen perässä tulevat sanat ovat Toolkitin oma syy —
   esimerkiksi että data-asema on täynnä (Toolkit kertoo vapaan tilansa). Jos iPhone näyttää **”Napauta
   käynnistääksesi livekuvan”**, puhelin itse esti automaattisen toiston (vähävirtatila): napauta sitä. Windows-
   tietokone tavallisella `http://`-sivulla toistaa välityksen WebRTC:llä Toolkit-tietokoneen portin 8788 kautta; *”ei
   tavoittanut Toolkit-tietokoneen videoporttia”* tarkoittaa, että portti on estetty Toolkit-tietokoneen
   palomuurissa (Windows-asennusohjelma avaa sen; Docker Desktop tarvitsee compose-tiedoston `8788`-määritykset).
4. **Se yrittää itse kerran uudelleen** 4G:llä ja sanoo sitten suoraan, ettei se käynnistynyt, sen sijaan
   että pyörisi loputtomiin. Kesken lähetyksen katkeava kuva ilmoittaa **”yhteys katkesi”**.
5. **macOS:ssä tai Linuxissa WiFi-kamera ei toiminut ennen versiota v1.44.0 lainkaan.** Sen tarvitsemaa
   komponenttia (ffmpeg) ei ollut asennettu, joten se turvautui hiljaa **4G:hen — mobiilidataan** jokaisessa
   istunnossa. Päivitys korjaa sen — ja versiosta v1.50.2 alkaen ffmpegiä ei käytetä lainkaan: WiFi-kamera toimii
   paljon pienemmällä apuohjelmalla (go2rtc), jonka asennusohjelma asettaa puolestasi ja kertoo, jos se ei onnistu.
6. **macOS:ssä asenna `sudo`-oikeuksin.** Ilman niitä Toolkit toimii tavallisena taustasovelluksena,
   ja macOS estää sellaisia tavoittamasta oman verkkosi laitteita — kamera epäonnistuu virheellä
   **”No route to host”**, vaikka leikkuri on tavoitettavissa. Katso
   **[Asennus macOS:ään](Install-macOS-fi)**.

Versiosta v1.44.0 alkaen Toolkit kertoo, *miksi* kamera epäonnistui, sen sijaan että syyttäisi aina WiFiä — puuttuva
komponentti, tavoittamaton leikkuri ja hylätty lähetys näkyvät nyt eri tavoin.

Katso **[Kauko-ohjaus-välilehti](Remote-Tab-fi)**.

---

## 🌍 QR-koodi näyttää vain paikallisen IP-osoitteeni

Puhelinruutu näyttää `http://192.168.x.x:8787`, eikä kodin ulkopuolinen linkki ilmesty koskaan.

Etälinkki tarvitsee pienen apuohjelman. Se sisältyy Windows-, Docker- ja Home Assistant -versioihin
ja ladataan, kun asennat **Linuxiin tai macOS:ään** — joten jos tuo lataus ei valmistunut, etäkäyttö
ei voinut koskaan käynnistyä. Ennen versiota **v1.46.3** mikään ei kertonut sitä, minkä vuoksi tämä näytti siltä, että
linkki oli vain hidas.

**Päivitä versioon v1.46.3 tai uudempaan.** Toolkit asentaa apuohjelman itse käynnistyessään ja aina, kun
kytket etäkäytön takaisin päälle, tarkistaa sen toimivuuden ennen käyttöä, ja puhelinruutu kertoo nyt,
lataako se vai miksi se ei voi käynnistyä. Mitään ei tarvitse asentaa käsin.

Kaksi muuta tarkistettavaa asiaa: sinun on oltava **kirjautuneena Lymow-tilillesi**, jotta linkki voidaan
luoda, ja **Etäkäyttö**-kytkimen (QR-painikkeen vieressä) on oltava päällä. Kaikki tiedot kohdassa
**[Etäkäyttö ja puhelin](Remote-Access-and-Phone-fi)**.

---

## 🔁 Etäkäytön merkki vaihtelee jatkuvasti Käynnistyy- ja Palvelu ei ole käynnissä -tilojen välillä

**Etäkäyttö**-kytkimen vieressä oleva merkki vaihtelee muutaman sekunnin välein ⌛ Käynnistyy ja ❌ Palvelu ei ole käynnissä välillä — ja silti mower-xxxx-osoite aukeaa yhä puhelimessasi.

Ennen versiota **v2.5.1-beta** välityspalvelin säilytti vain yhden avaimen Lymow-tiliä kohti. Kun kaksi Toolkitia oli kirjautuneena samalle tilille — Home Assistant -lisäosa ja PC, tai uusi PC vanhan yhä käydessä — kumpikin pudotti toisen välityspalvelimelta noin 30 sekunnin välein, ja osoitteesi toimi edelleen siitä Toolkitista, joka piti sitä sillä hetkellä. Vilkkuva Toolkit oli se, joka hylättiin.

**Päivitä versioon v2.5.1-beta tai uudempaan.** Molemmat Toolkitit pysyvät nyt rekisteröityinä, ja merkki kertoo, mitä oikeasti tapahtuu: **Välityspalvelin hylkäsi avaimen — rekisteröidään uudelleen** korjaantuu itsestään noin 30 sekunnissa; **Osoite on toisen Toolkitin käytössä tällä tilillä** tarkoittaa, että toinen Toolkit pitää osoitettasi (vain yksi voi kerrallaan, ja tämä tarkistaa uudelleen 30 sekunnin välein); **Välityspalvelin ei tavoitettavissa** tarkoittaa, että tämä tietokone ei juuri nyt tavoita välityspalvelinta. Jos tarkoitit käyttää vain yhtä Toolkitia, kirjaudu ulos siitä, jota et enää käytä — tai poista se. Kaikki yksityiskohdat sivulla **[Etäkäyttö ja puhelin](Remote-Access-and-Phone-fi)**.

---

## 🗓️ Aikataulutettu leikkuu ei käynnistynyt

Todennäköisyysjärjestyksessä:

1. **Toolkit ei ollut käynnissä** — tietokone sammutettu, lepotilassa, palvelu pysäytetty, kontti alhaalla.
   Aikataulut laukeavat *tietokoneeltasi*. Tämä on ykkössyy.
2. **Aikavyöhyke** — **Asetukset → Aikavyöhyke** (oma osionsa versiosta v1.45.0 alkaen); aikataulut laukeavat
   siinä paikallisessa ajassa, eivät selaimen tai Toolkitia ajavan koneen aikavyöhykkeellä.
3. **Leikkuri ei voinut käynnistyä** — latausasemalla vian kanssa, akku vähissä tai sade, kun ”leikkaa sateella”
   on pois.
4. **Ketjutettu saman päivän tehtävä** odotti yhä edellisen leikkuun valmistumista.
5. **Yhteyskilpailu** — katso yllä oleva osio.

**Tapahtumaloki** kohdassa **[Lisätiedot](Advanced-Data-Tab-fi)** kertoo, mikä niistä se oli.

---

## 🌱 Tuoreus / Kalenteri näyttää väärältä tai on hidas

**Ensimmäisellä avauksella kestää hetken.** Se lukee **todellisen** leikkuuhistoriasi Lymow-
pilvestä sivu sivulta. Se lämpenee heti, kun yhdistät, ja tallentaa välimuistiin sen jälkeen. Toolkitin jättäminen
käyntiin pitää sen lämpimänä.

**Leikkaamani alue on yhä punainen.** Tuoreus hyvittää vain alueet, jotka **valmiiksi saatu** leikkuu on oikeasti
ilmoittanut leikanneensa — se ei koskaan arvaa. Keskeytynyt leikkuu tai leikkuu, joka ei ilmoittanut alueluetteloa,
ei väritä mitään. Tämä on tarkoituksellista: liian optimistinen vihreä on pahempi kuin vanhentunut punainen.

**Kaikki on vihreää / kaikki on punaista.** Tarkista päiväkynnyksesi kohdassa
**[Asetukset](Settings-Tab-fi)** ja kokeile **Lisäasetukset**-kytkintä (joka laskee mukaan jokaisen tilin
leikkurin). Jos se on yhä selvästi väärin, se kannattaa
[ilmoittaa](Reporting-Bugs-and-Security-fi).

---

## 🖌️ Leikatun alueen merkintä näyttää väärältä

- **Lähes mitään ei ole merkitty, vaikka edistyminen sanoo 50–60 %?** Se oli vika, joka korjattiin
  versiossa **v1.45.1** — [päivitä](Updating-fi). Sitä ennen Toolkit piirsi leikkurin raportin ohuena
  pistejonona sen kuvaamien alueiden sijaan, joten vain kapeat kaistaleet täyttyivät ja
  avoin nurmikko näytti koskemattomalta.
- **Merkintä näyttää paljon ohuemmalta kuin ennen?** Se on tarkoituksellista versiosta **v1.45.2** alkaen. Se piirrettiin aiemmin
  noin neljä kertaa liian leveänä — noin 1,7 m leveä kaista leikkurille, joka leikkaa 40 cm — mikä
  peitti aukot. Nyt se piirretään leikkurin todellisella leikkuuleveydellä, joten väliin jääneet kaistaleet ja päällekkäisyys näkyvät
rehellisesti. Itse täytetty leikattu alue ei ole muuttunut; se tulee suoraan leikkurilta.
- **Vihreää kaikkialla paitsi muutamassa laikussa alueen sisällä?** Ne laikut ovat oikein — leikkuri
  ilmoittaa kohdat, jotka sen piti ohittaa (esteet, maa, johon se ei päässyt), ja Toolkit näyttää
  ne sen sijaan, että teeskentelisi alueen olevan yhtenäinen.
- **Valmis alue näyttää nyt aukkoja siellä, missä se ennen muuttui yhtenäisen vihreäksi?** Se on tarkoituksellista versiosta
  **v1.48.2** alkaen. Alueen valmistuminen täytti aiemmin sen koko muodon, mikä maalasi yli maata, johon
  leikkuri ei koskaan oikeasti päässyt. Kartta näyttää nyt vain sen, minkä leikkuri ilmoitti leikanneensa, joten
  valmis alue voi näyttää laikukkaalta — ja missä näin on, myös nurmikko on laikukas.
- Se näyttää **nykyisen leikkuuistunnon** ja **pyyhkiytyy automaattisesti, kun uusi leikkuu alkaa** —
  Toolkitista, virallisesta sovelluksesta tai aikataulusta.
- **🗑️-painike** poistaa sen pysyvästi, kunnes leikkaat uudelleen; poisto säilyy uudelleenkäynnistysten yli.
- **Leikattu**-kytkimen kytkeminen pois vain **piilottaa** sen — tallennus jatkuu.
- Merkintää syntyy vain siellä, missä leikkuri oikeasti leikkaa, joten käytävät näkyvät sinisinä ja kieltoalueet
  pysyvät tyhjinä. Se on oikein, ei vika.

---

## ⏸️ Leikkuri keskeyttää jatkuvasti (tai ei koskaan)

**Se keskeyttää jatkuvasti yhdessä kohdassa.** Se kohta kertoo sinulle jotakin todellista — tarkista
**[Yhteyskartta ja Tarkkuuskartta](RTK-and-Link-Heat-Maps-fi)** sen osalta. Jos leikkuri oikeasti seuraa
reittiään siellä hyvin kameran avulla, aseta sille alueelle tai käytävälle **Vain täydessä katkoksessa** tai **Älä koskaan keskeytä
tässä** (yhteysvahti) tai anna sille löysempi tarkkuusraja. Aseta se *sille kohdalle*, ei yleisesti.

**Se keskeyttää heti leikkuun alkaessa, vaikka ”Ohita latausaseman lähellä” on asetettu.** Korjattu versiossa v1.41. Kaksi
erillistä vikaa: asetusta ei koskaan sovellettu latausasemalla, eikä tarkkuusvahdin arvoa koskaan
tallennettu, joten se nollautui jokaisessa uudelleenyhdistämisessä ja uudelleenkäynnistyksessä. Päivitä ja tarkista sitten, että arvo on yhä paikallaan
uudelleenkäynnistyksen jälkeen.

**Se ei lähde latausasemalta.** Jos latausasema on autotallissa, ladossa tai tiukasti talon vieressä,
sekä paikannus että radioyhteys ovat juuri siinä heikkoja. Nosta **Ohita latausaseman lähellä** -arvoa — molemmilla vahdeilla on
sellainen, enintään 100 m.

**Se keskeytyi muutama sekunti latausasemalta lähdön jälkeen ”Vain GPS” näytöllä, ja virallinen sovellus sanoi Kiinnitetty.** Ennen versiota v2.2.2 tarkkuusvalvonta arvioi vain leikkurin paikannuslippua, ja se lippu näyttää Vain GPS 5–30 sekuntia jokaisen lähdön jälkeen, vaikka RTK-vastaanotin pysyy kiinnitettynä senttimetritarkkuudella. Versiosta v2.2.2 alkaen tuomio tulee molemmista lukemista, joten päivitä. Jos se toistuu, avaa RTK-lokit: rivi, jossa **Paik. laatu** on 1 ja **RTK** 2, on tuo notkahdus, jonka vastaanotin takasi; rivi, jossa **Paikannus** on 0 tai 1 ja **RTK** 0, on todellinen paikannuksen menetys siinä kohdassa.

**Asetin löysän rajan, ja se keskeyttää silti.** Versiota v1.39 vanhemmissa hyvin heikko lukema sai
Toolkitin punnitsemaan suurinta osaa kiinteistöstä kerralla ja soveltamaan tiukinta mistä tahansa löytämäänsä rajaa, joten
juuri sille kohdalle asetettu löysä raja ei voinut koskaan tulla voimaan. Päivitä. Tarkista myös, ettei millään tuon kohdan kanssa
*päällekkäisellä* ole tiukempaa asetusta — tiukin voittaa aina.

**Se ei keskeytä koskaan.** Varmista, että vahdin pääkytkin on päällä ⚙️-ikkunassa ja että Toolkit
on oikeasti käynnissä — vahdit toimivat vain silloin.

**Satunnaisia keskeytyksiä, molemmat RTK-vahdit pois, ei mitään virallisesta sovelluksesta, Jatka toimii aina.** Se oli vastussääntö. Leikkuri ilmoittaa ”jumissa – irrottautuu” aina, kun se peruuttaa ja kääntyy päästäkseen jonkin ohi, ja jokainen versio ennen v2.2.3:a keskeytti sen heti, kun tila ilmestyi — katkaisten liikkeen, jonka leikkuri olisi saanut itse päätökseen — ja kun automaattinen jatkaminen oli pois, se jäi keskeytettynä seisomaan ilman vikakoodia (siis ilman sovelluksen ilmoitusta). Huonon RTK:n paikat pahentavat asiaa: siellä leikkuri poikkeaa ja luistaa enemmän. Versiosta v2.2.3 alkaen sääntö antaa leikkurille ensin **30 sekuntia** irrottautua itse, kuten virallinen sovellus tekee. Päivitä ja avaa sitten tapahtumaloki: jokainen rivi **Leikkuu keskeytetty** kertoo nyt, **kuka keskeytti** — Toolkit (ja mikä sääntö, vahti tai painike) tai ”ei Toolkitin komentama”, mikä tarkoittaa, että leikkuri keskeytti itse tai toinen sovellus teki sen. Se rivi on ensimmäinen luettava asia missä tahansa odottamattomassa keskeytyksessä.

## 🎮 Kauko-ohjaus lopetti leikkuuni

Korjattu versiossa v1.41. Manuaaliohjauksesta poistuminen peruutti aiemmin leikkuun ja hylkäsi sen edistymisen. Nyt se
**keskeyttää** leikkuun sen sijaan, joten painat **Jatka**, ja se jatkaa siitä.

Versiosta v2.2.3 alkaen tuo keskeytys tapahtuu vain, kun leikkuri todella oli kauko-ohjauksessa. Home Assistantin pysäytys-, telakointi- ja peruutustoiminnot vievät leikkurin varmuuden vuoksi myös pois kauko-ohjaustilasta, ja ennen v2.2.3:a tuo vaihe keskeytti leikkurin, joka vain leikkasi. Tapahtumaloki sanoo joko **Kauko-ohjaus lopetettu — leikkuu keskeytetty** tai **Kauko-ohjaus lopetettu — leikkuuta ei keskeytetty**.

## 🔒 ”Update check failed — certificate verify failed”

Korjattu versiossa **v1.48.2**. Jos käytät aiempaa versiota, sinun on päivitettävä käsin kerran (hae
asennusohjelma [uusimmasta julkaisusta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest));
sen jälkeen sovelluksen sisäiset päivitykset toimivat normaalisti.

Toolkit saattoi kirjautua sisään, näyttää leikkurisi ja toimia täydellisesti, mutta silti epäonnistua päivitysten tarkistamisessa tai asentamisessa
varmennevirheellä — ja sen oma viesti vihjasi epäavuliaasti, että syynä olisi virustorjunta tai välityspalvelin.
Yleensä kumpikaan ei ollut. Toolkitin eri osat tarkistivat internetvarmenteet
eri luetteloita vasten, ja päivityksiä hoitava osa käytti sellaista, joka on tyhjä joissakin asennuksissa.
Jokainen yhteys käyttää nyt samaa varmennettua luetteloa, **lisättynä siihen, mihin tietokoneesi jo
luottaa**, joten mikään ennen toiminut ei lakkaa toimimasta.

Jos työpaikkasi tai virustorjuntasi todella tarkastaa suojattuja yhteyksiä, sen varmenne ei ole
kenenkään vakioluettelossa. Tallenna se varmenne tiedostoon ja aseta **`LYMOW_CA_BUNDLE`** osoittamaan sen polkuun:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"` ja käynnistä sitten
  Lymow-palvelu uudelleen.
- **Linux/macOS:** lisää `LYMOW_CA_BUNDLE=/path/to/root.pem` palvelun ympäristöön ja käynnistä se uudelleen.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem`, ja tiedosto liitetyn `./data`-kansiosi sisällä.

Jos tiedostoa ei voida lukea, Toolkit sanoo sen sen sijaan, että jättäisi sen hiljaa huomiotta.

---

## ⚙️ Asetus ei jää voimaan

- **Kartta-asetukset vaativat valmiustilassa olevan leikkurin.** Leikkuukulma, linjojen väli, leikkuujärjestys, reunakierrokset ja
  kumppanit kirjoitetaan karttaan, eikä leikkuri saa olla leikkaamassa.
- **Tarkista aluekohtainen sääntö.** Ei mitään valittuna = **yleinen**. Alueita valittuna = vain ne arvot,
  jotka poikkeavat yleisestä, tulevat **niiden alueiden** mukautetuiksi asetuksiksi. Jos asetus näyttää
  ”palautuvan”, saatat katsoa eri laajuutta kuin mihin tallensit, tai yleinen tallennus valitsi
  **Ohita alueiden asetukset**. Katso **[Leikkuuasetukset](Cutting-Settings-Explained-fi)**.
- **Aluekohtaiset asetukset tallennetaan leikkurille**, joten ne pysyvät riippumatta siitä, onko Toolkit
  käynnissä. **Karttamääritysten skannaus** (Asetukset → Lisäasetukset) luettelee jokaiselle alueelle, mitä se tallentaa
  itse ja millä se leikkaa.
- Jokainen karttakirjoitus **luetaan takaisin ja vahvistetaan**. Jos se ei mennyt perille, Toolkit kertoo sen
  sen sijaan, että väittäisi onnistuneensa.

---

## 🪟 Windows Defender merkitsi asennusohjelman

Allekirjoittamaton **`.exe`** voi laukaista väärän hälytyksen (usein `Trojan:Script/Wacatac.H!ml`). Se on
tunnettu koneoppimisen oikku, joka koskee allekirjoittamattomia asennusohjelmia koko alalla. **Käytä `.msi`-tiedostoa**
— juuri siksi se on oletus. Katso **[Asennus Windowsiin](Install-Windows-fi)**.

---

## Versio näyttää 0.0.0

Asennuksessa tai kontin rakentamisessa meni jotakin pieleen. Asenna uudelleen
[uusimmasta julkaisusta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest), ja jos
se jatkuu, [ilmoita siitä](Reporting-Bugs-and-Security-fi).

---

## Yhä jumissa?

1. Ota talteen **versiosi** (yläpalkki) ja **📋 Kopioi** **Tapahtumaloki** kohdasta
   **[Lisätiedot](Advanced-Data-Tab-fi)**.
2. Kysy [Facebook-ryhmässä](https://www.facebook.com/share/g/1Jc7YfPStf/) tai avaa
   [issue-raportti](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **Älä liitä** tilisi kirjautumistietoja tai raakaa kartta-/GPS-dataa mihinkään julkiseen.
