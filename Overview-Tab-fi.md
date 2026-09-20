🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt)

# 📊 Yleiskuva-välilehti

Pääruutusi: reaaliaikainen tila, kartta ja ne säätimet, jotka oikeasti liikuttavat leikkuria.

> **Kaksi merkintää, joita käytetään kaikkialla tässä wikissä**
> ✅ **Myös virallisessa sovelluksessa** — muuttaa oikeaa asetusta leikkurissa tai tililläsi, joten
> myös virallinen Lymow-sovellus näkee sen.
> 🧰 **Vain Toolkit** — virallinen sovellus ei osaa tätä. Se vaikuttaa silti oikeaan leikkuriisi, mutta
> vain silloin, kun Toolkit on käynnissä.

## Tilapalkki 🧰

Tiivis palkki näytön yläreunassa, joka näkyy myös koko näytön kameran ja kartan päällä:

- **RTK-tarkkuusneula** — vihreä = Kiinnitetty (senttimetritarkkuus), oranssi = Kelluva (likimääräinen), punainen = ei paikannusta — reaaliaikaisen luvun kanssa, esim. ±0,02 m. Väri on Toolkitin tuomio kahdesta lukemasta, leikkurin paikannuslipusta ja RTK-vastaanottimen omasta tuoreesta tilasta; kun ne ovat eri mieltä, neulan vihjeteksti kertoo, kumpi ratkaisi.
- **Akun** mittari ja prosentti.
- **Tila**sana — Leikkaa, Keskeytetty, Palaa latausasemalle, Lataa, Virhe ja niin edelleen.
- **Wi-Fi**- ja **4G**-kuvakkeet — kumpaa yhteyttä leikkuri oikeasti käyttää.

Kartan alla olevat tilakortit näyttävät samat asiat kokonaisuudessaan. **Tila**-kortissa on
pyöreä 💡-valopainike, sama kuin kamerassa (valaistu = päällä, tumma = pois, katkoviivainen = leikkuri
ei ole vielä ilmoittanut valonsa tilaa); napauta sitä kytkeäksesi valon, ja katso **[Kauko-ohjaus-välilehdeltä](Remote-Tab-fi)**,
miten Toolkit vahvistaa sen leikkurin kanssa. **WiFi / 4G** on yksi kortti: WiFi-rivi ensin,
4G-rivi sen alla.
- Nykyisen leikkuun **edistyminen %**.
- **📡 yhteysnopeus** — reaaliaikaiset bitit sekunnissa RTK-radioyhteydellä.

Jos yhteys Lymow-pilveen on huonossa kunnossa, otsikko kertoo sen rehellisesti —
”yhdistetään uudelleen…” tai ”toinen sovellus käyttää tätä tiliä”, kun jokin muu on ottanut sen
yhden ainoan yhteyden, jonka tilisi sallii (katso **[Vianmääritys](Troubleshooting-fi)**).

## Kartta 🧰

Oikeat RTK-alueesi piirrettyinä satelliitti- tai katukartan päälle.

- **Satelliittikuva** ja **Katukartta** kytkeytyvät toisistaan riippumatta. Laita **molemmat pois**,
  niin tausta piilotetaan kokonaan ja näkyvät vain alueesi — täysin verkotta ja paljon selkeämmin
  hitaalla yhteydellä. Sama valinta koskee kameranäkymien pikkukarttaa.
- **🔓 Lukitse / kohdista kuva** — satelliittikuvat ovat yleensä noin metrin verran väärässä paikassa. Avaa lukitus,
  **vedä kuvaa**, kunnes se on kohdakkain oikeiden alueidesi kanssa, ja lukitse se uudelleen. **Alueesi
  eivät koskaan liiku — vain taustakuva liikkuu**. Kohdistus on **yksi asetus sijaintia kohden**:
  kaikki sen pihan leikkurit, jokainen selain, kameran pienoiskartat ja puhelinlinkki käyttävät samaa (leikkuri,
  jolla ei ole sijaintia, jakaa yhden kohdistuksen koko tilille).
- Leikkuri, latausasema ja RTK-tukiasema piirretään **todellisessa koossaan** (leikkuri on 22 tuumaa
  leveä) ja pysyvät oikean kokoisina, kun zoomaat. Leikkuri liukuu pehmeästi GPS-päivitysten välillä
  sen sijaan, että hyppisi.
- **📷 Kamerakuvake** (oikeassa yläkulmassa) avaa livenäkymän poistumatta kartalta. Kamera ei ole enää pelkkä katselunäkymä: **Jatka / Keskeytä**, **Latausasemalle** (josta tulee **⚠ Kuittaa vika** vian sattuessa) ja **Peruuta tehtävä** ovat suoraan kuvassa, joten voit toimia näkemäsi perusteella — kuitata vian, lähettää latausasemalle, peruuttaa — sulkematta kameraa. Banneri kertoo, jos leikkuri on pysähtynyt vikaan. **Pidä kamera päällä** -kytkin (ponnahdusikkunassa ja sen koko näytön tilassa) pitää livenäkymän käynnissä, kun siirryt toiseen ikkunaan tai pienennät ikkunan, sen sijaan että se pysähtyisi säästääkseen dataa — se vaikuttaa vain tähän kameraan, ei koskaan kauko-ohjaukseen, ja 4G:llä se jatkaa mobiilidatan käyttöä ikkunan ollessa piilossa.
- **🎯 Keskitä leikkuriin** (heti kamerakuvakkeen alla) siirtää kartan leikkurin kohdalle ja zoomaa
  siihen — kun olet vierittänyt sivuun katsomaan koko tonttia tai olet zoomannut alueeseen etkä löydä
  konetta. Laivastotilassa, kun samalla kartalla on useita leikkureita, se avaa valitsimen, jotta valitset, mihin leikkuriin keskitetään; leikkuri, joka ei ole vielä ilmoittanut live-sijaintia, näytetään mutta himmennettynä. Se liikuttaa vain karttaa: leikkuriin ei kosketa, ja päällykset sekä kuvan kohdistus pysyvät
  ennallaan. Se zoomaa vain **lähemmäs**, joten napautus lähellä ollessasi keskittää uudelleen
  nykäisemättä sinua kauemmas, eikä se jatka seuraamista jälkeenpäin.

### Kartan päällykset

### Leikkurivalitsin

Yläreunan pudotusvalikko valitsee, mitä leikkuria Toolkit ohjaa — jokainen välilehti seuraa sitä. Nimen
perässä oleva sana kertoo kyseisen leikkurin tavoitettavuuden. **Versiosta v1.48.2** alkaen se tarkistetaan
uudelleen Toolkitia käyttäessäsi, ja yhteyden aikana se perustuu kyseiseltä leikkurilta oikeasti saapuvaan
dataan; sitä ennen se luettiin kerran käynnistyksessä eikä koskaan uudelleen, joten sillä hetkellä lepotilassa
ollut leikkuri saattoi näyttää **(offline)** koko sen ajan, jonka Toolkit oli käynnissä, vaikka sen
reaaliaikainen data oli näytöllä. Jos tilaa ei voida varmistaa, näytetään pelkkä nimi eikä sanaa, jonka
takana ei voida seistä.

Rivi kytkimiä säätää, mitä piirretään päälle. Kukin muistaa, jätitkö sen päälle.

| Päällys | Mitä se näyttää |
|---|---|
| **Leikattu** | Oikeasti leikattu ala, kuten leikkuri itse sen ilmoittaa — myös väliin jääneet läiskät |
| **🛰 Tarkkuuskartta** | Kuinka hyvä GPS-/RTK-paikannus on eri puolilla tonttiasi |
| **📡 Yhteyskartta** | Kuinka terve RTK-tukiaseman ↔ leikkurin radioyhteys on kussakin kohdassa |
| **🌱 Tuoreus** | Jokainen alue väritettynä sen mukaan, kuinka kauan sitten se on täysin leikattu |
| **📍 Virhemerkintä** | Pudottaa merkin kohtaan, jossa leikkuri kohtasi valitsemanne vikakoodin — koko laivaston laajuudelta |

**Tarkkuuskartta** ja **Yhteyskartta** saavat oman sivunsa:
**[RTK- ja yhteyskartat](RTK-and-Link-Heat-Maps-fi)**. **Tuoreus** käsitellään sivulla
**[Kalenteri ja aikataulutus](Calendar-and-Scheduling-fi)**.

### Leikattu-päällys tarkemmin

Tämä on se, joka näyttää sinulle **väliin jääneet raidat ja päällekkäisyyden**.

- Se maalaa **sen maan, jonka leikkuri ilmoittaa leikanneensa** — ei arvausta eikä ohutta jonoa
  näytepisteitä. Se käyttää leikkurin omaa selontekoa leikatusta alasta, samaa jonka Lymow-sovellus
  piirtää, ja siihen kuuluvat myös **alueen sisään jääneet leikkaamattomat läiskät**, jotka näkyvät
  läpi, jotta näet tarkalleen, mikä jäi väliin.
- Se **pysyy mukana leikkuun ollessa yhä käynnissä**, joten voit katsella nurmikon täyttyvän sen sijaan,
  että odottaisit leikkuun loppua.
- Vain siellä, missä leikkuri oikeasti leikkaa (alueidesi sisällä), **sininen** siellä, missä se ajaa
  käytävän läpi, ja **ei koskaan** kieltoalueiden sisällä eikä avoimen maan yli.
- **Maalaus näyttää vain sen, minkä leikkurisi ilmoitti leikanneensa.** Versioon v1.48.1 asti alue
  täytettiin umpinaiseksi sillä hetkellä, kun leikkuri sanoi saaneensa sen valmiiksi — mikä kattoi maata,
  jolle leikkuri ei koskaan yltänyt: esteiden ympäryksen, ohittamansa raidat, kulmat joihin se ei päässyt.
  **Versiosta v1.48.2** alkaen tuo koko alueen täyttö on poissa, joten valmiiseen alueeseen voi jäädä oikeita
  aukkoja. Se on tarkoituksellista: aukko kartalla on aukko nurmikolla. Se koskee sekä tavallisia että
  ristileikkuita.
- Se näyttää **nykyisen leikkuukerran** ja säilyy keskeytysten ja leikkuun aikaisten latausten yli.
- **Versiosta v1.47 alkaen uusi leikkuu tyhjentää maalauksen vain niiltä alueilta, jotka kyseinen leikkuu
  oikeasti leikkaa** — tuli se sitten Toolkitista, virallisesta sovelluksesta tai aikataulusta. Leikkaa etupiha,
  niin takapiha pysyy tarkalleen niin kuin sen jätit. Ennen versiota v1.47 mikä tahansa leikkuu tyhjensi
  kyseisen leikkurin koko kartan.
- **Ristileikkuun ylittävä leikkuupyyhkäisy maalataan omalla värillään** (oletuksena oranssi) ensimmäisen
  pyyhkäisyn päälle, joten raita, jota se ei ole vielä saavuttanut, näkyy silti leikattuna alta ja erottuu.
  Väri ja sen läpinäkyvyys asetetaan **Ristileikkuu**-valintaruudun vierestä — katso
  [Leikkuuasetukset](Cutting-Settings-Explained-fi). Molemmat värit jäävät kartalle leikkuun jälkeen,
  myös peruutuksen ja latausasemalle palaamisen jälkeen.
- Kytkimen vieressä oleva **värinäyte** on elävä ruutu, joka näyttää valitsemasi maalausvärin;
  napsauta sitä vaihtaaksesi sen. Valintasi tallennetaan selainten yli.
- **🗑️-painike** pyyhkii maalauksen käsin. Tuo pyyhintä on **pysyvä** — se ei ilmesty myöhemmin uudelleen
  ja säilyy uudelleenkäynnistyksissä — kunnes leikkaat uudelleen.
- Kytkimen laittaminen **pois vain piilottaa** maalauksen. Tallennus jatkuu taustalla.
- Säilytetään **leikkurikohtaisesti** ja säilyy vierityksen, zoomauksen, uudelleenyhdistämisten,
  sovelluksen uudelleenkäynnistysten ja leikkurin vaihtamisen yli.

**Virallisesta Lymow-sovelluksesta aloitetut leikkuut.** Kun leikkuu aloitetaan virallisesta sovelluksesta —
tai sen sisällä asetetulla aikataululla — leikkuri ei koskaan kerro Toolkitille, mitkä alueet kyseinen leikkuu
kattaa; se ilmoittaa alueet vasta saatuaan ne valmiiksi. Toolkitista aloitetut leikkuut eivät kärsi tästä.
Käytännössä: jos sovelluksesta aloitettu leikkuu peruutetaan kesken, Toolkit ei osaa sanoa, mille alueelle tuo
osittainen maalaus kuuluu, joten se tyhjennetään seuraavan leikkuun alkaessa eikä säilytetä. Valmistuvat alueet
tallennetaan oikein kummassakin tapauksessa.

### Virhemerkintä yksityiskohtaisesti 🧰

**📍 Virhemerkintä**-kytkin pudottaa värillisen, napautettavan **merkin kartalle täsmälleen siihen kohtaan, jossa leikkuri kohtasi vian** — näin voitte kävellä suoraan nurmikkonne ongelmakohtaan sen sijaan, että arvailisitte, missä virhe tapahtui.

- Avatkaa sen **⚙️** ja valitkaa **virhe- tai varoituskoodit**, jotka teitä kiinnostavat (esimerkiksi *E44 — Puskuri jumissa*). Luettelo on sama vikaluettelo, jonka leikkuri raportoi, joten se ei koskaan poikkea. Painakaa **＋** lisätäksenne koodin, **✕** poistaaksenne sen ja sitten **Tallenna**.
- Koodit ja merkin väri ovat **yleisiä — ne koskevat jokaista leikkuria**. Tämä on Laivastotila: jokaisen leikkurin viat näkyvät **reaaliajassa** yhdellä yhteisellä kartalla, ja jokainen merkki on **merkitty sen leikkurin nimellä**, joka sen aiheutti (viekää osoitin merkin päälle tai napauttakaa sitä nähdäksenne, mikä se on), joten päällekkäiset merkit eivät ole koskaan monitulkintaisia.
- Vain viat, jotka tapahtuvat **sen jälkeen, kun kytkette päällyksen päälle**, merkitään — vanhempia vikoja ei merkitä takautuvasti. Sen sammuttaminen ja uudelleen kytkeminen aloittaa laskennan alusta.
- Jos leikkurilla **ei ole aktiivista satelliittipaikannusta** vian tapahtumahetkellä — valmiustilassa, telakassa tai juuri kun se pysähtyi —, merkki käyttää kyseisen leikkurin **viimeisintä tunnettua sijaintia** ja merkitään **likimääräiseksi** (katkoviivareunus ja `~` nimiössä). Se ei koskaan keksi sijaintia.
- Jokainen merkitty vika kirjataan myös **Tapahtumalokiin** leveys- ja pituusasteineen, joten merkit **palaavat uudelleenlatauksen jälkeen**.
- Yksi **merkin väri** kaikille vioille, asetettu ⚙️-valikossa kuten muutkin kartan värit, ja tallennettu eri selainten välillä. Napauttakaa merkkiä nähdäksenne leikkurin, koodin, ajan ja tarkan sijainnin.

### Kartta muistaa, mihin sen jätit *(v1.47)*

Vieritys ja zoomaus säilytetään **leikkurikohtaisesti**, joten Toolkitin avaaminen vie sinut takaisin sinne,
missä olit, sen sijaan että nykäisisi ulos koko pihaan. Koko näytön painikkeen alla oleva **🔄️-painike**
nollaa näkymän takaisin koko pihaan.

### Leikkuukulman esikatselu ✔️

Kun valitset useita alueita kerralla, leikkuukulman ja ristileikkuun esikatselut piirtävät **kunkin
alueen oman kulman** sen sijaan, että pakottaisivat yhden yhteisen kulman kaikkiin — joten monialueinen
shakkiruutuesikatselu on oikeasti tarkka.

### Leikattavien alueiden valinta ✅

Valitse alueet napauttamalla niitä kartalla.

- **Ei keinotekoisia rajoituksia.** Toolkit antaa valita ja leikata **minkä tahansa** alueen — myös
  useamman kartan alueita ja juuri virallisessa sovelluksessa yhdistämiäsi alueita, joilla ei vielä ole
  nimeä. Se ei himmennä eikä estä alueita ”ei tavoitettavina”. Alue on leikattavissa aina, kun **leikkuri**
  on ottanut sen käyttöön — sama sääntö, jota virallinen sovellus käyttää. Jos leikkuri ei oikeasti pääse
  jonnekin, *se* ilmoittaa ”Aluetta ei tavoiteta” — se päätös kuuluu Lymow-laiteohjelmistolle, ei Toolkitille.
- **Nimeä alue uudelleen — ilman Bluetoothia.** Valitse yksi alue ja paina **Nimeä uudelleen…**. Uusi nimi
  menee leikkurille pilven kautta (samaa kanavaa käyttää virallinen sovellus), ja Toolkit **lukee kartan
  takaisin** varmistaakseen, että se astui voimaan, ennen kuin sanoo valmis. Kätevä juuri yhdistetyn alueen
  nimeämiseen. Uudelleennimeäminen näkyy myös virallisessa sovelluksessa.

Lisää: **[Kartat, alueet ja varmuuskopiot](Maps-Zones-and-Backups-fi)**.

## Kelluva ohjauspalkki 🧰 — tämä liikuttaa oikeaa leikkuria

Kolme isoa painiketta kiinnitettynä näytön alareunaan, joten ne pysyvät paikoillaan vierittäessäsi:

- **Leikkaa / Keskeytä / Jatka** — yksi painike, joka seuraa leikkurin tilaa. Jos leikkuu **katkesi kesken** —
  se palasi lataamaan tai sen oma virhepaluu vei sen kotiin — tässä lukee **Jatka**, ei Aloita leikkuu, koska
  tehtävä ei ole valmis. (Aloita leikkuu aloittaisi täysin uuden leikkuun ja heittäisi loput leikkuusta menemään.)
  Kun leikkuri **ajaa latausasemalle**, ainoa vaihtoehto on **Keskeytä**.
- **🏠 Latausasemalle** — lähettää sen kotiin ja tarjoaa *lataa ja jatka* tai *asemalle ja peruuta*. Se
  muuttuu automaattisesti **⚠ Kuittaa vika** -painikkeeksi, kun leikkurilla on virhe, joten voit kuitata sen
  samasta kohdasta.
- **Peruuta tehtävä** — pysäyttää leikkuun siihen paikkaan menemättä latausasemalle. Se pysyy käytettävissä
  latausasemalla odottavalle keskeneräiselle leikkuulle, jotta voit heittää sen pois sen sijaan, että jatkaisit sitä.

Keskeneräinen leikkuu näkyy myös tilassa **Leikkuu odottaa** sekä se, kuinka pitkälle se ehti, edellisen leikkuun
tuloksen sijaan.

**Tämän sivun hälytykset koskevat vain virheitä** — leikkurin virheitä ja varoituksia sekä Toolkitin yrityksiä
kuitata ne ja jatkaa niistä. Rutiinitapahtumat (leikkuu alkoi, palasi asemalle, asetukset kirjoitettu) menevät
**[Tapahtumalokiin](Advanced-Data-Tab-fi)** keskeyttämättä sinua.

Jokainen merkittävä toiminto (Aloita, Peruuta, Latausasemalle) pyytää ensin nopean vahvistuksen, ja
vahvistukset ilmestyvät **näytön keskelle**, jotta ne eivät voi piiloutua minkään taakse.

## Leikkuuasetukset ✂️

Kartan **Leikkuuasetukset**-painike avaa kaiken siitä, *miten* se leikkaa — korkeuden, nopeuden, välin,
terien nopeuden, kuvion, kulman, leikkuujärjestyksen, reunakierrokset, esteiden käsittelyn — ja mukana on
reaaliaikainen esikatselu leikkuuraidoista, kun raahaat liukusäätimiä. Yksi **Tallenna kaikki asetukset**
-painike pitää kaiken tallessa, ja leikkuri käyttää niitä seuraavasta leikkuustasi alkaen.

On yksi sääntö, joka ratkaisee, tallentuuko asetus tietyille alueille vai kaikkeen, ja se kannattaa
ymmärtää ennen kuin muutat mitään:

👉 **[Leikkuuasetukset selitettynä](Cutting-Settings-Explained-fi)**

## Monikertaleikkuu (kiinniotto) ⧉ 🧰

Pitkälle tai ylikasvaneelle ruoholle: leikkaa valitut alueet **useaan kertaan yhdellä ajolla**, kukin kerta
**omalla leikkuukorkeudellaan**, jotta lyhennät ruohon vähitellen etkä leikkaa sitä kaljuksi.

- Laita päälle **⧉ Monikertaleikkuu (kiinniotto)** kartan säätimien alta.
- Raahaa **Kertojen määrä** (1–9) — niin monta leikkuukorkeuspalkkia ilmestyy, yksi kutakin kertaa kohti.
- Rastita halutessasi **Leikkaa jokainen kerta eri kulmassa** siistimmän ristikkoviimeistelyn saamiseksi.
- **Reuna** säätää, milloin reuna leikataan: **Joka kerta** (oletus), **Vain ensimmäinen kerta** tai
  **Vain viimeinen kerta**.
- Jokainen kerta voi kantaa myös oman **leikkuulinjojen välinsä**, **leikkuunopeutensa**, **terien nopeutensa**
  ja **kuvionsa** — ei vain korkeutta. Jokainen kerta asetetaan leikkurille ja vahvistetaan ennen kuin se
  alkaa leikata, ja jos jotakin kertaa ei saada asetettua, ajo **pysähtyy ja kertoo, mikä asetus epäonnistui**
  sen sijaan, että leikkaisi sen edellisen kerran asetuksilla.
- Paina **Aloita leikkuu**. Se toimii **tietokoneellasi** — voit sulkea sivun. Edistymiskortti näyttää
  **Kerta X/N** ja kokonaisprosentin.
- **Se ei aja kotiin kertojen välissä.** Leikkuri palaa normaalisti latausasemalle heti leikkuun päätyttyä;
  kertojen välissä tuo reissu ei leikkaisi mitään, joten Toolkit jatkaa seuraavaa kertaa siitä, missä leikkuri
  seisoo. Jos akku on oikeasti vähissä, sen sallitaan lähteä lataamaan tavalliseen tapaan.
- Tallennettu leikkuukorkeutesi ja -kulmasi **palautetaan automaattisesti**, kun ajo päättyy tai peruutetaan.

## Käytä useita karttoja 🧩 🧰

Aseta toisen tallennetun kartan alueet nykyisen päälle, napauta alueita **molemmilta** kartoilta haluamassasi
järjestyksessä ja leikkaa ne kaikki yhdellä ajolla. Molempien karttojen on käytettävä samaa latausasemaa ja
RTK-tukiasemaa, jotta ne kohdistuvat. Virallinen sovellus ei osaa leikata karttojen yli lainkaan.
Katso **[Kartat, alueet ja varmuuskopiot](Maps-Zones-and-Backups-fi)**.

## Usean leikkurin turvallisuus 🔒 🧰

Jos sinulla on useampi leikkuri, kunkin leikkurin kartta pidetään erillään. Leikkuria vaihtaessa näkyy
**”Ladataan tämän leikkurin nykyistä karttaa…”**, kunnes kyseisen leikkurin oma reaaliaikainen kartta on
saapunut, joten komentoa ei voi koskaan lähettää toisen leikkurin karttaa vasten — mikä voisi saada robotin
kadottamaan sijaintinsa.

## Valmistuminen, historia ja ilmoitukset 🧰

- **Tarkka valmistuminen.** Kun leikkuu päättyy, Toolkit lukee leikkurin **oman tehtävän loppuraportin** —
  joten saat tarkan valmistumisprosentin ja sen, **Valmistuiko** se vai **Peruutettiinko** se, ei arviota.
  Jokainen valmis leikkuu (prosentti, ala, ajoaika) tallennetaan historiaasi.
- **Ilmoitukset** heti kun leikkuri alkaa leikata, keskeyttää, jatkaa, suuntaa takaisin latausasemalle tai
  alkaa ladata — sekä leikkurin omat hälytykset, kuten sade havaittu → palaa latausasemalle, latausongelma ja
  uusi laiteohjelmisto saatavilla.

## Reaaliaikainen diagnostiikka 🧰

Kartan alla: **moottorin ja terien tila** (ylikuumeneminen, jumi/vastus, ylivirta, jumissa, nosto/kallistus)
selkeällä kielellä, sekä **RTK/GPS**- ja **verkko-/mobiili**lukemat. Koko valikoima on kohdassa
**[Lisätiedot](Advanced-Data-Tab-fi)**.
