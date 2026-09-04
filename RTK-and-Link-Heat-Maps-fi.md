🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt)

# RTK- ja yhteyskartat

Kaksi itsenäistä lämpökarttaa kartan päällä, kummallakin omat ⚙️-asetuksensa. Näytä jompikumpi, molemmat tai
ei kumpaakaan. Ne ovat 🧰 vain Toolkitin ominaisuus, ne rakentuvat **jokaisesta tekemästäsi leikkuusta**, eivätkä ne lisää
**pilvenkäyttöä lainkaan** — tieto virtaa jo valmiiksi.

Ne vastaavat kahteen eri kysymykseen, ja sen tietäminen, kumpi on kumpi, säästää paljon arvailua.

## Ensin ne kaksi asiaa, jotka voivat mennä vikaan

Leikkuri paikantaa itsensä **RTK GPS**:llä: se saa satelliittisignaaleja *ja* korjausvirran
**RTK-tukiasemaltasi** **LoRa-radioyhteyden** kautta. Molempien on toimittava.

| Kerros | Kysymys, johon se vastaa | Huonon kohdan tyypillinen syy |
|---|---|---|
| 🛰 **Tarkkuuskartta** | *Näkeekö leikkuri taivaan täällä tarpeeksi hyvin?* | Puut, rakennukset, aidat, seinistä kimpoava signaali |
| 📡 **Yhteyskartta** | *Kuuleeko leikkuri tukiaseman täällä yhä?* | Etäisyys, maasto, seinä tai rinne tukiaseman ja leikkurin välissä |

**Rajojen ulkopuolelle harhautuva leikkuri on yleensä Yhteys-ongelma, ei Tarkkuus-ongelma.** Kun
radioyhteys katkeaa, korjaukset lakkaavat saapumasta ja sijainti ajautuu.

## 🛰 Tarkkuuskartta

Värillinen ruudukko, joka näyttää, kuinka hyvä **satelliitti- (RTK) -paikannus** on eri puolilla pihaasi —
tarkka / heikentynyt / heikko.

Käytä sitä:

- **RTK-tukiaseman sijoittamiseen.** Siirrä sitä, leikkaa, vertaa. Tämä on nopein tapa löytää aidosti
  parempi paikka arvailun sijaan.
- **Ongelmanurkkien löytämiseen** — se yksi istutus puiden alla, jossa se aina hermostuu.
- **Sen päättämiseen, missä rajoja löysätään tai kiristetään** (alla).

## 📡 Yhteyskartta

Kuinka terve **tukiaseman ↔ leikkurin radioyhteys** on kussakin kohdassa. Tämä on se, joka löytää
**yhteydettömät alueet** ja asennuksesi todelliset **kantama- ja maastorajat**.

Jos kaukainen nurkka on täällä jatkuvasti punainen, mikään GPS-viritys ei auta — leikkuri ei kuule
tukiasemaansa siellä. Siirrä tukiasema korkeammalle tai keskeisemmälle paikalle, tai hyväksy, että kyseinen nurkka vaatii toisenlaisen
lähestymistavan.

## Miten niitä luetaan

- Molemmat painottavat **tuoreempia leikkuukertoja voimakkaammin**, joten **pysyvä** katvealue erottuu selvästi,
  kun taas yksittäinen häiriö haalistuu pois. Se on tarkoituksellista — se estää yhtä huonoa iltapäivää
  tahraamasta karttaa pysyvästi.
- **Vie hiiri mihin tahansa** nähdäksesi kyseisen kohdan tarkat luvut.
- **Valitse omat värisi** jokaiselle kaistalle paletista — ei heksakoodien näpyttelyä.
- Ne maalaavat vain **sinne, missä leikkuri on oikeasti ajanut**. Tyhjät alueet tarkoittavat, ettei tietoa ole vielä, ei
  hyvää tietoa.

## 📡 Automaattinen katkosloki 🧰

Jos leikkurisi **menettää RTK-yhteyden satunnaisesti ja siirtyy offline-tilaan** — palatakseen minuutteja myöhemmin,
joskus harhauduttuaan rajojen ulkopuolelle — tämä nappaa sen puolestasi.

Toolkit kirjaa **jokaisen katkoksen ja palautumisen itse**, mukanaan:

- **aikaleima**
- **sijainti**, jossa se tapahtui
- **yhteysarvot** kyseisellä hetkellä

Näin harvinainen, satunnainen katkos jää talteen **ilman että istut tuijottamassa diagnostiikka-
näyttöä sitä odottaen**. Lue se **Yhteyskartan ⚙️**:stä.

Tämä on hyödyllisin yksittäinen asia liitettäväksi, kun ilmoitat ”leikkurini menee jatkuvasti offline-tilaan”
-ongelmasta.

## 🛰 Aluekohtaiset RTK-tarkkuusrajat 🧰

Voit asettaa, **kuinka tarkka GPS-paikannuksen on oltava, ennen kuin Toolkit keskeyttää leikkurin** — ja asettaa sen
**erikseen kullekin alueelle tai käytävälle**.

Miksi sillä on merkitystä: yksi yleinen kynnysarvo pakottaa mahdottomaan valintaan, jos pihasi on kirjava.
Tien viereiselle kaistalle riittävän tiukka tarkoittaa, että leikkuri pysähtyy jatkuvasti avoimella pellolla;
pellolle riittävän löysä tarkoittaa, ettei ole todellista suojaa siellä, missä sillä on väliä.

Siis:

- **Löysempi** avoimilla alueilla, joissa hetken ajautuminen on harmitonta.
- **Tiukempi** tien, pudotuksen, lammen tai kukkapenkin lähellä.
- Siellä missä alueet **menevät päällekkäin**, sovelletaan **tiukinta** rajaa.
- Latausaseman ympärillä on **säde, jolla tarkistus ohitetaan**, koska paikannus on yleensä
  heikko juuri latausasemalla — ilman tuota suoja-aluetta vahti estäisi leikkuria koskaan
  lähtemästä.

**Miten sellainen asetetaan:** valitse alueet tai käytävät kartalta **ensin**, avaa sitten ⚙️, aseta
arvo ja paina **Tallenna raja valituille**. Tallennetut kohdat näyttävät 📍-merkin, kun viet hiiren niiden päälle
kartalla. **Poista ohitus valituilta** palauttaa ne yleiseen rajaan. Kun mitään ei ole valittuna,
asettamasi arvo *on* yleinen raja.

### Lukujen asettaminen

Raja ja latausaseman säde käyttävät **▼ ▲ -painikkeita ja ruutua, johon voit kirjoittaa**, ei liukusäädintä. Pidä
painiketta pohjassa liikkuaksesi nopeasti; askelkoko hienonee mitä pienempi luku on, joten 0,05 m on yhtä helppo
osua kuin 87 m — mihin koko välin kattava liukusäädin ei koskaan pystyisi, etenkään peukalolla.

**Molemmat yltävät 100 m:iin asti.** Se kuulostaa nurmikolle järjettömältä, ja nurmikolle se onkin. Se on olemassa latausasemia
varten, jotka ovat autotallissa, ladossa tai talon takana piilossa, joissa leikkuri voi ilmoittaa *kymmeniä metrejä*
epävarmuutta, kunnes se peruuttaa avoimeen tilaan. Näin korkean rajan asettaminen tarkoittaa käytännössä
”älä vahdi täällä” — mikä on juuri oikein paikassa, jossa leikkuri navigoi joka tapauksessa kameransa avulla.

> **Jos olet asettanut jonnekin löysän rajan ja se silti keskeyttää**, varmista, että käytössäsi on v1.39 tai
> uudempi. Sitä ennen erittäin heikko lukema sai Toolkitin tarkastelemaan suurinta osaa pihastasi kerralla
> ja soveltamaan sitten tiukinta rajaa, jonka se löysi mistä tahansa — joten juuri sille kohdalle asettamasi
> löysä raja ei koskaan voinut tulla voimaan. Nyt voittaa sen paikan raja, jossa leikkuri oikeasti on.

## 📡 Aluekohtainen yhteyden (LoRa) keskeytys 🧰

Sama ajatus sovellettuna **radioyhteyteen** — ja useimmille tämä on hyödyllisempi näistä.

LoRa-katvekohdat noudattavat **maastoa**, eivät nurmikkoasi. Vajan takana, rinteen alla, kiviaidan
takana: yhteys katkeaa siellä joka ikinen kerta, ja monissa niistä paikoista leikkuri jatkaa
seuraamista täysin hyvin kameransa avulla. Leikkuun pysäyttäminen siellä ei ole turvallisuutta, se on vain
keskeytys. Mutta kaksi aluetta kauempana, tien vieressä, katkennut yhteys on aidosti syy pysähtyä.

Kukin alue ja käytävä voidaan siis asettaa yhteen kolmesta toiminnasta:

| Toiminta | Mitä siellä tapahtuu |
|---|---|
| **Keskeytä normaalisti** (oletus) | Käyttää yleistä yhteysvahtiasetustasi |
| **Vain täydessä katkoksessa** | Todellinen katkos keskeyttää yhä; pelkkä *heikko* yhteys ohitetaan **täällä** |
| **Älä koskaan keskeytä tässä** | Yhteysvahti on kyseisessä kohdassa kokonaan pois päältä |

- Valitse alueet/käytävät kartalta, avaa 📡 **Yhteyskartan ⚙️**, valitse toiminta ja paina
  **Tallenna toiminta valituille**. Tallennetut kohdat näyttävät 📡-merkin hiiren päällä.
- Siellä missä leikkuri voi olla useammassa yhtä aikaa, sovelletaan **tiukinta** valintaa —
  poikkeus ei koskaan ohita tiukempaa naapuria.
- Aluekohtainen asetus voi olla vain *löysempi* kuin yleinen asetuksesi, ei koskaan tiukempi.
- **Ohita latausaseman lähellä** toimii täälläkin, samasta syystä kuin tarkkuusvahti: rakennuksessa oleva
  latausasema on pysyvä katvekohta, ja siellä keskeyttäminen jättää leikkurin jumiin siihen ainoaan paikkaan, josta
  sen on pystyttävä ajamaan ulos.

> **Aloita suppeasti.** Vapauta se tietty katvekohta, jonka olet vahvistanut Yhteyskartalla — älä
> koko puolikasta pihasta. Vahti on olemassa, koska korjaukset menettävä leikkuri voi ajautua rajojen
> ulkopuolelle, ja jokainen poikkeus on paikka, jossa niin ei voi käydä.

Vahdit, jotka toimivat kaiken tämän perusteella — keskeyttävät ja jatkavat leikkuuta — ovat
**[Turvavahdit ja automaattinen palautuminen](Safety-Guards-and-Auto-Recovery-fi)** -sivulla.

## Käytännön työnkulku

1. **Leikkaa normaalisti viikon tai pari.** Anna molempien lämpökarttojen täyttyä.
2. **Katso ensin Yhteyskarttaa.** Mikä tahansa jatkuvasti huono alue on tukiaseman sijoitus- tai maasto-
   ongelma — korjaa se ennen minkään muun virittämistä.
3. **Katso sitten Tarkkuuskarttaa.** Pysyvät heikot kohdat puiden alla tai talon vieressä ovat
   fysiikkaa; suunnittele niiden ympäri.
4. **Aseta aluekohtaiset tarkkuusrajat** — tiukka siellä missä virhe on kallis, löysä siellä missä ei ole.
5. **Vapauta vahvistetut LoRa-katvekohdat** — ne, jotka Yhteyskartta näyttää punaisena joka kerta ja joissa
   tiedät leikkurin jatkavan hyvin. Käytä ensin *Vain täydessä katkoksessa* -vaihtoehtoa; turvaudu *Älä koskaan keskeytä tässä* -vaihtoehtoon
   vain siellä, missä edes täysi katkos ei aiheuta ongelmia.
6. **Kytke vartijat päälle** kummankin lämpökartan ⚙️-ikkunassa, jotta leikkuri todella keskeyttää sen sijaan, että
   leikkaisi sokkona. Jokainen vartija toimii itsenäisesti — Asetuksissa ei tarvitse olla mitään päällä, ja ikkuna
   näyttää livenä, mitä vartija näkee ja tekisi.
7. **Tarkista katkosloki** jokaisen ”se meni taas offline-tilaan” -tapauksen jälkeen.

## Aiheeseen liittyvää

- Reaaliaikaiset luvut ja RTK-tallennin: **[Lisätiedot](Advanced-Data-Tab-fi)**
- Mikä keskeyttää ja jatkaa leikkuuta: **[Turvavahdit](Safety-Guards-and-Auto-Recovery-fi)**


## 🛰 Kelluva- ja Ei paikannusta -alueet *(v1.46)*

Kaksi lisäväriä kolmen tarkkuusvärin rinnalla, kytketään päälle yhdessä **Näytä Kelluva / Ei paikannusta
-alueet** -asetuksen kanssa. Ne vastaavat eri kysymykseen kuin tarkkuusvärit: ei *kuinka tarkka paikannus oli*, vaan
*oliko käyttökelpoista paikannusta lainkaan*.

- **Kelluva paikannus** — leikkuri sai siinä kohdassa vain osittaisen paikannuksen, noin 40 cm senttimetrien sijaan.
  Yleensä puut, seinä tai katto, joka rajoittaa sen näkymää taivaalle.
- **Ei kiinnitystä** — ei RTK-ratkaisua: joko ei mitään satelliiteilta tai vain tavallinen GPS,
  metrien tarkkuudella — yhtä hyödytön rajaan asti leikkaamiseen.

**Ei paikannusta -kohtia ei koskaan kirjattu ennen versiota v1.46.** Niillä ei ole tallennettavaa tarkkuuslukemaa, joten
kartta yksinkertaisesti pudotti ne — mikä tarkoitti, että se yksi näkemisen arvoisin asia oli juuri se, joka puuttui. Ne
kirjataan nyt, eivätkä ne **vaikuta** lämpökartan asetuksissa näytettäviin keskimääräisiin ja pahimman tapauksen tarkkuuslukuihin,
koska ne eivät koskaan mitanneet tarkkuutta.

Nämä kaksi väriä maalataan tarkkuusvärien **päälle**, joten ei paikannusta -kohta ei koskaan jää jonkin väriruudun
alle piiloon. Ne toimivat myös yksinään: kytke tarkkuuskartta pois ja jätä nämä päälle, niin näkyvät vain Kelluva-
ja Ei paikannusta -alueet.
