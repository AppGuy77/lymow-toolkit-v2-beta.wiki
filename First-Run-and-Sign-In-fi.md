🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt)

# Ensimmäinen käyttökerta ja kirjautuminen

Kirjautumisia on **kaksi erillistä**, ja niiden sekoittaminen on yleisin ensimmäisen käyttökerran hämmennys:

1. **Ohjauspaneelin salasana** — keksit tämän ensimmäisellä käynnistyksellä. Se suojaa Toolkitin omaa
   verkkosivua, koska sivu on tavoitettavissa verkostasi.
2. **Lymow-tilisi** — sama sähköposti ja salasana (tai Google- tai Apple-tili), joita käytät
   virallisessa Lymow-sovelluksessa. Sen avulla Toolkit näkee ja ohjaa leikkuriasi.

## Vaihe 1 — Avaa ohjauspaneeli

| Minne asensit sen | Osoite |
|---|---|
| Windows | `http://localhost:8787` (tai työpöydän pikakuvake) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787` tai linkki, jonka `install.sh` tulosti |
| Docker | `http://localhost:8787` |
| Home Assistant | **Avaa Web-käyttöliittymä** lisäosan sivulla |

Puhelimesta tai toisesta tietokoneesta käytä osoitetta `http://<sen-tietokoneen-IP>:8787`.

## Vaihe 2 — Aseta ohjauspaneelin salasana

Ensimmäisellä käynnistyksellä se pyytää luomaan salasanan. Valitse **vahva** — tämä on ainoa
asia leikkurisi ja kenen tahansa sen osoitteen tavoittavan välissä, ja se suojaa myös
kodin ulkopuolisen linkin, jos otat sen myöhemmin käyttöön.

Pysyt sen jälkeen kirjautuneena siinä selaimessa; sitä ei tarvitse kirjoittaa jatkuvasti.

**Miten se tallennetaan.** Salasanaasi ei koskaan tallenneta tekstinä. Se ajetaan 600 000 kierrosta
PBKDF2-HMAC-SHA256-algoritmin läpi satunnaisella suolalla, ja vain tulos säilytetään — omalla koneellasi, tiedostossa,
jota asennusohjelma ei koskaan toimita mukanaan. Päivitys vanhemmasta versiosta pitää nykyisen salasanasi toimivana; se
suojataan uudelleen automaattisesti seuraavalla kirjautumiskerralla.

**Väärän salasanan lukitus.** Viisi epäonnistunutta yritystä lukitsee sen laitteen 15 minuutiksi, ja kirjautumisruutu
laskee jäljellä olevat yritykset. Lukitus on **laitekohtainen**, tarkoituksella: jos joku alkaa
arvailla kodin ulkopuolisessa linkissäsi, hän lukkiutuu ulos, kun taas sinä voit yhä kirjautua normaalisti
kotoa. Lukitus säilyy Toolkitin uudelleenkäynnistyksen yli, joten sitä ei voi purkaa sammuttamalla ja käynnistämällä.

**Unohtuiko?** Käytä kirjautumisruudun *Unohditko salasanan?* -linkkiä — katso [Vianmääritys](Troubleshooting-fi).
Se tyhjentää ohjauspaneelin salasanan ja kirjaa Toolkitin ulos Lymow-tilistäsi, jotta vieras ei
pääse leikkuriisi pelkällä uudella salasanalla.

## Vaihe 3 — Kirjaudu sisään Lymow-tililläsi

Valitse **alueesi** (palvelin) ja kirjaudu sisään. Alueen on vastattava sitä, jolle Lymow-tilisi
luotiin:

- **US**
- **Eurooppa**
- **Sydney**
- **Hongkong**

> **Eikö leikkuri näy?** Yhdeksän kertaa kymmenestä syy on väärä alue. Käytä yläpalkin **Kirjaudu ulos**
> -painiketta ja kirjaudu uudelleen eri alueella.

### Sähköposti ja salasana

Toimii kaikkialla ilman lisävaiheita. Yksinkertaisin vaihtoehto, erityisesti näytöttömällä palvelimella.

### Kirjaudu Googlella

Tuettu Windowsissa, macOS:ssä, Linuxissa, Dockerissa ja Home Assistant -lisäosassa. Se, miten se valmistuu,
riippuu siitä, missä istut:

- **Toolkitia ajavalla tietokoneella** — kirjautumisikkuna avautuu, valitset Google-
  tilisi, ja se valmistuu itsestään. Ikkuna saattaa **sulkeutua itsestään** sillä hetkellä, kun Google
  antaa ohjauksen takaisin; se on normaalia. Palaa Toolkitin välilehdelle, ja olet kirjautunut sisään.
- **Katsottaessa puhelimesta tai toisesta tietokoneesta** — kirjautumisselain toimii **Toolkit-
  tietokoneella** ja se suoratoistetaan ohjauspaneeliin. Kaksi asiaa, joihin kannattaa varautua:
  - Puhelimesi **salasanojen hallinta ei täytä kenttiä automaattisesti**, koska selain ei ole
    puhelimessasi. Pidä Google-salasanasi valmiina kirjoitettavaksi kerran.
  - Kaikki muu valmistuu itsestään — mitään ei tarvitse kopioida tai liittää.

### Kirjaudu sisään Applella *(v2.5)*

Lymow-sovelluksen tileille, jotka ovat Apple-tilejä. Se toimii kaikkialla, missä Google-kirjautuminenkin — Windowsissa,
macOS:ssä, Linuxissa, Dockerissa ja Home Assistant -lisäosassa — ja valmistuu samalla tavalla:

- **Toolkitia ajavalla tietokoneella** — Applen kirjautumissivu avautuu omassa selaimessasi. Anna
  Apple-tilisi sähköposti ja salasana ja sen jälkeen 6-numeroinen koodi, jonka Apple näyttää iPhonessasi,
  iPadissasi tai Macissasi. Myös Applen oma **Kirjaudu sisään iPhonella** -vaihtoehto on täällä käytettävissä.
- **Katsottaessa puhelimesta tai toisesta tietokoneesta** — kirjautumissivu toimii **Toolkit-
  tietokoneella** ja se suoratoistetaan ohjauspaneeliin. Kirjaudu Apple-tilisi sähköpostilla ja salasanalla
  sekä 6-numeroisella koodilla; **”Kirjaudu sisään iPhonella” ei ole siellä tarjolla**, koska se vaihtoehto
  edellyttää, että selain on se laite, joka on iPhonesi vieressä — eikä tämä ole. Myöskään puhelimesi
  salasanojen hallinta ei täytä kenttiä automaattisesti — pidä salasana valmiina kirjoitettavaksi kerran.

### Pysy kirjautuneena *(v1.49)*

Lymow-kirjautumisellasi on Lymow'n oman pilven asettama voimassaoloaika — noin kuukausi — eikä mikään
Toolkitissa voi pidentää sitä. Kun se päättyy, Toolkit sanoo **”Tunnisteesi on vanhentunut, kirjaudu
uudelleen.”** ja näyttää tämän ruudun uudelleen sähköpostisi ja alueesi valmiiksi täytettyinä. Leikkuriisi,
sen karttaan, alueisiisi ja jokaiseen asetukseen ei kosketa, ja tallennettu kodin ulkopuolinen linkkisi toimii
edelleen, joten voit kirjautua sisään mistä tahansa.

Jos et halua tämän tapahtuvan lainkaan, rastita **Pysy kirjautuneena** ennen kirjautumista. Toolkit kirjaa
sitten itsensä siitä lähtien takaisin sisään. Sitä varten se tallentaa Lymow-salasanasi sille tietokoneelle, joten se pyytää
sinua ensin vahvistamaan ja kertoo, mikä suojaa sitä siellä:

- **Windows ja macOS** antavat sen käyttöjärjestelmän oman suojauksen huomaan.
- **Kaikki muut, mukaan lukien jokainen Raspberry Pi**, sitovat sen kyseisen koneen laitteistoon — kopioitu
  SD-kortti, kopioitu kansio tai varmuuskopio ei avaa mitään toisella koneella.

Se on oletuksena pois päältä. Poista rasti seuraavalla kirjautumiskerralla tai käytä **Kirjaudu ulos** -painiketta poistaaksesi tallennetun
salasanan. **Google- ja Apple-tilit eivät voi käyttää sitä** — tallennettavaa salasanaa ei ole, joten Google ja Apple kysyvät uudelleen
noin kerran kuukaudessa.

Kaiken, mitä täydet oikeudet tietokoneeseen omaava voi lukea, hän voi lukea sen ollessa käynnissä; se
pätee jokaiseen sovellukseen, joka kirjaa itsensä sisään, myös viralliseen Lymow-sovellukseen. Tämä estää sen, että kopio
tiedostoistasi olisi hyödyllinen jossakin muualla.

Alustakohtaiset tiedot ovat kussakin asennusoppaassa: **[Windows](Install-Windows-fi)** ·
**[macOS](Install-macOS-fi)** · **[Linux](Install-Linux-fi)** · **[Docker](Install-Docker-fi)** ·
**[Home Assistant](Install-Home-Assistant-fi)**.

## Vaihe 4 — Valitse leikkurisi

Jos tililläsi on vain **yksi** leikkuri, Toolkit yhdistää siihen automaattisesti. Jos niitä on useampi,
valitse se yläpalkista — ja seuraavalla kerralla se avautuu **viimeksi käyttämälläsi leikkurilla**.

> **Usean leikkurin turvallisuus:** kun vaihdat leikkuria, Toolkit näyttää *”Ladataan tämän leikkurin
> nykyistä karttaa…”*, kunnes sen leikkurin oma reaaliaikainen kartta on saapunut. Se on tahallista — se tekee
> mahdottomaksi lähettää komennon väärän leikkurin karttaa vasten, mikä voisi saada robotin kadottamaan
> sijaintinsa.

## Vaihe 5 — Anna sen lämmetä

**Kalenteri** ja **Tuoreus**-kartta lukevat *todellisen* leikkuuhistoriasi Lymow-pilvestä sivu
sivulta sekä jokaisen leikkuun tarkemmat tiedot. Toolkit alkaa lämmittää molempia heti, kun
yhdistät, joten ne ovat yleensä valmiina, kun avaat ne — mutta ensimmäisellä avauksella tai
hitaalla yhteydellä odotettavissa on lyhyt latausrinkula. Sen jälkeen ne ovat välimuistissa, ja Toolkitin jättäminen
käyntiin pitää ne lämpiminä.

## Vaihe 6 — Ota se oikeaan käyttöön

Järkevä ensimmäinen kierros:

1. **[Asetukset](Settings-Tab-fi)** → aseta yksiköt (Brittiläiset/Metriset), sitten **Aikavyöhyke** (oma
   osionsa) — aseta se vyöhykkeeseen, jossa **leikkuri** on. Se määrää jokaisen ajan, jonka Toolkit näyttää, ja
   jokaisen ajan, jonka mukaan se toimii: lokit, leikkuukalenteri, aikataulut, yövalot ja automaattiset päivitykset.
2. **[Asetukset](Settings-Tab-fi)** → kytke päälle haluamasi **[turvavahdit](Safety-Guards-and-Auto-Recovery-fi)**.
   Tämä on se ominaisuus, jonka vuoksi useimmat asentavat Toolkitin.
3. **[Yleiskuva](Overview-Tab-fi)** → avaa **Leikkuuasetukset** ja tarkista
   **[leikkuuasetuksesi](Cutting-Settings-Explained-fi)**.
4. **[Kalenteri](Calendar-and-Scheduling-fi)** → tee aikataulu.
5. **[Etäkäyttö ja puhelin](Remote-Access-and-Phone-fi)** → lue QR-koodi ja lisää se
   aloitusnäytöllesi.

## Se yksi sääntö, joka pitää muistaa

**Toolkit toimii vain, kun se on käynnissä.** Aikataulutus, automaattinen turvakeskeytys ja virheistä
palautuminen, kartat ja historian tallennus tapahtuvat kaikki *tietokoneellasi*, eivät leikkurissa.
Selaimen välilehden **ei** tarvitse olla auki — mutta ohjelman on oltava käynnissä. Windowsissa
ja Linuxissa asennusohjelmat asettavat sen aina päällä olevaksi taustapalveluksi; macOS:ssä
jätät `./lymow`-ohjelman käyntiin; Dockerissa ja Home Assistantissa kontti hoitaa sen.

## Jäitkö jumiin?

**[Vianmääritys](Troubleshooting-fi)** kattaa sivun tavoittamattomuuden, väärän alueen, puuttuvan leikkurin
ja viestin ”toinen sovellus käyttää tätä tiliä”.


## Kaksivaiheinen tunnistautuminen ensimmäisellä käyttökerralla

**Luo sovelluksen salasana** -ruudussa on **Ota kaksivaiheinen tunnistautuminen käyttöön** -kytkin (v1.51.0). Kytke se päälle, niin todennussovelluksesi QR-määritys käynnistyy heti salasanan asettamisen jälkeen — katso täysi opas palautuskoodeineen kohdasta **[Kaksivaiheinen tunnistautuminen](Two-Factor-Authentication-fi)**.
