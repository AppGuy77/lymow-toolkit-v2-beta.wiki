🌐 [🇬🇧 English](Remote-Tab) · [🇳🇱 Nederlands](Remote-Tab-nl) · [🇩🇪 Deutsch](Remote-Tab-de) · [🇫🇷 Français](Remote-Tab-fr) · [🇪🇸 Español](Remote-Tab-es) · [🇩🇰 Dansk](Remote-Tab-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Remote-Tab-sv) · [🇨🇿 Čeština](Remote-Tab-cs) · [🇸🇰 Slovenčina](Remote-Tab-sk) · [🇭🇺 Magyar](Remote-Tab-hu) · [🇪🇪 Eesti](Remote-Tab-et) · [🇱🇻 Latviešu](Remote-Tab-lv) · [🇱🇹 Lietuvių](Remote-Tab-lt) · [🇮🇹 Italiano](Remote-Tab-it) · [🇵🇹 Português](Remote-Tab-pt)

# 📷 Kauko-ohjaus-välilehti

Katso leikkurin kameran kautta ja aja sitä itse.

> ⚠️ **Terät.** Manuaalinen terien pyöritys pyörittää oikeita teriä. Pidä ihmiset, lemmikit ja kädet loitolla, äläkä
> koskaan tee sitä leikkurin ollessa ylösalaisin tai nostettuna. Katso
> **[Turvallisuus ja vastuuvapaus](Safety-and-Disclaimer-fi)**.

## Livekamera ja ajaminen 🧰

Katso livekameraa ja aja näytöllä olevalla ohjaussauvalla. **Nuolet avautuvat vasta, kun
kamera on oikeasti käynnissä**, joten näet aina, minne olet leikkuria lähettämässä. Käännä puhelin —
tai napsauta kuvassa olevaa **⛶**-painiketta tietokoneella — saadaksesi koko näytön näkymän ja sijainnin
pienoiskartan. Puhelimessa tämä on puhelimesi **aito koko näyttö** (selaimen palkit katoavat;
iPhone saattaa pyytää yhtä napautusta). Jos puhelin poistuu koko näytön tilasta — näppäimistö, ilmoitus tai
vahinkopyyhkäisy — kuvan keskellä oleva **⛶**-painike palauttaa sinut suoraan takaisin. **✕ Poistu**
-painikkeen painaminen pitää sinut poissa, kunnes käännät puhelimen uudelleen tai napautat itse **⛶**.

**Ajonopeutta** voi säätää suoraan Kauko-ohjaus-välilehdellä.

> **Huomio ”liikkumisnopeudesta”:** leikkurin *leikkuunopeus* asetetaan leikkuun alussa, ei
> reaaliajassa. Pilvessä ei ole komentoa, jolla muuttaa ajonopeutta kesken leikkuun — se on
> virallisessa sovelluksessa vain Bluetooth-toiminto — joten Toolkit ei teeskentele tarjoavansa sitä. Kauko-ohjaus-
> välilehden ajonopeus ohjaa manuaalista ajamista, ja leikkuunopeus löytyy sivulta
> **[Leikkuuasetukset](Cutting-Settings-Explained-fi)**.

## WiFi vs. 4G — ja datalaskusi

Kamera lähettää kuvaa riippumatta siitä, onko leikkuri kotisi **WiFi**-verkossa vai ulkona **4G:ssä/mobiiliverkossa**.

- Se **käyttää ensin WiFiä** (ei mobiilidataa) ja siirtyy itse 4G:hen, palaten WiFiin heti kun
  leikkuri on taas sen kautta tavoitettavissa.
- Tila **kertoo aina, kumpaa käytät**, joten tiedät, milloin kulutat mobiilidataa.
- **Kodin ulkopuolella tai kun suora yhteys ei muodostu, kuva tulee ”Toolkitin kautta”** (v2.1.8):
  Toolkit hakee leikkurin kameran kuvan kotiverkkosi kautta ja välittää sen sinulle omalla sisäänkirjautuneella
  yhteydellään — etälinkin, Home Assistantin ja Nabu Casan kautta. Suojatut sivut purkavat sen ohjelmallisesti,
  iPhonet toistavat sen Apple HLS -muodossa, ja Windows-tietokone tavallisella `http://`-sivulla (Home Assistant
  lähiverkossa, `http://<address>:8787`) toistaa sen WebRTC:llä Toolkit-tietokoneen portin **8788** kautta (UDP + TCP),
  jonka Windows-asennusohjelma avaa. Kun välitys ei voi näyttää kuvaa, tila kertoo tarkalleen miksi.
- **Kamerayhteys**-valinnalla (**Auto / Wi-Fi / 4G**) voit pakottaa sen. Jätä se **Auto**-tilaan,
  tai valitse **4G**, jos leikkurisi toimii aina vain mobiiliverkossa. Se on molemmissa kameranäkymissä, koko
  näytön tilassa ja ruudukon jokaisessa kamerassa — yksi asetus leikkuria kohden, tallennettu palvelimelle, joten
  se on sama jokaisella laitteella jolla kirjaudut sisään ja palaa aina viimeisimpään valintaasi. Leikkuri jota
  et ole koskaan asettanut käyttää Auto-tilaa.
- **Signaalitasot ovat sinun** (v2.1.5). Oletuksena kuva yhdistää uudelleen, kun leikkurin WiFi näyttää -70 dBm tai parempaa, ja Auto poistuu WiFistä, kun kuva menettää noin puolet kuvistaan. Jos leikkurisi toimii heikommalla signaalilla osassa pihaa, avaa **Asetukset → Kamera** ja siirrä liukusäätimiä: WiFi-uudelleenyhdistystaso (-95…-65 dBm), valinnainen 4G-vähimmäissignaali ennen jokaista 4G-yritystä, sääntö jolla Auto poistuu WiFistä (pudonneet kuvat sekunnissa tai WiFi-signaalitaso) sekä taso, jolla Auto palaa. Asetetaan leikkurikohtaisesti ja tallennetaan Toolkitiin, joten jokainen laite, jolla kirjaudut, käyttää samoja tasoja ja päivitys säilyttää ne. Live-rivi näyttää leikkurin nykyisen signaalin valinnan aikana.

> ### 📍 Sillä, mihin asennat Toolkitin, on merkitystä — vain kameran kannalta
> Kaikki muu kulkee pilven kautta, joten Toolkit voi sijaita **millä tahansa aina päällä olevalla,
> internetiin kytketyllä tietokoneella**. Ainoa poikkeus on **ilmainen WiFi-kamerayhteys**, joka toimii vain, kun
> Toolkit on **samassa verkossa kuin leikkuri**. Jos asennat sen muualle, kamera
> **käyttää aina 4G:tä — eli mobiilidataa leikkurisi SIM-kortilla**. Useimmille
> paras vaihtoehto on ajaa sitä kotona leikkurin rinnalla: ilmainen WiFi-kamera kotona, 4G vain kun leikkuri
> siirtyy WiFin kantaman ulkopuolelle.

### Jos kamera ei käynnisty

- **Siirtyykö WiFi-kamera aina 4G:hen? Tarkista ensin reitittimesi multicast-asetukset.** WiFi-kuva on
  suora yhteys puhelimesi/tietokoneesi ja leikkurin välillä, ja ne löytävät toisensa multicastin avulla.
  Kytke PÄÄLLE **multicast routing** (LAN → IPTV) *ja* **IGMP Snooping** (Wireless → Professional). Jos
  jompikumpi on pois päältä, WiFi-kamera ei voi koskaan muodostaa yhteyttä — ei Toolkitissa *eikä*
  virallisessa Lymow-sovelluksessa — mutta 4G toimii silti. Katso toimivaksi todettu esimerkki sivulta
  **[Vianmääritys](Troubleshooting-fi)**.
- Leikkurin on oltava **hereillä**. Kamera, joka ilmoittaa ”käynnistyy…” muttei koskaan käynnisty, on
  useimmiten lepotilassa oleva tai latausasemalla ilman kameran virtaa oleva leikkuri — herätä se ja kokeile
  leikkuri latausasemalta pois otettuna.
- 4G-käynnistystä valvotaan: jos videokuvaa ei tule, se yrittää automaattisesti **kerran** uudelleen ja
  kertoo sitten selvästi, ettei se voinut käynnistyä, sen sijaan että se jäisi ikuisesti pyörimään.
- Kesken lähetyksen katkeava kuva ilmoittaa **”yhteys katkesi”** sen sijaan, että näyttäisi vielä
  käynnistyvän.

Lisää sivulla **[Vianmääritys](Troubleshooting-fi)**.

## Näet silti, mitä leikkuri tekee 🧰

Leikkuri ilmoittaa vain **yhden** tilan kerrallaan, joten sillä hetkellä kun otat kauko-ohjauksen, se ilmoittaa
”Kauko-ohjaus” eikä mitään muuta — tämä ennen piilotti sen, oliko se latautumassa vai odottiko jokin leikkuu
keskeytettynä sinua.

Toolkit näyttää nyt **todellisen** tilan ajaessasi:

- **Lataa** tai **Ladattu**, kun se on latausasemalla ottamassa virtaa.
- **Palaa latausasemalle**, kun se on matkalla kotiin lataamaan.
- **Leikkuu odottaa**, kun taustalla on kesken jäänyt leikkuu — ja **Jatka** on yhä käytettävissä.
- **Odottaa**, kun mitään muuta ei todella ole meneillään.

Raaka tilakoodi näytetään yhä alapuolella, joten mitään ei piiloteta sinulta.

**⚡ Lataussalama** näkyy myös akun vieressä kaikkialla, missä akku näkyy. Leikkuri ilmoittaa latautumisesta
erillään tilastaan, joten salama pysyy oikeana kauko-ohjauksessa, latausasemalle matkalla ja kesken leikkuun —
mikään käytössä oleva tila ei voi peittää sitä.

---

## Manuaalinen terien pyöritys 🧰

Pyöritä teriä tarvittaessa valitsemallasi nopeudella — **Eco, Vakio, Teho, Turbo** — mikä on kätevää
terämoottorin kunnon testaamiseen.

> ### 🛟 Sisäänrakennettu turvasääntö
> **Kauko-ohjaus-välilehdellä terät pyörivät vain, kun livekameran kuvaa saapuu.** Jos
> video pysähtyy — katkennut yhteys, suljettu sivu, kameravika — terät pysähtyvät. Tämän
> valvoo Toolkit itse, ei selain, joten kannettavan sulkeminen tai WiFin katoaminen
> ei voi jättää teriä pyörimään koneeseen, jota kukaan ei valvo.
>
> Tämä koskee vain **manuaalista** terien pyöritystä. Tavalliseen itsenäiseen leikkuuseen se ei vaikuta.

**Terien nopeus on taso, ei rpm-luku.** Leikkuri hyväksyy neljä tasoa — Eco, Vakio,
Teho, Turbo — joten Toolkit näyttää nimet keksittyjen rpm-arvojen sijaan. (Todellinen *mitattu*
rpm, jolla terä oikeasti pyörii, näkyy **[Lisätiedot](Advanced-Data-Tab-fi)**-diagnostiikassa.)

**Se, minkä näet, on se, mitä terät tekevät.** Terien nopeuden näyttö näyttää leikkurin todellisen
tilan, ei sitä, mikä sattuu olemaan valittuna pudotusvalikossa — Turbon valitseminen ilman Käytä-painikkeen
painamista ei väitä terien olevan Turbossa. Kun nopeutta ei terien manuaalisen pyörimisen aikana todella voida
tietää, Toolkit **pysäyttää ne** sen sijaan, että näyttäisi tuntemattoman arvon.

### Säätimet koko näytön kamerassa (vain Kauko-ohjaus-välilehdellä)

Käsin ajaminen ei enää tarkoita kuvasta poistumista. Tämän välilehden koko näytön näkymässä saat:

- **Terien nopeuspainikkeet** oikeassa reunassa, ohjaussauvan vieressä — Eco, Vakio, Teho, Turbo ja **Pois**.
  Jos terät jo pyörivät, nopeuden napauttaminen vaihtaa sen heti. Jos ne ovat pois päältä,
  napautus **käynnistää ne**, joten se kysyy ensin ja vaatii yhä livekameran.
- **Ajonopeus** ja **leikkuukorkeus** alareunassa. Ajonopeus tulee voimaan heti (mitään ei
  lähetetä leikkurille ennen kuin oikeasti ohjaat); leikkuukorkeus lähetetään, kun päästät liukusäätimestä irti.
- **Tehtäväpainikkeet** — **Jatka / Keskeytä**, **Latausasemalle** ja **Peruuta tehtävä** — joten voit pysäyttää, lähettää
  latausasemalle tai jatkaa leikkuria poistumatta videosta. Jos leikkuri on pysähtynyt vikaan, banneri kertoo
  miksi, ja Latausasemalle-painikkeesta tulee **⚠ Kuittaa vika**. Samat painikkeet ovat myös Yleiskuva-
  sivun ponnahduskamerassa, joka ei ole enää pelkkä katselunäkymä.

**Kauko-ohjaus kuittaa vian puolestasi.** Virheeseen pysähtynyt leikkuri ei liiku, kun työnnät
ohjaussauvaa, ennen kuin virhe on kuitattu. Versiosta **v1.53.0** alkaen kameran avaaminen leikkurin käsin ajamista varten
kuittaa automaattisesti sen pysäyttäneen vian, joten se liikkuu heti kun ohjaat — saat siitä
ilmoituksen.

**Versiosta v1.50.2** alkaen leikkuukorkeuden liukusäädin **seuraa leikkurin tilaa** — se näyttää leikkuu-,
käytävä- tai latausasemakorkeuden, jota leikkuri oikeasti käyttää, ja se asetetaan leikkurille, kun etäkamera
käynnistyy. Valinnainen **Muista kauko-ohjausasetukseni** -kytkin käyttää sen sijaan korkeutta, jonka viimeksi
otit tässä käyttöön. Leikkuuyksikköä ei koskaan liikuteta leikkuun ollessa aktiivisesti käynnissä.

**Pois** pysäyttää terät ja poistuu kauko-ohjauksesta — kamera jatkaa kuvan lähettämistä ja
ohjaussauva pysyy aktiivisena, joten sen liikuttaminen tuo sinut suoraan takaisin.

### Säätimien saaminen pois tieltä *(v1.49)*

Muutaman kosketuksettoman sekunnin jälkeen karttavalitsimet ja Aja/Leikkuuyksikkö-palkki **häivytetään**, joten näet
vain kameran. **Ohjaussauvan käyttö tyhjentää ne heti** — juuri silloin sinun on tärkeintä nähdä, minne olet
menossa. Kuvan napautus tuo ne heti takaisin, ja **Pidä säätimet näkyvissä**
(karttavalitsimien kanssa) poistaa häivytyksen pysyvästi.

**Teräpainikkeet, Poistu ja reaaliaikainen tilarivi eivät koskaan häivy.** Pysäytyssäädin pyörivillä
terillä varustetussa koneessa pysyy siellä, mistä yletät siihen.

Kun video ei täytä koko näyttöä, karttavalitsimet sijaitsevat sen vieressä olevassa mustassa palkissa nurmen
päällä olemisen sijaan, ja Aja/Leikkuuyksikkö-palkki on aivan alareunassa, missä leikkurin oma leikkuuyksikkö jo
peittää näkymän.

**Suurin ajonopeus** on muiden leikkuriasetusten joukossa, ja se on nopeus, jolla leikkuri ajaa, kun
työnnät ohjaussauvaa. Se ei ole leikkuunopeus — se asetetaan aluekohtaisesti sivulla
**[Leikkuuasetukset](Cutting-Settings-Explained-fi)**.

## Yhteydet ✅

Nämä ovat myös virallisessa sovelluksessa, joten ne ovat oikeita leikkuriasetuksia:

- **4G-/mobiiliverkon varayhteys** — kytke leikkurin mobiiliyhteys päälle tai pois.
- **Valo** — kameran pyöreä 💡-painike sytyttää tai sammuttaa valot. Se näyttää sen, mitä
  **leikkuri itse** ilmoittaa: napautuksesi pidetään voimassa, kunnes leikkurin oma myöhempi ilmoitus vahvistaa sen, ja jos
  leikkuri pudottaa komennon, Toolkit lähettää sen uudelleen, enintään kolme kertaa, ennen kuin se näyttää leikkurin
  tilan ja kertoo siitä tapahtumalokissa. Nopeat napautukset päättyvät siihen, mihin viimeinen napautuksesi jäi, ja painike
  sykkii, kun komento on matkalla. Katkoviivainen painike tarkoittaa, että leikkuri ei ole vielä ilmoittanut valonsa
  tilaa ja sitä kysytään. **Kun leikkuri lataa latausasemalla, se pitää oman valonsa sammuksissa**, joten
  napautukseen vastataan silloin ”Valot pysyvät sammuksissa latauksen aikana” komennon lähettämisen sijaan; Odottaa-tilassa, leikatessa
  ja kauko-ohjauksessa valo toimii. Leikkuri sytyttää valonsa itse jokaisella matkalla takaisin
  latausasemalle; Toolkit ei koskaan sammuta sitä — leikkuri tarvitsee sitä nähdäkseen latausaseman. *(v2.6-beta)*

Sama painike on leikkurin tilan vieressä **[Yleiskuvassa](Overview-Tab-fi)**. Ajastettuja valoja
varten katso **Aja yöllä valot päällä** kohdassa **[Asetukset](Settings-Tab-fi)** — se aikataulu on
tallennettu itse leikkuriin.
