🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt)

# Leikkuuasetukset selitettynä

Avaa **Leikkuuasetukset** kartalta **[Yleiskuva-välilehdellä](Overview-Tab-fi)**. Kaikki on
liukusäätimillä (helppo puhelimella), ja **reaaliaikainen leikkuukulman esikatselu** piirtää leikkuuraidat
alueillesi samalla kun vedät.

Yksi **Tallenna kaikki asetukset** -painike tallentaa koko paneelin, ja valintasi **muistetaan** —
ne eivät palaa vanhoihin arvoihin, ja ne säilyvät myös uudessa selaimessa.

> **Mikään täällä ei muuta jo käynnissä olevaa leikkuuta.** *(v1.47.1)* Leikkuri tallentaa nämä
> asetukset ja käyttää niitä **seuraavasta** leikkuusta alkaen — näin kone toimii, ei Toolkitin
> rajoitus. Kokeillaksesi eri asetusta nyt leikattavaan nurmeen: pysäytä leikkuu, tallenna ja
> käynnistä se uudelleen. Aiemmissa versioissa oli **Käytä leikkurissa** -painike, joka antoi ymmärtää toisin; se on
> poistettu, samoin kuin jako ”live”- ja ”kartta”-asetuksiin.

---

## 🔑 Se yksi sääntö, joka ratkaisee, minne asetus menee

> **Ei valintaa → asetukset ovat YLEISIÄ, kaikille alueille.**
> **Alueita valittuna kartalta → vain arvot, jotka POIKKEAVAT yleisistä, tulevat noiden alueiden
> mukautetuiksi asetuksiksi.** Kaikki muu seuraa edelleen yleisiä.

Se on sama sääntö, jota virallinen sovellus käyttää. Se kattaa korkeuden, nopeuden, kulman, kuvion, ristileikkuun,
linjavälin, reunan ja esteasetukset.

**Yleisten asetusten tallentaminen, kun joillakin alueilla on mukautuksia, kysyy, mitä tehdä** *(v1.51.7)*:
**Säilytä mukautetut** — jokainen alue säilyttää vain ne arvot, jotka se on mukauttanut; jokainen muu asetus jokaisella
alueella seuraa uusia yleisiä. **Ohita alueiden asetukset** — alueiden mukautetut asetukset poistetaan
leikkurista, jolloin kaikki alueet käyttävät yleisiä, ja tulosruutu näyttää, mitä leikkuri todella säilytti.

**Toolkit ja virallinen sovellus jakavat yhdet asetukset.** Molemmat lukevat ja kirjoittavat samat
yleiset ja aluekohtaiset asetukset leikkuriin, ja viimeinen tallennus voittaa aluekohtaisesti. Toolkitissa tallennettu
yleisasetus näkyy sovelluksessa; sovelluksessa muutetun yleisasetuksen Toolkit poimii seuraavan
kerran, kun leikkuri lähettää karttansa.

Alueet, joilla on eri asetukset, **leikataan yhdessä samalla ajolla** — jokainen alue kantaa omat asetuksensa
leikkurissa, joten ajoa ei tarvitse jakaa osiin.

Aluekohtaiset asetukset ✅ **tallentuvat leikkuriin**: leikkuulinjojen väli, kuvio, ristileikkuun kulma, leikkuu-
järjestys, reunakierrokset ja niiden suunta, kieltoalueen kierrokset, esteiden tunnistus, reunan seuranta, ulompi
purkaus, leikkuukorkeus, leikkuunopeus ja terien nopeus tallentuvat kaikki valitsemallesi alueelle. Alueet, joita
et ole mukauttanut, seuraavat yleisiä asetuksiasi ja muuttuvat niiden mukana. **Kartta-asetusten skannaus**
(Asetukset → Lisäasetukset) luettelee jokaiselle alueelle, mitä se itse tallentaa ja millä asetuksilla se leikkaa.

---

## Leikkuuasetukset ✅

Nämä ovat oikeita leikkurin asetuksia, joten myös virallinen Lymow-sovellus näkee ne. Kaikkia niitä käytetään
seuraavasta leikkuustasi alkaen.

| Asetus | Huomiot |
|---|---|
| **Leikkuukorkeus** | Leikkuuyksikön korkeus. |
| **Leikkuunopeus** | Kuinka nopeasti se ajaa leikatessaan. |
| **Leikkuulinjojen väli** | **25 / 30 / 35 cm** — arvot, jotka leikkuri hyväksyy. |
| **Terien nopeus** | **Eco · Vakio · Teho · Turbo**, näytetään neljänä painikkeena, joista asetuksesi on korostettuna *(v1.47.1)* — katso alta. |

**Käytäväajo** on paneelin alaosassa omalla otsikollaan: **Leikkuukorkeus käytävillä**,
**Esteiden tunnistus käytävillä** (oletuksena **Älykäs**) ja **Nosta omnipyörät käytävillä**. Nämä määrittävät
käytävät itse, joten ne koskevat koko laitetta — ne ovat voimassa riippumatta siitä, onko alueita
valittuna. Toolkit tallentaa ne ja **ottaa ne käyttöön joka leikkuun alussa**, joten ne eivät voi
hiljaa palautua leikkurin oletusarvoihin.

### Terien nopeus on taso, ei kierrosluku

Leikkuri hyväksyy **neljä terätasoa** — **Eco**, **Vakio**, **Teho** ja **Turbo**. Versiosta
v1.47.1 alkaen ne ovat neljä painiketta paneelin poikki, ja valittuna oleva on korostettuna, joten näet
terien nopeuden avaamatta mitään.

Toolkit näyttää tarkoituksella vain nimet. Aiemmat versiot tarjosivat kierroslukuarvon (3000–6000),
jonka leikkuri rajasi maksimiinsa — eli terä pyöri **jatkuvasti Turbolla**
riippumatta siitä, mitä asetit. Se on korjattu; jos asetit kierrosluvun vanhassa versiossa, se siirretään
vastaavalle tasolle.

(**Mitattu** kierrosluku, jolla terä oikeasti pyörii, on erillinen, todellinen lukema — se on
**[Lisätiedot](Advanced-Data-Tab-fi)**-diagnostiikassa.)

### Aluekohtainen terien nopeus ✅

Voit asettaa terätason **aluekohtaisesti**, ja se tallentuu leikkuriin kyseisen alueen muiden
asetusten kanssa, valmiina alueen seuraavaa leikkuuta varten.

---

## Kartta-asetukset ✅ *(tallennetaan karttaan, kun alueita ei ole valittu)*

Nämä kirjoitetaan itse karttaan, samalla huolellisella tavalla kuin virallinen sovellus tekee sen:

> **Leikkurin on oltava valmiustilassa**, ja **vain muuttamasi kirjoitetaan** (lue-yhdistä-kirjoita) — joten
> yhden asetuksen tallentaminen ei voi vahingossa nollata muita.

| Asetus | Vaihtoehdot |
|---|---|
| **Leikkuukulma** | **Optimoitu** tai kiinteä kulma 0–180° |
| **Ristileikkuun kulma** | Ristikkäiskulma, jota Shakkiruutu käyttää |
| **Ristileikkuun väri** | Väri, jolla kartta maalaa ristikkäisen kerran (v1.47) |
| **Ristileikkuun läpinäkyvyys** | Kuinka läpinäkyvä väri on, jotta voit verrata kahta kertaa (v1.47) |
| **Leikkuulinjojen väli** | **25 / 30 / 35 cm** (arvot, jotka leikkuri hyväksyy) |
| **Leikkuujärjestys** | **Keskiosa ensin**, **Reuna ensin** tai **Vain keskiosa** |
| **Reunakierrokset** | Kuinka monta reunakierrosta |
| **Reunan suunta** | **Myötäpäivään**, **Vastapäivään** tai **Satunnainen** |
| **Kieltoalueen reunakierrokset** | Kierrokset kieltoalueiden ympäri |
| **Esteiden väistö** | Päällä/pois |
| **Esteiden tunnistus reunalla** | Päällä/pois |
| **Reunan seuranta** | **Tarkka** tai **Siirtymä** |
| **Ulompi purkaus** | Päällä/pois |

**Jokainen näistä vahvistetaan leikkurilta kirjoituksen jälkeen** — mukaan lukien asetukset, jotka on asetettu
”pois”- tai nolla-arvoon. Sillä on merkitystä: ne katosivat ennen hiljaa matkalla
leikkuriin, joten ”Reuna ensin” -valinta (tai jonkin poiskytkentä) näytti tallentuvan mutta ei koskaan
tullut oikeasti voimaan. Jos kirjoitus ei vahvistu, Toolkit kertoo sinulle onnistumisen väittämisen sijaan.

---

## 🎨 Leikkuukuvio ✅

| Kuvio | Mitä se tekee |
|---|---|
| **Siksak** | Tavallinen edestakainen. |
| **Shakkiruutu** | Ristileikkuu / shakkiruutu — kaksi ristikkäistä kertaa valitsemallasi ristikkäiskulmalla. |
| **Mukautuva siksak** | Siksak, joka mukautuu alueen muotoon. |

Shakkiruutukuvio lähetetään täsmälleen sillä asetusten yhdistelmällä, jonka leikkuri tarvitsee
tehdäkseen molemmat ristikkäiset kerrat oikein — varmistettu oikealla laitteella. Jos Shakkiruutu ei koskaan
näyttänyt toimivan sinulla aiemmin, tästä syystä.

### Näe, mitä ristikkäinen kerta peitti *(v1.47)*

Ristileikkuu leikkaa saman alueen **kahdesti, kahteen suuntaan**. Molemmat maalattiin ennen samalla
vihreällä, joten ei ollut mitään keinoa nähdä, oliko toinen kerta jättänyt raidan väliin.

Ristikkäinen kerta maalataan nyt **omalla värillään** — oletuksena oranssilla — ensimmäisen päälle.
Missä tahansa se ei ole vielä ehtinyt, alla näkyy silti leikattu jälki, joten väliin jäänyt kohta erottuu, kun sille
vielä kannattaa tehdä jotain.

Sekä väri että **kuinka läpinäkyvä se on** ovat aivan **Ristileikkuu**-valintaruudun vieressä, sekä täällä että
monikertaleikkuun paneelissa. Se on yksi asetus: muuta sitä kummassa tahansa paikassa, niin toinen seuraa. Laske
läpinäkyvyyttä nähdäksesi ensimmäisen kerran toisen läpi ja verrataksesi niitä.

Molemmat värit pysyvät kartalla leikkuun jälkeen — valmiin leikkuun, peruutetun leikkuun ja
latausasemalle paluun läpi. Uuden leikkuun aloittaminen tyhjentää maalin **vain niiltä alueilta, jotka leikkuu oikeasti leikkaa**;
kaikki muu pysyy sellaisena kuin jätit sen. 🗑️-painike tyhjentää edelleen kaiken kyseiseltä leikkurilta.

> **Korjattu versiossa v1.47.1:** versiossa v1.47.0 tämä väri saattoi ilmestyä leikkuuseen, joka **ei** ollut ristileikkuu —
> kartta maalasi vihreää leikkurin leikatessa ja väritti sitten osan siitä oranssiksi koneen taakse. Se
> tulkitsi tavallisen kertojen rajan (sisäosasta reunakierroksiin tai siirtymisen seuraavalle
> alueelle) ristikkäisen kerran alkamiseksi. Ristikkäisväriä käytetään nyt vain siellä, missä alue on
> oikeasti asetettu ristileikkuuseen. Jos sinulla on tästä oranssia, se tyhjenee itsestään, kun päivität — 
> leikkuupeittoosi tämä ei vaikuta.

---

## ⧉ Monikertaleikkuu (kiinnikurominen) 🧰

Korkealle tai ylikasvaneelle nurmelle — leikkaa samat alueet useaan kertaan yhdellä ajolla ja tuo nurmi alas
vähitellen sen sijaan, että ajaisit sen liian lyhyeksi. Täydet tiedot **[Yleiskuva-välilehden](Overview-Tab-fi)** sivulla.

**Jokainen kerta kantaa omat kolme asetustaan:**

| Kerta kohti | |
|---|---|
| **Leikkuukorkeus** | kuinka matalalle kyseinen kerta menee |
| **Leikkuunopeus** | hitaampi leikkaa paremmin paksussa nurmessa ja on hellävaraisempi terämoottorille |
| **Terien nopeus** | Eco / Vakio / Teho / Turbo kyseiselle kerralle |
| **Leikkuulinjojen väli** | kuinka kaukana toisistaan kyseinen kerta piirtää linjansa (25/30/35 cm) — aja alussa leveämmällä päämassan poistoon, tiukemmalla viimeistelyssä |

Näin kaksikertainen ajo voi ryömiä ensimmäisen kerran läpi Turbolla ja korkeudella 4", ja viimeistellä sitten nopeammin ja hiljaisemmin
korkeudella 2". Normaalit asetuksesi palautetaan automaattisesti, kun ajo päättyy.

**Yhtä lataussykliä suuremmat alueet toimivat.** Jos akku tyhjenee kesken kerran, leikkuri palaa latausasemalle,
lataa ja viimeistelee kyseisen kerran itse (sen automaattinen lataus ja jatko -toiminto) — ajo pysyy odottamassa,
ja seuraava kerta lähetetään vasta, kun nykyinen kerta oikeasti päättyy. Yleiskuva näyttää
”Kerta 1/2 odottaa — ladataan”, kun se odottaa. Jos automaattinen lataus ja jatko on kytketty pois leikkurista,
ajo odottaa latausasemalla, kunnes jatkat keskeneräisen kerran itse.

### Ristileikkaa kerta

Aseta se **itse monikertaleikkuun paneelissa**, kohdassa Reuna — rastita **Lisää ristileikkuukerta (shakkiruutu)** ja valitse:

- **Vain viimeinen kerta** — tavanomainen valinta. Tavalliset kerrat tuovat nurmen alas; viimeistelykerta on
  ristileikkuu lopullisella korkeudellasi.
- **Vain ensimmäinen kerta**
- **Joka kerta**

Ristikkäiskulma asetetaan myös siinä samalla. Ristileikkuukerta vaihdetaan automaattisesti **Optimoituun** leikkuu-
kulmaan, koska shakkiruutukuvio vaatii sen tällä leikkurilla — kiinteä kulma saa sen
leikkaamaan yhden kerran ja palaamaan latausasemalle. Normaali kuviosi palautetaan, kun ajo päättyy.

**Tavallisten kertojen leikkuukulma** antaa ei-ristikkäisten kertojen käyttää kiinteää kulmaa silloinkin, kun
ristileikkaat, ja **Leikkaa jokainen kerta eri kulmassa** viuhkoo kerrat *kulmastasi* (ei
0°:sta). Tuo valintaruutu ei ole käytettävissä vain silloin, kun mistään ei ole kääntää — Optimoitu kulma ilman
ristileikkuukertaa.

## 🔄 Säädä leikkuukulman poikkeamaa — älä koskaan aja samoja raitoja kahdesti 🧰

**Monikertaleikkuun** vieressä Kartta-välilehdellä on **Säädä leikkuukulman poikkeamaa**. Ota se käyttöön, niin leikkuri
**siirtää leikkuukulmaansa hieman jokaisen valmistuneen leikkuun jälkeen**, joten se ei koskaan leikkaa samaan suuntaan
kahdesti peräkkäin — lopputulos tasoittuu ja urien muodostuminen on epätodennäköisempää.

Se toimii **aluekohtaisesti, aivan kuten jokainen muu leikkuuasetus**: **valitse alueet** kartalta asettaaksesi sen
vain niille alueille, tai **älä valitse mitään** asettaaksesi **oletuksen kaikille muille alueille**. Mukauttamasi alue
voittaa aina oletuksen.

- **Käännä joka leikkuulla** — kuinka monta astetta kutakin leikkuuta siirretään (**1–179°**). Kulma kiertyy ympäri 180°:ssa.
- **Optimoiduksi** asetettu alue kääntyy siitä suunnasta, jonka leikkuri valitsisi, joten jopa automaattista kulmaa käyttävät
  alueet vaihtelevat.
- **Shakkiruutu**- ja **Mukautuva siksak** -alueet jätetään rauhaan — nuo kuviot valitsevat oman
  suuntansa.
- **Nollaa kääntö** palauttaa kunkin kyseisen alueen sen alkuperäiseen kulmaan; sen jälkeen kääntö jatkuu siitä eteenpäin.

Se toimii Monikertaleikkuun (kiinnikurominen) **sijasta**, ei sen rinnalla. **[Aikatauluttajalla](Calendar-and-Scheduling-fi)**
on sama idea toistuville leikkuille: **Käännä leikkuukulmaa joka ajolla** antaa nyt valita käännön
ajoa kohti (1–179°) kiinteän 30°:n sijaan.

## Käytännön reseptejä

**”Nurmi karkasi käsistäni.”**
Monikertaleikkuu, 3 kertaa, korkeudet askeltaen alas (esim. korkea → keskitaso → normaali korkeutesi), rastita
*Leikkaa jokainen kerta eri kulmassa*, Reuna = *Vain viimeinen kerta*.

**"Haluan raidat, jotka eivät kuluta kuviota nurmikkoon."**
Ota Kartta-välilehdellä käyttöön **Säädä leikkuukulman poikkeamaa** ja valitse, kuinka monta astetta kutakin leikkuuta siirretään; tai
ajastetuissa leikkuissa käytä **[aikatauluttajan](Calendar-and-Scheduling-fi)** **Käännä leikkuukulmaa joka ajolla** -asetusta
haluamallasi käännöllä.

**”Yksi alue on karkea ja yksi on näyteikkuna.”**
Valitse karkea alue → aseta korkeampi leikkuukorkeus, Teho-terä, leveämpi väli → Tallenna. Älä valitse
mitään → aseta normaalit asetuksesi yleiseksi oletukseksi → Tallenna (valitse **Säilytä mukautetut**, kun
sitä kysytään). Molemmat alueet leikataan yhdellä ajolla, kummallakin omat asetuksensa.

**”Se ajaa reunan lähellä liian lyhyeksi.”**
Kokeile **Reunan seuranta: Siirtymä** ja vähemmän reunakierroksia, ja tarkista leikkuukorkeus juuri kyseisellä
alueella.

**”Shakkiruutukuvio ei näy.”**
Kuvio = **Shakkiruutu**, ja aseta **ristileikkuun kulma** selvästi eri kuin pää-
leikkuukulma (45–90° ero näyttää parhaalta).


## Esikatseluissa näkyy kuvio, jota et ole koskaan valinnut?

Leikkuri säilyttää asetuksensa, kunnes jokin kirjoittaa ne yli — joten kauan sitten määrittämäsi ristileikkuu
(Toolkitissa tai virallisessa sovelluksessa) voi olla yhä TALLENNETTUNA leikkurissa, vaikka mikään
Toolkitissa ei sitä valitse. Versiosta v1.51.1 alkaen esikatselut ja kuvioruutu näyttävät tuon tallennetun
tilan rehellisesti. Tyhjennä se näin: poista kaikkien alueiden valinta, avaa Leikkuuparametrit, valitse **Siksak**,
**Tallenna** — leikkuri kirjoitetaan yli ja jokainen esikatselu menee puhtaaksi pysyvästi.
