🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt)

# Asenna Home Assistant -sovellus (lisäosa)

Täysi Toolkit-ohjauspaneeli Home Assistant -sovelluksena. Tämä on sille loistava koti:
Home Assistant on aina päällä, joten aikataulutus, turvavahdit ja historian tallennus toimivat
kellon ympäri.

> **Tarvitset Home Assistant OS:n tai Supervised-version.** Sovelluksia (lisäosia) ei ole **HA Containerissa**
> tai **HA Coressa** — käytä niissä sen sijaan **[Docker](Install-Docker-fi)**-pakettia. Se on sama
> sovellus.

> ### 📛 ”Lisäosat” (Add-ons) ovat nyt ”Sovelluksia” (Apps)
> Home Assistant **2026.2** (helmikuu 2026) nimesi **Lisäosat** (Add-ons) uudelleen **Sovelluksiksi** (Apps) kaikkialla
> käyttöliittymässä. Niiden toiminnassa ei muuttunut mikään — vain nimet. Tämä sivu käyttää uusia
> nimiä ja vanhat ovat suluissa. Jos Home Assistantisi on vanhempi kuin 2026.2, etsi
> **Lisäosat** (Add-ons) ja **Lisäosakauppa** (Add-on Store) siellä, missä alla lukee **Sovellukset** ja **Sovelluskauppa**.


> **🧪 v2 Beta:** lisää beta-arkisto `https://github.com/AppGuy77/lymow-toolkit-v2-beta` lisäosakauppaan ja
> asenna **Lymow Toolkit v2 Beta**. Home Assistant käsittelee sitä toisena lisäosana, jolla on omat tietonsa: kirjaudu siihen uudelleen
> ja **pysäytä v1-lisäosa betan ollessa käynnissä** (molemmat käyttävät isäntäverkkoa portissa 8787). Palataksesi
> pysäytä beta-lisäosa ja käynnistä v1-lisäosa — sen tietoihin ei ole koskettu.

## 1. Lisää tietovarasto

1. Siirry Home Assistantissa kohtaan **Asetukset → Sovellukset** ja valitse **Asenna sovellus**.
   *(Ennen 2026.2: **Asetukset → Lisäosat → Lisäosakauppa**.)*
2. Avaa **⋮**-valikko (oikea yläkulma) → **Tietovarastot**.
3. Liitä tämä URL ja napsauta **Lisää**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-v2-beta
   ```

**Oikotie:** [**avaa sovelluskauppa omassa Home Assistantissasi**](https://my.home-assistant.io/redirect/supervisor_store/)
— linkki selvittää instanssisi osoitteen puolestasi, joten osoitetta ei tarvitse kirjoittaa. Se
toimii myös silloin, kun Home Assistant siirtelee asioita paikasta toiseen, mikä juuri tapahtui
versiossa 2026.2. Jatka sitten yllä olevasta vaiheesta 2.

## 2. Asenna

Etsi **Lymow Toolkit** kaupan luettelosta — päivitä sivu, jos se ei näy heti —
ja napsauta **Asenna**.

Sovellus **ladataan valmiina koneellesi** (versiosta 2.1.7 alkaen sitä ei enää rakenneta laitteella), joten
ensimmäinen asennus kestää hyvällä yhteydellä minuutin tai pari. Home Assistant poistaa edellisen version
levykuvan jokaisen päivityksen yhteydessä. Tuetut arkkitehtuurit: `amd64`, `aarch64`, `armv7`.

## 3. Käynnistä ja avaa se

Napsauta **Käynnistä**, sitten **Avaa Web-käyttöliittymä**, ja kirjaudu sisään Lymow-tililläsi.

**”Kirjaudu Googlella”** ja **”Kirjaudu sisään Applella”** toimivat täällä ilman lisäasetuksia — ne avaavat koneen oman selaimen suoraan
ohjauspaneelin sisällä (sovellus sisältää Chromiumin tätä varten), kirjaudut siellä Googleen tai Appleen, ja
se valmistuu itsestään. Ei kopiointia/liittämistä. Applella käytät Apple-tilisi sähköpostia ja salasanaa sekä
6-numeroista koodia. Katso sitten **[Ensimmäinen käyttökerta ja kirjautuminen](First-Run-and-Sign-In-fi)**.

> **Vähätehoisessa Home Assistant -järjestelmässä** (vanhempi Raspberry Pi, pieni virtuaalikone) Google- tai Apple-kirjautuminen
> voi olla **hidas tai hankala** — se ajaa oikeaa selainta koneella, ja rajallinen muisti tai hidas levy
> voivat saada sen takkuamaan. Tietokone, Mac tai nopeampi kone hoitaa sen helposti. Jos Google-kirjautuminen
> ei tule esiin pienellä koneella, **kirjaudu sen sijaan sähköpostilla ja salasanalla** — se ei tarvitse mitään
> siitä selaimesta.

> **Ensimmäinen käyttöönotto v1.50.0-päivityksen jälkeen** (julkaisu, joka lisäsi sivupalkin paneelin): jos
> paneeli tai leikkurisi entiteetit näyttävät väärältä heti päivityksen jälkeen, avaa Toolkitin **Home
> Assistant** -määritys, valitse **Tyhjennä tiedot** ja sitten **Määritä Home Assistant** uudelleen — ja **toista tämä
> tarvittaessa pari kertaa**, kunnes se tulee esiin puhtaana. Tämä on kertaluonteinen asettuminen ingress-
> muutoksen jälkeen, ei leikkurisi vika.

## Hyvä tietää

- **Kaksi reittiä sisään, molemmat käytössä.** Versiosta **v1.50.0** alkaen Toolkit näkyy Home Assistantin sivupalkissa
  (ingress): napsauta sitä, niin se avautuu HA:n sisällä Home Assistant -kirjautumisellasi — ei porttia, ei toista
  salasanaa, ja se toimii Nabu Casa -etäkäytön kautta. Alla oleva suora osoite toimii edelleen
  täsmälleen kuten ennen, ja tarvitset sitä yhä yhteen asiaan: puhelimen QR-linkkiin (puhelin, joka lukee sen,
  ei ole Home Assistantin sisällä). Vanha erillinen kameraentiteetti on poistettu käytöstä versiosta v1.50.2 alkaen — livekamera
  on Toolkit-paneelissa, ja päivitys poistaa vanhan entiteetin puolestasi.

- **Portti 8787.** Sovellus toimii Home Assistant -isäntäkoneen omassa verkossa, joten mikä tahansa
  lähiverkossasi tavoittaa osoitteen `http://<home-assistant-ip>:8787` suoraan — juuri se saa puhelinkäytön
  toimimaan suoraan paketista. Voit vaihtaa porttia sovelluksen **Määritykset**-välilehdellä. WiFi-
  kameran kuva Windows-tietokoneelle, joka selaa tavallisella `http://`-sivulla, kulkee samassa verkossa
  portissa **8788** (UDP + TCP); Home Assistant OS:ssä ei tarvitse avata mitään.
- **Jätä se käynnistetyksi.** *Käynnistä käynnistyksen yhteydessä* on oletuksena päällä. Aikataulutetut leikkuut ja vikojen
  automaattinen palautuminen toimivat sovelluksesta, joten jos se on pysäytetty, niitä ei tapahdu.
- **Tietosi säilyvät.** Kirjautuminen, asetukset ja kartan varmuuskopiot ovat sovelluksen pysyvässä
  datakansiossa ja säilyvät jokaisen päivityksen ja uudelleenrakennuksen yli.
- **Haluatko myös entiteettejä?** Tämä sovellus on Toolkit-ohjauspaneeli. Toolkit voi *myös* julkaista
  leikkurisi Home Assistantiin laitteena, jolla on noin 70 entiteettiä ja painiketta, ja rakentaa
  sinulle sille ohjauspaneelin — katso **[Leikkurisi Home Assistantissa](Home-Assistant-Entities-fi)**. Se
  toimii riippumatta siitä, ajetaanko Toolkitia tänä sovelluksena vai jollakin muulla koneella.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** on toinen reitti
  entiteetteihin; kaikki nämä toimivat rinnakkain yhdellä alla mainitulla varauksella.

> ### ⚠️ Yksi yhteys per Lymow-tili
> Lymow-pilvi sallii **yhden yhteyden tiliä kohden**. Jos virallinen puhelinsovellus, toinen
> Toolkit-asennus (vaikkapa NAS *ja* tämä sovellus) tai jokin muu integraatio on kirjautuneena
> samaan aikaan, ne potkivat toisiaan vuorotellen pois yhteydestä. Toolkit huomaa tämän ja sanoo sen
> suoraan yläpalkissa (”toinen sovellus käyttää tätä tiliä”) sen sijaan, että taistelisi
> yhteydestä — mutta ratkaisu on ajaa **yhtä** Toolkitia ja sulkea virallinen sovellus, kun et
> käytä sitä. Katso **[Vianmääritys](Troubleshooting-fi)**.

## Automaattiset päivitykset

Home Assistant näyttää lisäosan sivulla **Päivitä**-painikkeen, kun uusi versio on julkaistu, ja
Toolkit näyttää ⚠️-merkin omassa yläpalkissaan.

Jos haluat päivittää painamatta mitään, kytke lisäosan sivulla päälle **Automaattinen päivitys**. Sen vieressä oleva **Watchdog**
käynnistää lisäosan uudelleen, jos se joskus pysähtyy — kannattaa pitää päällä, kun leikkuria valvotaan.

Lisäosien päivitykset kuuluvat Supervisorille, joka osaa jo tehdä ne turvallisesti, joten Toolkit
ei yritä päivittää itseään täällä.

## Päivittäminen

Kun uusi Toolkit-versio julkaistaan, Home Assistant näyttää sovelluksen sivulla **Päivitä**-painikkeen.
Napsauta sitä — kirjautumisesi, asetuksesi ja varmuuskopiosi säilyvät.

## Asennuksen poisto

Sovelluksen sivu → **Poista asennus**. Se poistaa sovelluksen ja sen tiedot. Jos haluat myös lopettaa tietovaraston
seuraamisen: **⋮ → Tietovarastot** → poista URL.

## Ongelmia?

- **Toolkit ei näy kaupassa** → päivitä sivu ja lataa sitten selain uudelleen. Varmista,
  että tietovaraston URL lisättiin täsmälleen yllä olevassa muodossa.
- **Asennus tai päivitys epäonnistuu latauksen aikana** → tavallinen syy on hidas tai katkennut yhteys.
  Yritä uudelleen ja katso varsinainen virhe sovelluksen lokista.
- **Tarkista päivitykset ei näytä mitään, eivätkä Home Assistantin omat Tallennustila- tai Lokit-sivut aukea**
  → Home Assistantin levy on luultavasti täynnä: alle 2 GB:n vapaalla tilalla Home Assistant kieltäytyy lisäosien
  päivityksistä. Avaa Toolkit ja katso **Lisätiedot → Toolkit-tietokone**, joka näyttää sen levyn vapaan tilan.
  Versiota 2.1.7 vanhemmat jättivät jokaisesta päivityksestä yhden levykuvan; vapauta ne kerran Home Assistantin
  konsolista (`login`, sitten `docker image prune -a -f`) ja käynnistä Home Assistant uudelleen.
- **Web-käyttöliittymä ei avaudu** → varmista, että sovellus on **Käynnistetty**, ja tarkista sitten sen **Loki**-välilehti.

Lisää kohdassa **[Vianmääritys](Troubleshooting-fi)**.
