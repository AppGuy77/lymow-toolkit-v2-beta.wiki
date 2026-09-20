🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Asetukset-välilehti

Kaikki, mitä määrität. Jokaisella säätimellä täällä on vieressään **?**-osoitinvihje, joka selittää selkeällä
kielellä tarkalleen, mitä se tekee — jos arvoa voi muuttaa, sillä on ohje.

> **Asetukset astuvat voimaan sitä mukaa kun teet ne**, joten kartan esikatselu päivittyy raahatessasi. Se
> tarkoittaa, ettei sinun tarvitse etsiä Tallenna-painiketta — mutta se tarkoittaa myös, että ikkunan avaaminen
> pelkästään katsomista varten muuttaisi asioita. Jokaisessa asetusikkunassa on siksi **Peruuta**-painike, joka
> palauttaa kaiken tarkalleen sellaiseksi kuin se oli, kartan värit ja päällyskytkimet mukaan lukien. **Valmis** pitää muutoksesi.

Versiosta **v1.44.0** alkaen Asetukset on jaettu **osioihin vasemmalla** yhden pitkän vierityksen sijaan —
napsauta osiota hypätäksesi suoraan siihen. Puhelimessa osiot muuttuvat ylälaidan sirurittiviksi. Toolkit
muistaa, missä osiossa olit viimeksi.

## 🚜 Kopioi asetukset toisiin leikkureihin 🧰

Kopioi tämän leikkurin Toolkit-asetukset **yhteen toiseen leikkuriin tai niihin kaikkiin kerralla** — kun ajat
usealla koneella samalla kartalla, asetat yhden ja kopioit sen sen sijaan, että toistaisit työn.

Rastita, mikä siirtyy:

| | |
|---|---|
| **Alue- ja leikkuuasetukset** | aluekohtaiset tarkkuusrajat, yhteysvahtien tilat ja leikkuuasetukset (korkeus, leikkuunopeus, terät, kuvio, väli, reuna) sekä yleiset leikkuuasetuksesi |
| **Turvallisuus, vahdit, karttavärit ja tuoreus** | koko Turvallisuus-paneeli sekä kuvakarttojen väriraja-arvot ja tuoreuden päiväraja-arvot |
| **Käytävän ajoasetukset** | esteiden tila, käytävän leikkuukorkeus, pyörien nosto |
| **Satelliittikuvan kohdistus** | paikalleen raahaamasi kuvasiirtymä |

**Tarkista, mitä kopioidaan** näyttää suunnitelman ennen kuin sitoudut. Mitään ei lähetetä millekään leikkurille —
leikkuri, joka ei ole yhteydessä, poimii asetukset seuraavalla yhdistämiskerralla. Latausasemaa, etälinkkiä,
kirjautumista, leikkuuhistoriaa ja peittoa ei koskaan kopioida, eikä myöskään tallennettua kuvakarttaa tai
leikattua maalausta: ne ovat sitä, mitä kukin kone oikeasti mittasi.

Alueasetukset osuvat kohdalleen alueittain, joten leikkurien on oltava samalla kartalla.

## 🩹 Varoitukset ja virheet 🧰

Se iso juttu ja syy, miksi moni asentaa Toolkitin. Se seuraa taustalla leikkurin tilaa *ja* sen virhekoodeja
ja puuttuu peliin automaattisesti — kuittaa vikoja, keskeyttää huonolla GPS:llä, jatkaa kun asiat palautuvat.
Se ei koskaan muuta sitä, mitä leikkuri *havaitsee*; se päättää, mitä seuraavaksi tapahtuu.

*(v1.46)* **Jokaisella vialla on oma kytkimensä ja oma uudelleenkäynnistysyritysten määränsä**, ryhmiteltynä
sen koneen osan mukaan, josta se tulee. Avaa luokka nähdäksesi, mitä kukin vika tarkoittaa, ja valitse, mitä
Toolkit tekee sen suhteen. **Pois** kytketty vika ei jää huomiotta — leikkuri pysähtyy silti ja sinua silti
hälytetään; sitä ei vain käynnistetä uudelleen puolestasi.

**Jotkin viat vaativat aina sinua** — nostettu, kallistunut, vaarallinen pudotus, rajojen ulkopuolella. Toolkit
ei lähetä leikkurille yhtään mitään sellaisen ollessa aktiivinen.

Se toimii vain Toolkitin ollessa käynnissä, minkä vuoksi aina päällä oleva palvelu on tärkeä.

Täällä sijaitsee myös **🛟 Nosta leikkuuyksikkö irrottautumiseen** — terän jumissa, leikkurin ollessa jumissa
tai pyörän luistaessa se nostaa leikkuuyksikön, jatkaa ja palauttaa korkeutesi puhtaan ajon jälkeen, yrityksille
asetetulla ylärajalla.

**🏠 Leikkuri palaa latausasemalle virheen sattuessa** on myös täällä. Se on asetus **itse leikkurissa** —
sama, joka virallisessa Lymow-sovelluksessa on — näytettynä ja asetettuna täällä, jotta molemmat sovellukset
ovat aina yhtä mieltä. Käytännössä se ohittaa automaattisen jatkamisen: leikkuri suuntaa kotiin sekunneissa
virheestä, kauan ennen kuin automaattisen jatkamisen odotus on ohi. Laita se pois, jos haluat mieluummin, että
Toolkit saa pysähtyneen leikkurin taas käyntiin paikan päällä.

👉 Täysi kuvaus, kaikki vaihtoehdot ja se, mitä se tarkoituksella jättää tekemättä:
**[Turvavahdit ja automaattinen palautuminen](Safety-Guards-and-Auto-Recovery-fi)**

## 💾 Kartat — varmuuskopioi ja palauta ✅

Varmuuskopioi nykyinen karttasi, **nimeä** varmuuskopiosi, **palauta** tallennettu kartta ja **kopioi kartta
kahden leikkurin välillä**, jotka jakavat saman RTK-tukiaseman. Varmuuskopiot ovat pilvipalautuspisteitä, joten voit
palauttaa ne samaan leikkuriin tai toiseen omistamaasi leikkuriin.

👉 **[Kartat, alueet ja varmuuskopiot](Maps-Zones-and-Backups-fi)**

## 📷 Kamera — signaalitasot 🧰

Kun live-kamera menettää kuvansa, se yhdistää itsestään uudelleen, ja Auto vaihtaa itse WiFin ja 4G:n välillä. Molempia ohjaavat tasot asetat tässä, **leikkurikohtaisesti**, ja ne tallennetaan Toolkitiin itseensä, joten jokainen selain ja laite, jolla kirjaudut, käyttää samoja tasoja ja päivitys säilyttää ne. Oletusarvot ovat täsmälleen se, mitä Toolkit teki ennen näitä säätimiä.

- **Vain WiFi — yhdistä uudelleen, kun WiFi-signaali on vähintään** (oletus -70 dBm). Laske sitä kohti -95 dBm, jos leikkurisi toimii heikolla signaalilla osassa pihaa eikä kamera koskaan palannut siellä itsestään.
- **Odota 4G-vähimmäissignaalia ennen jokaista 4G-yritystä** (oletuksena pois: kadonnutta 4G-kuvaa yritetään uudelleen 5 sekunnin välein). Kytke päälle, jotta jokainen yritys odottaa esiin tulevan liukusäätimen 4G-tasoa.
- **Auto — poistu WiFistä 4G:hen perusteella**: **Pudonneet kuvat** (oletus, 5 sekunnissa kuvan normaaliin nopeuteen verrattuna) tai **WiFi-signaali (dBm)**. Kumpikin valinta näyttää oman liukusäätimensä. Alle 3 kuvaa sekunnissa on aina syy vaihtaa.
- **Auto — palaa WiFiin, kun WiFi-signaali on vähintään** (oletus -70 dBm). Se pysyy aina vähintään 5 dBm poistumistason yläpuolella, jotta Auto ei voi pomppia edestakaisin; Toolkit kertoo, kun se siirtää toista pitääkseen välin.

Liukusäätimien yläpuolella oleva live-rivi näyttää leikkurin nykyisen WiFi- ja 4G-signaalin sekä Auto-WiFi-kuvan ollessa käynnissä sen kuvanopeuden ja pudonneet kuvat, joten valitset tason oikean luvun kanssa. **Palauta oletukset** palauttaa yhden leikkurin versiota 2.1.5 edeltävään toimintaan. dBm on signaalin voimakkuus: lähempänä nollaa on vahvempi, -65 dBm vahva, -95 dBm hyvin heikko.

## 🌍 Tili ✅

Kirjaudu sisään **miltä tahansa alueelta** — USA, Eurooppa, Sydney, Hongkong — ja otsikossa on
**Kirjaudu ulos** -painike alueen tai tilin vaihtamiseen. Jos leikkurisi ei näy luettelossa, syy on lähes aina
alue. Katso **[Ensimmäinen käyttökerta ja kirjautuminen](First-Run-and-Sign-In-fi)**.

## 🌙 Aja pimeällä valot päällä 🧰

Tämä on leikkurin oma **Ajovalotila** (sama asetus kuin Lymow-sovelluksessa), asetettuna täältä.
Toolkit kirjoittaa ikkunan **leikkuriin**, tarkistaa, että leikkuri otti sen vastaan, ja leikkuri
ajaa sitä sitten itse — oli Toolkit auki tai ei. *(v2.6-beta)*

Valitse **Tila**:

- **Kiinteät ajat** — asettamasi Alkaen- ja Asti-ajat.
- **Auringonlaskusta nousuun** — lasketaan joka päivä leikkurin omasta sijainnista (kartan origosta tai
  viimeisestä GPS-paikannuksesta), koska leikkurissa ei ole valoisuusanturia. **Marginaali** lisää minuutteja pimeää
  kumpaankin päähän: ikkuna avautuu niin monta minuuttia ennen auringonlaskua ja sulkeutuu niin monta minuuttia
  auringonnousun jälkeen (20–30 kattaa ilta- ja aamuhämärän). Paneeli näyttää tälle päivälle lasketun auringonlaskun, auringonnousun ja ikkunan.

Kummassakin tapauksessa valot syttyvät **vain, kun leikkuri oikeasti leikkaa tai ajaa** ikkunan
sisällä — ei koskaan sen odottaessa, ladatessa tai seistessä latausasemalla. **Ajo takaisin latausasemalle lasketaan
ajamiseksi**: leikkuri sytyttää valonsa koko kotimatkan ajaksi, koska silloin sen on nähtävä
latausaseman QR-koodi, ja valo sammuu, kun se on perillä.

Leikkuri pitää ikkunansa UTC-ajassa; Toolkit muuntaa sen Toolkitin **aikavyöhykkeestäsi**
(seuraava osio) kirjoituspäivänä ja kirjoittaa sen uudelleen, kun kesäaika muuttaa sitä. Aikataulun alla oleva rivi
**Tallennettu leikkuriin** näyttää, mitä leikkurissa oikeasti on, sinun ajassasi, ja
kertoo, jos kirjoitusta ei vahvistettu. Aikataulun poiskytkeminen tyhjentää vain Toolkitin
kirjoittaman ikkunan; Lymow-sovelluksessa asettamaasi ikkunaan ei kosketa.

**Manuaalinen** valon napautus kytkee sen heti, kamerassa tai **[Yleiskuvassa](Overview-Tab-fi)**.

## 🕐 Aikavyöhyke 🧰

**Aseta tämä aikaisin — se vaikuttaa paljon laajemmin kuin miltä näyttää.** Yksi vyöhyke hallitsee jokaista
aikaa, jonka Toolkit *näyttää* sinulle, ja jokaista aikaa, jonka mukaan se *toimii*:

- lokien ja tapahtumien aikaleimat
- **[leikkuukalenteri](Calendar-and-Scheduling-fi)** — mukaan lukien se, mille päivälle kukin leikkuu osuu
- ajat, joina **aikataulusi** laukeavat
- yllä oleva yövalon Mistä/Mihin -ikkuna
- aika, jona automaattiset **[päivitykset](Updating-fi)** asentuvat

Aseta se sille vyöhykkeelle, jolla **leikkurisi** on. Se ei ole aina sen puhelimen tai tietokoneen vyöhyke,
jolla satut Toolkitia katsomaan, eikä se ole sitä ajavan koneen vyöhyke — NAS tai palvelin on hyvin usein
asetettu UTC:hen.

**Huomioi kesäaika** — jätä tämä **päälle**, niin kello siirtyy vuodenaikojen mukana niin kuin alueellasi
tehdään, jolloin klo 20.00 pysyy klo 20.00:na kesällä ja talvella. Laita se **pois**, niin Toolkit pitää yhtä
kiinteää poikkeamaa UTC:stä ympäri vuoden: New York pysyy vyöhykkeessä UTC−05:00 heinäkuussakin. Paneeli näyttää,
millä poikkeamalla se juuri nyt on, ja varoittaa, kun kiinteä poikkeama on ajautunut tunnin päähän alueesi
kelloista.

## 🔋 Automaattinen lataus ✅

Palaa latausasemalle akun ollessa vähissä ja jatka sitten leikkuuta ladattuna. Tämä on oikea leikkurin asetus,
joten myös virallinen sovellus näkee sen.

## 🌐 Kieli 🧰

**Näytä Toolkit** yhdellä 17 kielestä: englanti (USA), englanti (UK), hollanti, saksa, ranska, espanja, tanska,
suomi, ruotsi, tšekki, slovakki, unkari, viro, latvia, liettua, italia ja portugali. Jokainen välilehti,
ohjeosoitin, viesti ja wikilinkki seuraa sitä, ja päivämäärät ja kellonajat kirjoitetaan niin kuin kielelläsi
kirjoitetaan.

Valinta **tallennetaan palvelimelle**, joten se on koko asennuksen vakioasetus — jokainen selain, puhelin ja
Home Assistant -paneeli, joka avaa Toolkitin, näyttää saman kielen. Voit valita sen myös kirjautumisruudussa
ennen sisäänkirjautumista. Sen vaihtaminen lataa sivun uudelleen.

Käännökset ovat yhteisön omistajien tarkastamia. Jos jokin ilmaisu näyttää väärältä, käytä Kieli-paneelin
**Ehdota parempaa sanamuotoa** -toimintoa — se avaa esitäytetyn raportin, jossa on kyseinen teksti.

## 📏 Yksiköt ✅

**Brittiläiset tai metriset** kaikelle näytetylle — tarkkuus jaardeina vs. metreinä, ala, leikkuukorkeus ja
niin edelleen.

## ⚙️ Leikkuuvalinnat ✅

Kolme oikeaa leikkurin asetusta, joista kukin näyttää **mihin leikkurisi on tällä hetkellä asetettu**, jotta
voit verrata niitä viralliseen sovellukseen.

| Asetus | Mitä se tekee |
|---|---|
| **Leikkaa sateella** | Leikkaako leikkuri sateella. Kun se on pois ja sadetta havaitaan, leikkuri palaa latausasemalle ja saat ilmoituksen — eikä sateen aikana laukeava aikataulu aloita leikkuuta. |
| **Latauksen seisontajarru** | Latausaseman seisontajarru: **Päällä** lukitsee leikkurin pyörät latauksen ajaksi, jottei se voi vieriä eikä sitä voi työntää pois latauskoskettimilta. **Pois** jättää ne vapaiksi. *(Nimeltään ”Charging lock” ennen versiota v1.48.1.)* |
| **Paluureitti latausasemalle** | Kotireitti. **Suora reitti** ajaa suoraan nurmikon yli takaisin; **Reunaa pitkin** kiertää sen sijaan alueen reunaa — pidempi, mutta pysyy rajalla. *(Uusi versiossa v1.48.1.)* |

Kaikki kolme tallennetaan **leikkuriin**, joten ne koskevat myös aikataulutettuja leikkuita ja virallisesta
sovelluksesta aloitettuja leikkuita. Kun muutat jotakin, Toolkit lukee sen takaisin leikkurilta ja ilmoittaa
sen tallennetuksi vasta, kun leikkuri vahvistaa sen.

> **Korjattu versiossa v1.48.1:** mikä tahansa näistä asetuksista, jonka arvo on ”nolla” — **Leikkaa sateella → Pois**, the
> **Latauksen seisontajarru** ja **Reunaa pitkin** — putosi matkalla leikkurille, joka
> sitten piti sen, mitä sillä jo oli. Niiden valinta näytti toimivan eikä muuttanut mitään. Ne astuvat
> voimaan nyt kunnolla.

Pudotusvalikot eivät enää näytä ”Valitse…” — kukin alkaa leikkurisi oikeasta asetuksesta. Kunnes leikkuri on
ilmoittanut sellaisen, säädin odottaa sen sijaan, että näyttäisi arvon, jota se ei ole varmistanut.

## 📱 Puhelin ja etäkäyttö 🧰

Ilmainen suojattu linkki, jolla tavoitat Toolkitin mistä tahansa — **ei tiliä luotavaksi, ei reitittimen
määrityksiä, ei porttiohjausta** — sekä **QR-koodi**, jolla lisäät sen puhelimesi aloitusnäytölle kuin
sovelluksen.

Osoite on **pysyvä**: se pysyy samana leikkurin tai Toolkitin uudelleenkäynnistyksen jälkeen, ja
**sen toimiva yhteys varmistetaan ennen QR:n näyttämistä**, joten et koskaan skannaa kuollutta linkkiä.

👉 **[Etäkäyttö ja puhelin](Remote-Access-and-Phone-fi)** — mukaan lukien mitä se merkitsee tietoturvalle ja
miten sen saa pois päältä.

## 🌱 Tuoreuden raja-arvot 🧰

Kuinka monta päivää ennen kuin alue muuttuu oranssiksi ja kuinka monta ennen kuin se muuttuu punaiseksi.
Käsitellään sivulla **[Kalenteri ja aikataulutus](Calendar-and-Scheduling-fi)**.

## 🛰 RTK-tarkkuus ja yhteysrajat 🧰

Kuinka tarkka GPS-paikannuksen on oltava ennen kuin Toolkit keskeyttää leikkurin, ja mitä pudonnut radioyhteys
tekee — molemmat asetettavissa **aluekohtaisesti tai kanavakohtaisesti**, ei vain yleisesti, sekä kummallekin
”ohita latausaseman lähellä” -etäisyys. Nämä säätimet ovat kartan **Tarkkuuskartta (🛰)**- ja **Yhteyskartta (📡)**
-asetuksissa, joissa näet ja valitset alueet.

👉 **[RTK- ja yhteyskartat](RTK-and-Link-Heat-Maps-fi)**

## 🔑 Ohjauspaneelin salasana

Itse verkkosivua suojaava salasana — erillään Lymow-tilistäsi. Se estää muita verkossasi (tai internetissä,
jos otit etälinkin käyttöön) ajamasta leikkuriasi. Valitse vahva salasana.

## 🔔 Päivitykset ✅

Uutta versiossa **v1.44.0**. Kertoo, kun uusi versio on saatavilla, ja Windowsissa, macOS:ssä ja Linuxissa voi
asentaa sen puolestasi.

| Säädin | Mitä se tekee |
|---|---|
| **Tarkista päivitykset** | Katso juuri nyt sen sijaan, että odottaisit seuraavaa ajastettua tarkistusta |
| **Kuinka usein** | Tunneittain, päivittäin, viikoittain, kuukausittain — tai ei koskaan |
| **Asenna päivitykset automaattisesti** | Oletuksena pois. Asentaa alla asettamaasi aikaan |
| **Asenna kello** | Kellonaika automaattisille asennuksille — valitse sellainen, jolloin leikkuri on yleensä latausasemalla |
| **Palautettava versio** | Palaa aiempaan versioon (vain v1.44.0 ja uudemmat) |

Se **ei koskaan asenna leikkurin ollessa työssä** — jos se leikkaa, on keskeytettynä, palaa latausasemalle tai
on matkalla, päivitys odottaa, kunnes se on latausasemalla tai valmiustilassa, sen sijaan että ohittaisi päivän.

**Asenna kello** toimii yllä olevan **Aikavyöhyke**-osiosi mukaan, ei sitä ajavan koneen kellon mukaan —
NAS tai palvelin on hyvin usein asetettu UTC:hen. Korjattu versiossa v1.45.0.

**Dockerissa** ja **Home Assistantissa** Toolkit ei voi korvata itseään, joten automaattisen asennuksen säätimet
ovat siellä piilossa sen sijaan, että näkyisivät tekemättä mitään: Docker päivittyy komennolla
`docker compose pull`, ja lisäosa päivittyy omalta sivultaan Home Assistantissa.

Vain oikeita julkaisuja tarjotaan; testiversioita ei koskaan mainosteta. Tarkistus kysyy GitHubin julkiselta
julkaisusivulta, mikä on uusin versio — mitään sinusta tai leikkuristasi ei lähetetä, ja voit kytkeä sen
kokonaan pois.

Docker ja Home Assistant näyttävät ilmoituksen, mutta ne päivitetään omalla tavallaan — katso
**[Päivittäminen](Updating-fi)**.

## Etkö löydä asetusta?

Jotkin asiat sijaitsevat siellä, missä niitä käytät, eivätkä Asetuksissa:

| Etsit | Se on täällä |
|---|---|
| Leikkuukorkeus, nopeus, kuvio, kulma, väli, leikkuujärjestys | **Leikkuuasetukset** kartalla — **[Leikkuuasetukset](Cutting-Settings-Explained-fi)** |
| Aluekohtainen terien nopeus, aluekohtaiset RTK-rajat | Karttapäällysten asetukset — **[RTK-kartat](RTK-and-Link-Heat-Maps-fi)** |
| Leikatun maalauksen väri ja tyhjennys | Kartan päällysrivi — **[Yleiskuva](Overview-Tab-fi)** |
| Kameran Wi-Fi/4G-valinta | **[Kauko-ohjaus-välilehti](Remote-Tab-fi)** |
| Kameran signaalitasot — uudelleenyhdistystaso, 4G-minimi, milloin Auto lähtee ja palaa | Kohta **Kamera** yllä |
| Aikataulut | **[Kalenteri](Calendar-and-Scheduling-fi)** |
