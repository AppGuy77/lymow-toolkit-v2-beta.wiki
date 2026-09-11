🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt)

# 🗓️ Kalenteri ja aikataulutus

Välilehti, jota virallisessa sovelluksessa ei ole: oikea leikkuuhistorian kalenteri, tuoreuskartta, joka kertoo
mitä on vuorossa, ja aikatauluttaja, jossa on sääntöjä, joihin leikkuri itse ei pysty.

> ### 🖥️ Aikataulut käynnistyvät *tietokoneeltasi*
> Nämä lisäsäännöt — saman päivän peräkkäisyys, parilliset/parittomat päivät, tehtäväkohtaiset asetukset, monikartta,
> kulman kierto — eivät ole olemassa leikkurissa, joten Toolkit käynnistää jokaisen leikkuun oikeaan aikaan
> koneelta, jolle se on asennettu. **Verkkosivun ei tarvitse olla auki**, mutta
> ohjelman on oltava käynnissä. Jos Toolkit on pois päältä (tai tietokone on lepotilassa)
> ajastettuna aikana, kyseinen leikkuu ei käynnisty. Windowsissa ja Linuxissa asennusohjelmat asettavat tämän
> aina päällä olevaksi taustapalveluksi; Docker ja Home Assistant hoitavat sen ajamalla säiliötä.

## Leikkuuhistorian kalenteri 🧰

**Päivä / Viikko / Kuukausi** -kalenteri **valmistuneista leikkuistasi**, haettuna Lymow-tilisi
oikeasta leikkuuhistoriasta — samasta datasta, jota virallinen sovellus käyttää.

Jokainen päivä näyttää, mitkä alueet leikattiin. Napauta päivää nähdäksesi:

- **valmistumis-%**, **pinta-ala**, **kesto** ja **akkua käytetty**
- **pienoiskuva leikkurin ajamasta täsmällisestä reitistä**, johon on piirretty kunkin alueen todellinen
  **leikkuukulma**

**Kaikkea seurataan aluekohtaisesti.** Jokainen leikkuun alue saa oman vihreä/oranssi/punainen-tuoreusvärinsä
— päivät siitä, kun *tuo* alue viimeksi leikattiin, tämänhetkiseen tilanteeseen nähden — ja kohteen kokonaisväri
seuraa sen **eniten myöhässä olevaa aluetta**. Niinpä eilen uudelleen leikattu alue voi näkyä vihreänä viime
viikon leikkuun sisällä.

Leikkuut merkitään tilalla **Valmis** tai **Keskeytynyt**, ja **vain todella valmistuneet leikkuut lasketaan**
mukaan tuoreuteen ja historiaan.

## 🌱 Tuoreuspeite

Kartassa **Tuoreus**-kytkin värittää jokaisen alueen sen mukaan, **kuinka kauan sen täydestä leikkuusta on
kulunut**:

- 🟢 **vihreä** — leikattu äskettäin
- 🟠 **oranssi** — alkaa olla aika
- 🔴 **punainen** — myöhässä tai ei koskaan tehty

Asetat päiväkynnykset itse. Se on nopein tapa nähdä, mitä pitää seuraavaksi leikata. Vie osoitin alueen
päälle nähdäksesi 🗓 **”Viimeksi leikattu”** -päivämäärän.

Ota käyttöön **Lisäasetukset** ottaaksesi mukaan **jokaisen tililläsi olevan leikkurin**, jolloin jaetun
alueen kohdalla lasketaan se leikkuri, joka leikkasi sen viimeksi.

> **Se ei koskaan arvaa.** Tuoreus hyvittää vain alueet, jotka **valmistunut** leikkuu oikeasti
> ilmoitti leikanneensa. Leikkuu, joka ei ilmoittanut aluelistaa, ei väritä *mitään* — Toolkit ei
> oleta, että ”se luultavasti teki kaiken”. Siksi alue voi pysyä punaisena, kunnes jokin leikkuu oikeasti
> kattaa sen.

Päällä/pois-valintasi muistetaan ja tarkistetaan uudelleen joka kerta, kun yhdistät tai vaihdat leikkuria.

> ### ⏳ Miksi ensimmäinen lataus kestää hetken
> Kalenteri ja Tuoreus eivät ole keksittyjä — ne lukevat **oikean leikkuuhistoriasi Lymow-
> pilvestä**, sivu sivulta, sekä kunkin leikkuun tarkat tiedot. Toolkit tekee sen niin nopeasti
> kuin mahdollista (yksi uudelleenkäytetty yhteys, välimuisti, rinnakkaislataus) ja **lämmittää molemmat heti kun
> yhdistät**, joten ne ovat yleensä valmiina ennen kuin avaat ne. Juuri päättynyt leikkuu ilmestyy heti
> paikalle. Mutta ensimmäisellä avauksella tai hitaalla internetyhteydellä on odotettavissa lyhyt lataus. Toolkitin
> jättäminen käyntiin pitää sen lämpimänä.

## 📅 Aikatauluttaja

Aloita painikkeesta **Aikatauluta leikkuu** joko Yleiskuva- tai Kalenteri-välilehdellä.

### Toistosäännöt

- **Kerran**, **viikoittain** tai **parilliset/parittomat päivät**.
- **Useita leikkuita samana päivänä**, jotka ajetaan **peräkkäin** — seuraava alkaa, kun
  edellinen päättyy. (Leikkuun kestoa ei voi tietää etukäteen, joten ketjuttaminen on ainoa tapa tehdä
  tämä oikein.)

### Tehtäväkohtaiset asetukset

Jokainen ajastettu tehtävä voi kantaa omaa leikkuukorkeuttaan, leikkuunopeuttaan, terien nopeuttaan, kuviotaan,
linjojen väliään, reunakierroksiaan ja -suuntaansa, este- ja käytäväasetuksiaan, leikkuukulmaansa ja
shakkiruutuasetuksiaan — tai se voi vain käyttää tallennettuja asetuksiasi. Katso
**[Leikkuuasetukset selitettynä](Cutting-Settings-Explained-fi)**.

> ⚠️ **Tarkista terien nopeus aikatauluissa, jotka on tehty ennen versiota v1.45.2.** Terien nopeuksien lista oli täällä
> vanhemmalla numeroinnilla, joten **Teho**-valinta ajasti oikeasti **Econ**, ja **Turbo** ajasti
> **Vakion**. Tämä on korjattu — mutta vanhalla listalla tallennettua aikataulua ei voi erottaa
> oikeasta, joten se näkyy Econa tai Vakiona, kunnes avaat tehtävän ja valitset nopeuden uudelleen.

### Kivoja yksityiskohtia

- **Käännä leikkuukulmaa joka ajolla** valitsemallasi määrällä (1–179°, aiemmin kiinteä 30°), jotta se
  ei aja täsmälleen samoja raitoja joka kerta — parempi nurmikolle ja vähemmän näkyvää kulumista.
- **Aikatauluta useiden karttojen yli** yhdessä tehtävässä.
- **Ohita** yksittäinen kerta tai **Poista** koko sarja.
- Käynnissä olevan ajastetun leikkuun voi **pysäyttää turvallisesti** — se palaa ensin latausasemalle, kun se
  on oikea toimintatapa.

### Se tuntee myös virallisen sovelluksen aikataulusi

Toolkit **lukee virallisessa Lymow-sovelluksessa tekemäsi aikataulut**, näyttää ne kalenterissa,
**varoittaa, kun jokin menee päällekkäin Toolkit-leikkuun kanssa**, ja voi **poistaa** virallisen sovelluksen
aikataulun puolestasi. Näin vältetään klassinen ongelma, jossa kaksi aikatauluttajaa taistelevat samasta
leikkurista.

## 🔁 Leikkaa uudelleen

Minkä tahansa kalenterin leikkuun kohdalla **Leikkaa uudelleen** joko ajaa samat alueet uudelleen **heti** tai
avaa aikatauluttajan **valmiiksi täytettynä** kyseisen leikkuun alueilla ja asetuksilla.

## Aikataulujen vianmääritys

**Ajastettu leikkuu ei käynnistynyt.** Todennäköisyysjärjestyksessä:

1. **Toolkit ei ollut käynnissä** kyseisenä aikana — tietokone pois päältä, lepotilassa, palvelu pysäytetty tai
   säiliö alhaalla. Tämä on ylivoimaisesti yleisin syy.
2. **Aikavyöhyke.** Aikataulut käynnistyvät **paikallista** aikaansa, joka asetetaan kohdassa **Asetukset → Aikavyöhyke** — omana
   osionaan versiosta v1.45.0 alkaen, ja se kannattaa tarkistaa ensin. Kyseinen vyöhyke ratkaisee myös, **minkä päivän**
   alle kukin leikkuu tässä kalenterissa kirjataan; ennen versiota v1.45.0 se käytti selaimen vyöhykettä, joten
   myöhäisillan leikkuu saattoi näkyä vääränä päivänä.
3. **Leikkuri ei voinut käynnistyä** — latausasemalla vika päällä, akku vähissä tai ”Leikkaa sateella” pois
   päältä sateen aikana. Tarkista **Tapahtumaloki** sivulla **[Lisätiedot](Advanced-Data-Tab-fi)**.
4. **Aiempi saman päivän tehtävä ei ollut päättynyt** — ketjutetut tehtävät odottavat edellistä.
5. **Yhteyskilpailu** — jos virallinen sovellus tai toinen Toolkit-asennus piti hallussaan tilisi ainoaa
   sallittua yhteyttä. Katso **[Vianmääritys](Troubleshooting-fi)**.

**Tapahtumaloki** kirjaa, mitä tapahtui, selkokielisesti, ja se on oikea paikka katsoa ensin.
